# Runbook: ansible-pqc-starter

Step-by-step guide for running PQC discovery, assessment, remediation, and drift detection.

## Prerequisites

| Tool | Minimum version | Purpose |
|------|----------------|---------|
| Ansible | 2.16 | Run playbooks |
| ansible-galaxy | bundled with Ansible | Install collections |
| ansible-builder | 3.x | Build the execution environment (optional for local runs) |
| SSH access | with become | Required on all managed nodes |

## 1. Clone and install the collection

```bash
git clone https://github.com/iamgini/ansible-pqc-starter.git
cd ansible-pqc-starter
ansible-galaxy collection install -r collections/requirements.yml -p ./collections
```

The collection installs into `./collections/ansible_collections/pqc/ansible/`.

## 2. Set up your inventory

Copy the example inventory and edit it:

```bash
cp inventory/example.ini inventory/hosts.ini
```

Edit `inventory/hosts.ini`:
- Add your actual hostnames under `rhel_hosts`
- Assign hosts to scoped groups (`high-impact`, `finance`, `cardholder`, etc.) as appropriate
- Set `pqc_report_host` if you want a persistent report server

Review `inventory/group_vars/all.yml` for all defaults. Override at runtime with `-e` as needed.

## 3. Run discovery (read-only)

```bash
ansible-playbook playbooks/01-discover.yml -i inventory/hosts.ini
```

This scan never changes the host. It produces:
- One `<hostname>.cbom.json` per host under `/tmp/pqc-reports/`
- `profile-report.html` and `profile-report.json` with verdicts for each profile

To evaluate against a future milestone:

```bash
ansible-playbook playbooks/01-discover.yml -i inventory/hosts.ini -e pqc_as_of=2036-01-01
```

To publish the report on a persistent host (nginx on port 8080):

```bash
ansible-playbook playbooks/01-discover.yml -i inventory/hosts.ini \
  -e pqc_report_host=report01.example.com
```

## 4. Run the remediation assessment (read-only)

```bash
ansible-playbook playbooks/02-assess.yml -i inventory/hosts.ini
```

Writes `/tmp/pqc-reports/remediation/<hostname>.json` for each host. Each file lists:
- `deploy`: roles that can be run now without a PQC CA
- `manual`: certificates, keys, and services that require vendor or CA action

Review these files before proceeding to remediation.

## 5. Remediate (dry-run first)

```bash
# Dry-run (default): assess only, no changes written
ansible-playbook playbooks/03-remediate.yml -i inventory/hosts.ini

# Apply after reviewing the dry-run
ansible-playbook playbooks/03-remediate.yml -i inventory/hosts.ini \
  -e pqc_safe_dry_run=false
```

To target a different profile:

```bash
ansible-playbook playbooks/03-remediate.yml -i inventory/hosts.ini \
  -e pqc_remediate_profile=bsi-tr-02102-1 \
  -e pqc_safe_dry_run=false
```

What the remediation roles change (and do not change):

| What changes | What stays |
|-------------|-----------|
| Appends `:PQ` subpolicy on RHEL (restarts sshd only) | Classical algorithms remain in place |
| Prepends hybrid SSH KEX drop-in (non-RHEL only) | Service certificates are not replaced |
| Sets hybrid TLS curve list for nginx (non-RHEL only) | CNSA 2.0 and PCI DSS profiles make no host changes |

SSH and nginx changes are validated (`sshd -t` / `nginx -t`) before being kept.
A failed validation removes the drop-in automatically.

## 6. Re-scan to confirm

After applying remediation, re-run discovery to confirm the verdict improved:

```bash
ansible-playbook playbooks/01-discover.yml -i inventory/hosts.ini
```

The new CBOM is the proof the change took effect.

## 7. Drift detection

Save a baseline report directory before making changes, then compare:

```bash
cp -r /tmp/pqc-reports /tmp/pqc-reports-baseline

# ... make changes ...

ansible-playbook playbooks/01-discover.yml -i inventory/hosts.ini

ansible-playbook playbooks/04-drift.yml -i inventory/hosts.ini \
  -e pqc_baseline_dir=/tmp/pqc-reports-baseline \
  -e pqc_current_dir=/tmp/pqc-reports
```

The job fails if verdict, policy, SSH KEX, or a classical algorithm drifted between the two runs.

## 8. Report persistence on AAP Controller

When a job runs on AAP Controller the execution environment container is destroyed when the
job ends. The `/tmp/pqc-reports` directory is gone with it. You must set `pqc_report_host`
before submitting jobs to Controller, or all evidence is lost.

**How it works:**

The `report_server` role (called by `discover_and_qualify` when `pqc_report_host` is set)
installs nginx on the designated host, copies every CBOM and the HTML fleet report to it,
and serves them on port 8080. That host must be reachable via SSH from the Controller
execution nodes and must be in your inventory.

**Setup steps:**

1. Add a persistent host to your inventory under `[report_hosts]`:

```ini
[report_hosts]
report01.example.com
```

2. Set the variable in `inventory/group_vars/all.yml` or as a job template extra var:

```yaml
pqc_report_host: report01.example.com
```

3. Run discovery as normal. After the job completes, open:

```
http://report01.example.com:8080/
```

4. For subsequent runs, reports accumulate on the report host. The HTML fleet report is
   overwritten each run; CBOMs are written per-host and per-run timestamp so old ones
   are not removed.

**Local runs (ansible-navigator):** the `ansible-navigator.yml` volume mount
(`/tmp/pqc-reports:/tmp/pqc-reports`) keeps reports on your workstation after the
container exits, so `pqc_report_host` is optional locally.

## 9. Build the execution environment (for AAP Controller)

```bash
ansible-builder build -f ee/execution-environment.yml -t pqc-ee:latest -v3
```

Push to a registry your Controller can reach:

```bash
podman push pqc-ee:latest <your-registry>/pqc-ee:latest
```

Then add it as an execution environment in Controller and point your job templates at it.

## Profile reference

| Profile | Applies to | Minimum bar | Automated change |
|---------|-----------|------------|-----------------|
| `nist-ir-8547` | all hosts | PQ keys; deny from 2036 | `:PQ` subpolicy, SSH, nginx |
| `nist-ir-8547-high-impact` | `high-impact`, `hva` | TLS 1.3 + PQ keys | nginx locked to TLS 1.3 |
| `bsi-tr-02102-1` | all hosts | Hybrid required; pure PQC fails | SSH drop-in + nginx groups |
| `eu-pqc-high-risk` | `finance`, `critical-infrastructure` | Hybrid + firmware evidence | SSH drop-in + nginx groups |
| `cnsa-2.0` | all hosts | ML-KEM-1024, not ML-KEM-768 | None; gap stays manual |
| `pci-dss-12.3.3` | `cardholder`, `pci` | CBOM exists and is under 365 days old | None; scan is the inventory |

## Known limitations

These capabilities are not yet in `pqc.ansible` and are therefore not covered by this starter:

- JBoss EAP crypto discovery and remediation
- JWS (JBoss Web Server / Tomcat) crypto discovery and remediation
- JBCS Apache httpd (beyond basic `SSLProtocol` read)
- Database encryption metadata (PostgreSQL, MySQL)
- Network device crypto settings
- PQC certificate issuance (Vault is a classical CA; pending upstream support)
- Windows remediation (read-only snapshot only)

Future custom roles for the above can be added under `roles/` in this project.

## Upstream collection

All discovery and remediation logic lives in `pqc.ansible`:
https://github.com/ansible-tmm/pqc.ansible
