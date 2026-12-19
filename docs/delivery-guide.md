# PQC Readiness Delivery Guide

An end-to-end guide for associates delivering Post-Quantum Cryptography (PQC) readiness
engagements using the `pqc.ansible` collection and this starter project.

Authors: Red Hat GPS

---

## 1. Why This Matters Now

**"Harvest now, decrypt later" (HNDL) attacks are already happening.** Adversaries collect
encrypted data today and will decrypt it once quantum computing matures. This is not a
hypothetical future threat.

Key drivers accelerating customer urgency:

- **NSA guidance (December 2, 2026):** Quantum computing "presents a significant threat to
  cryptographic systems protecting sensitive information." NSA issued specific transition guidance.
- **NIST PQC standards finalized:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205)
  are now published standards, not drafts.
- **Government mandates:** U.S. federal agencies have migration deadlines. Financial sector
  regulators are following the same trajectory.
- **Multi-year effort:** Transitioning cryptography across an enterprise is not a single update.
  Customers who have not started an inventory are already behind.

Red Hat launched a **no-cost PQC Readiness Review** on December 17, 2026. This engagement
is the execution layer that follows that review.

---

## 2. Red Hat GPS Consulting Model

Red Hat Consulting uses a three-phase model for PQC engagements.

| Phase | Cost | Focus | Key deliverable |
|-------|------|-------|-----------------|
| 1 | No cost | Baseline assessment | Estate inventory, product readiness analysis, prioritized migration plan |
| 2 | Paid | Upgrades, workshops, complex workloads | CBOM, impact-ranked risk report, executive summary, phased roadmap |
| 3 | Paid | Remediation and modernization | Secured SOE, certificate lifecycle management, crypto-agility at scale |

**Phase 1** covers RHEL, OpenShift, and Ansible Automation Platform. The `pqc.ansible`
collection automates the discovery and assessment that feeds Phase 1.

**Phase 2** workshops produce a Cryptographic Bill of Materials (CBOM). This aligns directly
with the `generate_cbom` module output from the collection. Complex workloads (JBoss EAP,
JBCS, databases) that have no upstream role fall here as custom GPS development.

**Phase 3** operationalizes the outcome: certificate lifecycle management, crypto-agile
pipelines, and sustained compliance at scale.

**Positioning:** The no-cost review is the entry point. This engagement is what happens next.

Resources:
- Schedule the no-cost review: https://www.redhat.com/en/engage/assess-pqc-readiness
- Consulting overview: https://www.redhat.com/en/resources/navigate-quantum-safe-cryptography-overview
- Press release: https://www.redhat.com/en/about/press-releases/red-hat-launches-no-cost-post-quantum-cryptography-readiness-review-helping-organizations-assess-emerging-quantum-threats

---

## 3. What pqc.ansible Does

The `pqc.ansible` collection is a community demo and PoC written by Nuno Martins (Red Hat TMM)
and adopted by the Red Hat Technical Marketing team.

**Status:** Unsupported. Not on Automation Hub. No Red Hat Support. No SLA.
GPS must validate all content before use in a customer engagement.

**Canonical repo:** https://github.com/ansible-tmm/pqc.ansible
**Implementation guide:** https://ansible-tmm.github.io/solution-guides/README-PQC-Discovery
**Blog post:** https://www.redhat.com/en/blog/automate-pqc-discovery-remediation-ansible

### What it covers (RHEL 8/9/10)

**Discovery (read-only):**

| Category | What is read |
|----------|-------------|
| OpenSSL runtime | Version, TLS 1.3 groups, KEM algorithms, providers |
| Trust stores | System (`/etc/pki/tls/certs`), NSS (`certutil`), Java (`keytool`) |
| TLS listeners | Ports 443, 8443, 636, 993, 995, negotiated group, cipher, TLS 1.3 handshake |
| SSH | Host key algorithms on disk, effective `sshd -T` KEX / ciphers / MACs |
| RHEL crypto-policy | Active policy name, FIPS mode, back-ends (OpenSSL, OpenSSH, GnuTLS, NSS, Java, Libreswan, Kerberos, BIND) |
| nginx / Apache | `ssl_protocols` / `SSLProtocol` (read-only) |
| Manual-only | Service certs, private key paths, IPsec, certmonger, IdM/Dogtag, app keystores, 389 DS, DNSSEC |

**Windows:** `crypto_posture_snapshot_windows` reads Schannel groups, OpenSSH for Windows, and
LocalMachine certificate store (read-only; no Windows remediation role exists yet).

### Output formats

| Format | Produced by |
|--------|------------|
| CycloneDX v1.6 CBOM | `pqc.ansible.generate_cbom` module |
| CFF v1.0.0 (Common Findings Format) | `pqc.ansible.normalize_pqc` module |
| HTML fleet report | `report_server` role (nginx on port 8080) |
| JSON fleet report | Written alongside the HTML report |
| Per-host profile decision JSON | `pqc.ansible.qualify_profile` module |

### RHEL version tiers

| Tier | RHEL versions | PQC support level |
|------|--------------|-------------------|
| PQC-native | RHEL 10.1+ | Full PQC algorithm support built-in; no extra config needed |
| Transitional | RHEL 10.0, RHEL 9.7+ | PQC capable with hybrid approach via crypto-policy |
| Legacy | RHEL 8.x, RHEL 9.0-9.6 | Classical only; remediation via `:PQ` crypto-policy subpolicy |

### Compliance profiles (6 built-in)

| Profile | Applies to | Minimum bar | Automated change |
|---------|-----------|------------|-----------------|
| `nist-ir-8547` | all hosts | PQ keys; deny from 2036 | `:PQ` subpolicy, SSH, nginx |
| `nist-ir-8547-high-impact` | `high-impact`, `hva` | TLS 1.3 + PQ keys | nginx locked to TLS 1.3 |
| `bsi-tr-02102-1` | all hosts | Hybrid required; pure PQC fails | SSH drop-in + nginx groups |
| `eu-pqc-high-risk` | `finance`, `critical-infrastructure` | Hybrid + firmware evidence | SSH drop-in + nginx groups |
| `cnsa-2.0` | all hosts | ML-KEM-1024, not ML-KEM-768 | None; gap stays manual |
| `pci-dss-12.3.3` | `cardholder`, `pci` | CBOM exists and is under 365 days old | None; scan is the inventory |

Each host gets a verdict per profile: **allow / deprecated / deny / not_applicable**.
A NIST IR 8547 result can allow an algorithm that CNSA 2.0 denies. Run both when both apply.

### Remediation roles

| Role | What it changes | Safety |
|------|----------------|--------|
| `remediate_crypto_policy` | Appends `:PQ` subpolicy; restarts sshd | Skips FIPS hosts unless `remediate_crypto_allow_fips=true` |
| `remediate_sshd` | Writes `10-pqc-kex.conf` drop-in with hybrid KEX | Only when `update-crypto-policies` absent |
| `remediate_nginx_tls` | Sets hybrid TLS curve list | Only when `update-crypto-policies` absent |
| `remediate_from_plan` | Applies automatable portion of a CBOM-driven plan | Manual items are reported, never executed |

Crypto-policy subpolicy application order: PQC first, then PQ, then TEST-PQ (first match wins).

All roles: dry-run via `pqc_safe_dry_run=true` (default). Built-in rollback: failed `sshd -t` or
`nginx -t` removes the drop-in automatically before the service is restarted.

### What pqc.ansible does NOT cover

| Gap | Category |
|-----|----------|
| JBoss EAP crypto discovery and remediation | Discovery + Remediation |
| JWS (JBoss Web Server / Tomcat) | Discovery + Remediation |
| JBCS Apache httpd (beyond basic SSLProtocol read) | Discovery + Remediation |
| Database encryption metadata (PostgreSQL, MySQL) | Discovery only |
| Network device crypto settings (Cisco, Arista, Juniper) | Discovery only |
| PQC certificate issuance | Remediation (Vault is a classical CA; pending upstream) |
| Windows remediation | Remediation (read-only snapshot only) |
| Source-code scanning | Out of scope entirely |

Custom GPS roles for the above go in the `roles/` directory of this starter project.

---

## 4. Responsibilities

| Team | Role in this engagement |
|------|------------------------|
| **SecOps / CISO** | Define the PQC posture policy. Identify which profiles and verdicts are acceptable. Maintain auditable risk records. |
| **ITOps** | Run discovery. Review dry-run output. Apply approved remediations during change windows. |
| **Ansible Automation Platform** | Bridges both: SecOps governs posture via profiles and policy-as-code (OPA Rego). ITOps applies deterministic automation. |

GPS role: configure and run the automation, interpret the outputs, guide the customer through
each phase, document what stays manual.

---

## 5. Prerequisites

### Tools needed on the engineer's workstation

| Tool | Minimum version | Install |
|------|----------------|---------|
| `ansible-builder` | 3.x | `pip install ansible-builder` |
| `ansible-navigator` | latest | `pip install ansible-navigator` |
| `podman` or `docker` | any recent | OS package manager |
| `git` | any | OS package manager |
| SSH access to managed nodes | with `become` | Customer environment |

### AAP Controller (for production runs)

- Controller 2.4+ with execution environment support
- A container registry accessible from Controller execution nodes
- Credentials for managed RHEL hosts (SSH key pair)
- A persistent host in the inventory to serve reports (Linux, SSH-accessible, can run nginx)

### Customer environment checks before you start

- [ ] AAP inventory populated with all RHEL hosts to scan
- [ ] SSH connectivity from Controller execution nodes to managed hosts (port 22)
- [ ] `become` works on all managed hosts (sudo or similar)
- [ ] A persistent host identified for `pqc_report_host` (not an execution node)
- [ ] Firewall allows port 8080 from your workstation to the report host (for viewing the HTML report)
- [ ] FIPS mode status known for each host (affects remediation path)

---

## 6. Environment Setup

### Step 1: Clone this repo

```bash
git clone https://github.com/iamgini/ansible-pqc-starter.git
cd ansible-pqc-starter
```

### Step 2: Build the execution environment

The EE bakes `pqc.ansible` and `ansible.posix` into a container image. Build it once; run it
anywhere with ansible-navigator or AAP Controller.

```bash
ansible-builder build -f ee/execution-environment.yml -t pqc-ee:latest -v3
```

This pulls the `pqc.ansible` collection from GitHub main at build time. If you need a pinned
version, edit `ee/requirements.yml` before building.

### Step 3: Configure the inventory

Copy the example and edit it:

```bash
cp inventory/example.ini inventory/hosts.ini
```

Assign hosts to the right groups based on the profiles you will evaluate:

```ini
[rhel_hosts]
rhel01.example.com
rhel02.example.com

[high-impact]
rhel01.example.com

[finance]
rhel01.example.com
rhel02.example.com

[report_hosts]
report01.example.com
```

**Group reference:**

| Group | Profile that uses it |
|-------|---------------------|
| (all hosts) | `nist-ir-8547`, `bsi-tr-02102-1`, `cnsa-2.0` |
| `high-impact` or `hva` | `nist-ir-8547-high-impact` |
| `finance` or `critical-infrastructure` | `eu-pqc-high-risk` |
| `cardholder` or `pci` | `pci-dss-12.3.3` |

### Step 4: Set key variables

Edit `inventory/group_vars/all.yml` or pass as extra vars. The critical ones:

```yaml
# Which profiles to evaluate (comma-separated list)
pqc_profiles:
  - nist-ir-8547
  - bsi-tr-02102-1
  - pci-dss-12.3.3

# REQUIRED for AAP Controller: host that receives and serves the reports
pqc_report_host: report01.example.com

# Always start with dry-run true
pqc_safe_dry_run: true

# For FIPS hosts (not a FIPS 140 claim; enables the crypto-policy change only)
# remediate_crypto_allow_fips: false
```

### Step 5: Push the EE to your registry (AAP Controller only)

```bash
podman push pqc-ee:latest <your-registry>/pqc-ee:latest
```

Add `pqc-ee` as an execution environment in Controller and assign it to job templates.

---

## 7. Delivery Workflow

The recommended sequence is:

```
01-discover  ->  02-assess  ->  review  ->  03-remediate (dry-run)  ->  03-remediate (apply)  ->  01-discover (verify)
```

For ongoing posture management, schedule `01-discover` on a recurring AAP schedule and use
`04-drift` to detect and alert on regressions.

---

### Phase 1: Discovery (read-only)

**Playbook:** `playbooks/01-discover.yml`

**What it does:**
- Runs `crypto_posture_snapshot` on every host in the inventory (read-only; no changes)
- Generates one CycloneDX CBOM per host
- Scores each CBOM against each configured profile
- Writes an HTML and JSON fleet report with verdicts

**Run locally (ansible-navigator):**

```bash
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.ini
```

Reports are written to `/tmp/pqc-reports/` on your workstation (via the volume mount in
`ansible-navigator.yml`).

**Run on AAP Controller:**

Create a job template:
- Execution environment: `pqc-ee`
- Playbook: `playbooks/01-discover.yml`
- Inventory: your inventory
- Extra vars: `pqc_report_host: report01.example.com` (required; see Section 8)

After the job completes, open the fleet report:

```
http://report01.example.com:8080/
```

**Useful extra vars:**

```bash
# Evaluate against a future deadline (e.g. NIST IR 8547's 2036 cutoff)
-e pqc_as_of=2036-01-01

# Also write per-host remediation assessment JSON (saves a separate 02-assess run)
-e pqc_write_asset_report=true
```

**What to look for in the HTML fleet report:**

- **deny**: host has algorithm(s) that the profile rejects. Act now.
- **deprecated**: host will reach `deny` by the profile's milestone date. Plan remediation.
- **allow**: host meets the profile's current bar.
- **not_applicable**: host is not in the required inventory group for this profile.

---

### Phase 2: Remediation assessment (read-only)

**Playbook:** `playbooks/02-assess.yml`

**What it does:**
- Runs the same discovery as Phase 1
- For each host, produces a JSON file at `/tmp/pqc-reports/remediation/<hostname>.json`
- Each JSON splits items into:
  - `deploy`: roles that can be run now without a PQC CA (SSH, crypto-policy, nginx)
  - `manual`: certificates, keys, and services that require vendor or CA action

**Run:**

```bash
ansible-navigator run playbooks/02-assess.yml -i inventory/hosts.ini
```

**Review the output before proceeding.** Confirm the `deploy` list matches your change window
scope and that the `manual` items are documented for the customer.

---

### Phase 3: Remediation

**Playbook:** `playbooks/03-remediate.yml`

This is the only playbook that changes host configuration. Always run dry-run first.

**Step 1: Dry-run (default)**

```bash
ansible-navigator run playbooks/03-remediate.yml -i inventory/hosts.ini
```

`pqc_safe_dry_run=true` is the default. No changes are written. The play output shows what
would happen.

**Step 2: Review the dry-run output carefully.**

Check that:
- The right hosts are targeted
- The right roles would be applied (crypto-policy vs sshd drop-in vs nginx)
- No FIPS hosts are in scope unless `remediate_crypto_allow_fips=true` is intended

**Step 3: Apply (after change control approval)**

```bash
ansible-navigator run playbooks/03-remediate.yml -i inventory/hosts.ini \
  -e pqc_safe_dry_run=false
```

**What each remediation role does:**

| Role | RHEL condition | Change made |
|------|---------------|-------------|
| `remediate_crypto_policy` | RHEL with `update-crypto-policies` present | Appends `:PQ` subpolicy; order: PQC then PQ then TEST-PQ; restarts sshd |
| `remediate_sshd` | No `update-crypto-policies` | Writes `/etc/ssh/sshd_config.d/10-pqc-kex.conf` with hybrid KEX |
| `remediate_nginx_tls` | nginx present, no `update-crypto-policies` | Sets hybrid TLS curve list in nginx config |

**Safety mechanisms:**
- `sshd -t` runs before `sshd` restart. If it fails, the drop-in is removed and the restart is skipped.
- `nginx -t` runs before nginx reload. Same pattern.
- Classical algorithms remain in place. This is additive, not a replacement.
- Service certificates are not touched. CNSA 2.0 and PCI DSS profiles make no host changes.

**To target a specific profile:**

```bash
ansible-navigator run playbooks/03-remediate.yml -i inventory/hosts.ini \
  -e pqc_remediate_profile=bsi-tr-02102-1 \
  -e pqc_safe_dry_run=false
```

---

### Phase 4: Verification

Re-run discovery after remediation to confirm the verdicts improved:

```bash
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.ini
```

The new CBOM is the auditable evidence that the change took effect. Compare the fleet report
verdicts before and after. Hosts previously showing `deprecated` or `deny` for SSH KEX or
crypto-policy should now show `allow`.

TLS handshake verification (optional, run from a separate client):

```bash
openssl s_client -connect <host>:443 -groups X25519MLKEM768 2>&1 | grep "Server Temp Key"
```

---

### Phase 5: Continuous compliance and drift detection

**Save a baseline:**

```bash
cp -r /tmp/pqc-reports /tmp/pqc-reports-baseline
```

**After any change (patch, config change, certificate rotation):**

```bash
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.ini

ansible-navigator run playbooks/04-drift.yml -i inventory/hosts.ini \
  -e pqc_baseline_dir=/tmp/pqc-reports-baseline \
  -e pqc_current_dir=/tmp/pqc-reports
```

The drift playbook fails the job if any of the following changed between runs:
- Profile verdict (allow -> deprecated or deprecated -> deny)
- Crypto-policy name
- SSH KEX algorithms
- A classical-only algorithm appeared

**On AAP Controller:** Create a scheduled job template for `01-discover.yml` to run weekly
or daily. Alert on job failure. Use `04-drift.yml` as a post-discovery verification step.

---

## 8. AAP Controller: Report Persistence

This is the most common mistake in AAP deployments.

### What happens without pqc_report_host

The EE container runs the playbook, writes CBOMs and the fleet report to `/tmp/pqc-reports/`
inside the container, and then the container exits. Everything in `/tmp/pqc-reports/` is gone.
No reports, no evidence, nothing to show the customer.

### What happens with pqc_report_host

During the playbook run (before the container exits), the `report_server` role:
1. SSH connects to the `pqc_report_host` using the standard inventory credentials
2. Installs and starts nginx on port 8080
3. Copies all CBOMs and the HTML/JSON fleet report to the host
4. Reports remain accessible at `http://<pqc_report_host>:8080/` after the job ends

### Setup

**Step 1:** Add the report host to your inventory:

```ini
[report_hosts]
report01.example.com
```

**Step 2:** Set the variable (in `group_vars/all.yml` or as a job template extra var):

```yaml
pqc_report_host: report01.example.com
```

**Step 3:** Confirm the report host is reachable from Controller execution nodes on port 22,
and that port 8080 is open to your engineering workstation.

### Subsequent runs

Each discovery run overwrites the HTML fleet report and writes new per-host CBOMs with a
run timestamp in the filename. Old CBOMs are not deleted; they accumulate on the report host.
This gives you a full audit trail.

### Local runs (ansible-navigator)

No action needed. `ansible-navigator.yml` volume-mounts `/tmp/pqc-reports` from your
workstation into the EE container. Reports land on your local filesystem and survive after
the container exits.

---

## 9. FIPS Hosts

Hosts running in FIPS mode require explicit opt-in for the `:PQ` crypto-policy subpolicy.

```yaml
remediate_crypto_allow_fips: true
```

**This is not a FIPS 140 validation claim.** Setting this variable only allows the collection
to modify the crypto-policy on FIPS hosts. The resulting configuration has not been
FIPS 140 validated. Confirm acceptability with the customer's security team before applying
to any FIPS-compliant system.

---

## 10. Reading the CBOM

Each host produces a `<hostname>.cbom.json` file in CycloneDX v1.6 format.

Key sections to review:

| CBOM section | What it shows |
|-------------|--------------|
| `components[].type == "cryptographic-asset"` | Every cryptographic algorithm, key, and cipher found |
| `components[].cryptoProperties.algorithmProperties.primitive` | Algorithm family (ML-KEM, RSA, AES, etc.) |
| `vulnerabilities[]` | Profile verdict per algorithm (allow / deprecated / deny) |
| `metadata.timestamp` | When the scan ran; used by `pqc_as_of` evaluation |

To ingest a CBOM from a third-party scanner and evaluate it against a profile:

```bash
ansible-navigator run playbooks/remediate_from_cbom.yml -i inventory/hosts.ini \
  -e cbom_input=/path/to/external.cbom.json
```

This runs OPA Rego evaluation against the CBOM and applies the automatable portion of the
resulting plan.

---

## 11. What Stays Manual

The following items are discovered and reported but cannot be automated by this collection.
Document them explicitly in the customer deliverable.

| Item | Why manual |
|------|-----------|
| Service certificate replacement | Requires a PQC-capable CA; HashiCorp Vault cannot issue PQC certs yet |
| Application keystore migration | App-specific; no generic role |
| IdM / Dogtag certificate inventory | No role; certmonger integration pending |
| 389 DS certificates | No role |
| DNSSEC public keys | Requires DNS provider action |
| IPsec / Libreswan keys | No role |
| JBoss EAP TLS config | No upstream role; custom GPS development required |
| JWS / Tomcat TLS config | No upstream role; custom GPS development required |
| JBCS Apache httpd (full) | Partial read only; custom GPS development required |
| Database TLS (PostgreSQL, MySQL) | Discovery only; remediation deferred |
| Network device SSH / TLS | Discovery only; no remediation role |
| CNSA 2.0 host changes | Report only; no automated change |
| PCI DSS host changes | Report only (inventory is the deliverable) |
| Windows remediation | Read-only snapshot; no remediation role |

---

## 12. Extending with Custom Roles

For gaps not covered by upstream, build custom roles and place them in `roles/` in this repo.
Follow the same patterns as the upstream collection:

- Role must be read-only by default; offer a `dry_run` mode
- Discovery output must go into `pqc_crypto_report` fact so `normalize_pqc` and `generate_cbom`
  can consume it without modification
- Remediation must run a config test (equivalent of `sshd -t`) before the service restart
- Support `pqc_safe_dry_run=true` as the default safe state

See the upstream RFE in `github-issue-rfe.md` for the design notes on each gap.

---

## 13. Customer Communication Guide

### Opening conversation

Frame the engagement around the HNDL threat, not algorithm theory. The question for the
customer is: "If someone is recording your encrypted traffic today, what happens when they
can decrypt it in 10 years?"

NIST IR 8547 is the most broadly applicable profile. Start there for most customers.
Financial sector customers with PCI DSS scope should run `pci-dss-12.3.3` in parallel.

### Interpreting the fleet report with the customer

- Show the HTML report on the report host (port 8080)
- Walk through each profile verdict column
- For `deny` rows: explain which algorithm triggered it and what the automated fix does
- For `deprecated` rows: establish the customer's target date and work backward

### The hybrid approach

During transition, algorithms are layered: a post-quantum algorithm runs alongside RSA or ECC.
This preserves protection if either mechanism is compromised and avoids breaking existing
access paths. It is additive, not a replacement.

### Setting expectations

Tell the customer clearly:
1. The collection handles RHEL OS-layer SSH, TLS, and crypto-policy. Everything else is manual
   or requires custom development.
2. Certificate rotation is blocked until a PQC CA is available. Vault cannot issue PQC certs yet.
3. This is a multi-year program. The CBOM inventory from this engagement is the foundation for
   everything that follows.

---

## 14. Standards Reference

| Standard | Algorithm | FIPS ID | Use |
|----------|-----------|---------|-----|
| NIST IR 8547 | Transition timeline and algorithm status | | Framework profile |
| ML-KEM | Key encapsulation | FIPS 203 | Key exchange replacement |
| ML-DSA | Digital signatures | FIPS 204 | Signing replacement |
| SLH-DSA | Hash-based signatures | FIPS 205 | Signing alternative |
| CNSA 2.0 | NSA algorithm suite | | Highest assurance profile |
| BSI TR-02102-1 | German BSI guidance | | EU-jurisdiction profile |
| CycloneDX v1.6 | CBOM format | | Inventory output format |

Hybrid approach: ML-KEM + X25519 (key exchange), ML-DSA + ECDSA (signatures). Both must be
present and negotiated for the connection to count as hybrid.

---

## 15. References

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
| NIST IR 8547 | https://csrc.nist.gov/pubs/ir/8547/ipd |
| NIST ML-KEM FIPS 203 | https://csrc.nist.gov/pubs/fips/203/final |
| NIST ML-DSA FIPS 204 | https://csrc.nist.gov/pubs/fips/204/final |
| NIST SLH-DSA FIPS 205 | https://csrc.nist.gov/pubs/fips/205/final |
| CNSA 2.0 | https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF |
| BSI TR-02102-1 | https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html |
| CycloneDX CBOM spec | https://cyclonedx.org/capabilities/cbom/ |
