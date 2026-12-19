# ansible-pqc-starter

An opinionated AAP project starter for Post-Quantum Cryptography (PQC) readiness using
the [`pqc.ansible`](https://github.com/ansible-tmm/pqc.ansible) community collection.

This repo is a thin wrapper. All discovery and remediation logic lives upstream in
`pqc.ansible`. This project adds:

- Ready-to-run playbooks with safe defaults
- Inventory templates with the group conventions the profiles expect
- An execution environment spec (build once, run anywhere)
- An `ansible-navigator.yml` for local EE-based execution
- A step-by-step runbook

## Prerequisites

| Tool | Purpose |
|------|---------|
| `ansible-builder` 3.x | Build the execution environment |
| `ansible-navigator` | Run playbooks inside the EE locally |
| `podman` or `docker` | Container runtime for the EE |
| SSH access with `become` | Required on all managed RHEL nodes |

Install the Python tools:

```bash
pip install ansible-builder ansible-navigator
```

## Quick start

```bash
git clone https://github.com/iamgini/ansible-pqc-starter.git
cd ansible-pqc-starter

# 1. Build the execution environment (once)
ansible-builder build -f ee/execution-environment.yml -t pqc-ee:latest -v3

# 2. Copy and edit the example inventory
cp inventory/example.ini inventory/hosts.ini

# 3. Run a read-only discovery scan inside the EE
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.ini
```

The scan writes one CycloneDX CBOM per host and an HTML fleet report under `/tmp/pqc-reports/`.
The `ansible-navigator.yml` mounts that path into the container so reports are available on
the host after the run.

> **AAP Controller note:** When running on AAP Controller, the EE container is ephemeral and
> `/tmp/pqc-reports` is deleted when the job ends. Set `pqc_report_host` to a persistent
> inventory host before submitting jobs to Controller, or all scan evidence is lost.
> See the [runbook](docs/runbook.md) for setup steps.

## Playbooks

| Playbook | What it does |
|----------|-------------|
| `01-discover.yml` | Read-only snapshot, one CBOM per host, HTML/JSON fleet report with framework verdicts |
| `02-assess.yml` | Read-only snapshot, per-host JSON split of automatable vs manual remediation items |
| `03-remediate.yml` | Framework-driven additive remediation (dry-run on by default) |
| `04-drift.yml` | Compare two report directories, fail on posture drift |

All playbooks are single-line `import_playbook` wrappers. No logic is duplicated from upstream.

## Recommended order

```
01-discover  ->  02-assess  ->  review  ->  03-remediate (dry-run)  ->  03-remediate (apply)  ->  01-discover (confirm)
```

For ongoing posture management, schedule `01-discover` on a recurring basis and use
`04-drift` to detect and alert on regressions.

## Key variables

Set in `inventory/group_vars/all.yml`. Override at runtime with `-e`.

| Variable | Default | Description |
|----------|---------|-------------|
| `pqc_profiles` | `[nist-ir-8547, bsi-tr-02102-1, pci-dss-12.3.3]` | Framework profiles to evaluate |
| `pqc_report_dir` | `/tmp/pqc-reports` | Where CBOMs and the fleet report are written |
| `pqc_report_host` | `""` | Inventory hostname to publish the report (nginx port 8080). Empty = controller only |
| `pqc_remediate_profile` | `nist-ir-8547` | Profile to target in `03-remediate.yml` |
| `pqc_safe_dry_run` | `true` | `false` to apply remediation changes |
| `pqc_write_asset_report` | `false` | Also write per-host remediation assessment JSON in `01-discover.yml` |
| `pqc_as_of` | `""` | ISO date for milestone evaluation. Empty = use the timestamp in each CBOM |
| `pqc_collect_nginx_certs` | `false` | Collect nginx certificate details (requires `community.crypto`) |
| `remediate_crypto_allow_fips` | `false` | Allow applying `:PQ` subpolicy on FIPS hosts |

## Inventory group conventions

Profile scoping is controlled entirely by inventory groups. A host in no scoped group
gets `not_applicable` for that profile automatically.

| Profile | Required group |
|---------|---------------|
| `nist-ir-8547` | all hosts |
| `nist-ir-8547-high-impact` | `high-impact` or `hva` |
| `bsi-tr-02102-1` | all hosts |
| `eu-pqc-high-risk` | `finance` or `critical-infrastructure` |
| `cnsa-2.0` | all hosts |
| `pci-dss-12.3.3` | `cardholder` or `pci` |

See `inventory/example.ini` for the full template.

## Execution environment

The EE bakes `pqc.ansible` and `ansible.posix` into a container image so there is nothing
to install on managed nodes and no collection path to manage.

### Build

```bash
ansible-builder build -f ee/execution-environment.yml -t pqc-ee:latest -v3
```

### Run locally with ansible-navigator

`ansible-navigator.yml` configures navigator to use `pqc-ee:latest` automatically:

```bash
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.ini
```

Override the EE image at runtime:

```bash
ansible-navigator run playbooks/01-discover.yml --eei my-registry/pqc-ee:1.0.0
```

### Deploy to AAP Controller

```bash
podman push pqc-ee:latest <your-registry>/pqc-ee:latest
```

Add `pqc-ee` as an execution environment in Controller and assign it to the job templates
that run these playbooks.

Important: on AAP Controller, `/tmp/pqc-reports` is on the execution node and is removed
when the job ends. Set `pqc_report_host` to a persistent host to keep the report after the
job completes.

## Extending with custom roles

The `roles/` directory is a placeholder for future custom roles not yet in `pqc.ansible`,
such as JBoss EAP, JWS, JBCS Apache httpd, database, or network device discovery and
remediation. See the upstream
[open issues](https://github.com/ansible-tmm/pqc.ansible/issues) for the roadmap.

## Documentation

| Doc | Purpose |
|-----|---------|
| [docs/runbook.md](docs/runbook.md) | Step-by-step operational guide |
| [docs/delivery-guide.md](docs/delivery-guide.md) | End-to-end delivery guide for associates |
| [docs/engagement-reference.md](docs/engagement-reference.md) | Deep-dive capability and gap reference |
| [github-issue-rfe.md](github-issue-rfe.md) | Draft RFE for upstream pqc.ansible gaps |

## Resources

| Resource | URL |
|----------|-----|
| Upstream collection | https://github.com/ansible-tmm/pqc.ansible |
| Implementation guide | https://ansible-tmm.github.io/solution-guides/README-PQC-Discovery |
| Blog: Automate PQC discovery and remediation with Ansible | https://www.redhat.com/en/blog/automate-pqc-discovery-remediation-ansible |
| Blog: Crypto-agility practical steps | https://www.redhat.com/en/blog/crypto-agility-practical-steps-deploying-post-quantum-cryptography |
| Red Hat PQC readiness portal | https://access.redhat.com/security/pqc |
| Red Hat PQC overview | https://www.redhat.com/en/topics/security/post-quantum-cryptography |
| 4 steps to prepare for PQC (checklist) | https://www.redhat.com/en/resources/4-steps-prepare-post-quantum-cryptography-checklist |
| Red Hat Consulting: Navigate quantum-safe cryptography | https://www.redhat.com/en/resources/navigate-quantum-safe-cryptography-overview |
| Press release: No-Cost PQC Readiness Review | https://www.redhat.com/en/about/press-releases/red-hat-launches-no-cost-post-quantum-cryptography-readiness-review-helping-organizations-assess-emerging-quantum-threats |
| Schedule a no-cost PQC Readiness Review | https://www.redhat.com/en/engage/assess-pqc-readiness |

## Upstream collection

[ansible-tmm/pqc.ansible](https://github.com/ansible-tmm/pqc.ansible)

> The upstream collection is a community demo and PoC. It is not a supported product.
> Validate all content before use in production environments.

## License

Apache License 2.0. See [LICENSE](LICENSE).
