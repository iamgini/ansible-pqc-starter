# CPF PQC GPS Engagement: Research Reference

## Background

Red Hat GPS is scoping a Post-Quantum Cryptography (PQC) readiness engagement for a
financial-sector customer. The engagement leverages the `pqc.ansible` community collection
as the primary automation vehicle, with two delivery scopes:

- **Scope 1**: PQC Discovery and Reporting across all AAP-managed nodes
- **Scope 2**: PoC PQC Remediation on 5 x RHEL managed nodes

## Key Links

### pqc.ansible collection

| Resource | URL |
|----------|-----|
| Canonical repo (ansible-tmm) | https://github.com/ansible-tmm/pqc.ansible |
| Author's original repo (nmartins0611) | https://github.com/nmartins0611/pqc.ansible |
| Collection README | https://github.com/ansible-tmm/pqc.ansible/blob/main/README.md |
| Framework profiles | https://github.com/ansible-tmm/pqc.ansible/tree/main/profiles |
| Playbooks | https://github.com/ansible-tmm/pqc.ansible/tree/main/playbooks |
| Roles | https://github.com/ansible-tmm/pqc.ansible/tree/main/roles |
| Execution environment spec | https://github.com/ansible-tmm/pqc.ansible/tree/main/ee |
| Crypto-agility demo/lab | https://github.com/ansible-tmm/pqc.ansible/tree/main/examples/crypto-agility |
| Presentation deck (breakout) | https://github.com/ansible-tmm/pqc.ansible/tree/main/decks |
| Implementation guide | https://ansible-tmm.github.io/solution-guides/README-PQC-Discovery |

### Standards and frameworks referenced in profiles

| Standard | Reference |
|----------|-----------|
| NIST IR 8547 | https://csrc.nist.gov/pubs/ir/8547/ipd |
| NIST ML-KEM (FIPS 203) | https://csrc.nist.gov/pubs/fips/203/final |
| NIST ML-DSA (FIPS 204) | https://csrc.nist.gov/pubs/fips/204/final |
| NIST SLH-DSA (FIPS 205) | https://csrc.nist.gov/pubs/fips/205/final |
| CNSA 2.0 | https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF |
| BSI TR-02102-1 | https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html |
| CycloneDX CBOM spec | https://cyclonedx.org/capabilities/cbom/ |
| CFF (Common Findings Format) | https://github.com/ansible-tmm/pqc.ansible (embedded in collection) |

### Red Hat background

| Resource | URL |
|----------|-----|
| Red Hat PQC overview | https://www.redhat.com/en/topics/security/post-quantum-cryptography |
| Red Hat PQC readiness portal | https://access.redhat.com/security/pqc |
| AAP product page | https://www.redhat.com/en/technologies/management/ansible |
| Press release: No-Cost PQC Readiness Review (Dec 17, 2026) | https://www.redhat.com/en/about/press-releases/red-hat-launches-no-cost-post-quantum-cryptography-readiness-review-helping-organizations-assess-emerging-quantum-threats |
| Overview: Navigate quantum-safe cryptography with Red Hat Consulting (Dec 16, 2026) | https://www.redhat.com/en/resources/navigate-quantum-safe-cryptography-overview |
| Blog: Automate PQC discovery and remediation with Ansible (Dec 9, 2026) | https://www.redhat.com/en/blog/automate-pqc-discovery-remediation-ansible |
| Blog: Crypto-agility practical steps | https://www.redhat.com/en/blog/crypto-agility-practical-steps-deploying-post-quantum-cryptography |
| 4 steps to prepare for PQC (checklist) | https://www.redhat.com/en/resources/4-steps-prepare-post-quantum-cryptography-checklist |
| Schedule a no-cost PQC Readiness Review | https://www.redhat.com/en/engage/assess-pqc-readiness |

## Red Hat Consulting PQC Offer (announced Dec 17, 2026)

Red Hat Consulting launched a globally available, no-cost PQC Readiness Review on December 17, 2026.
This is directly relevant context for the GPS engagement being scoped here.

### Why now

- "Harvest now, decrypt later" attacks are already active: adversaries collect encrypted data today
  for future decryption once quantum computing matures.
- U.S. NSA issued a December 2, 2026 warning that quantum computing "presents a significant threat
  to cryptographic systems protecting sensitive information."
- Transitioning cryptography is a multi-year effort, not a single update.

### Three-phase consulting approach

| Phase | Focus | Key deliverable |
|-------|-------|-----------------|
| 1 (no cost) | Baseline assessment | Inventory of Red Hat estate + prioritized migration plan |
| 2 | Upgrades, workshops, complex workloads | CBOM, impact-ranked risk report, executive summary, phased roadmap |
| 3 | Remediation and modernization | Secured SOE, certificate lifecycle management, crypto-agility at scale |

**Phase 1** covers RHEL, OpenShift, and Ansible Automation Platform. It maps directly to what
the `pqc.ansible` collection automates (scope 1 of this engagement).

**Phase 2** workshops produce a Cryptographic Bill of Materials (CBOM), which aligns with the
`generate_cbom` module output from the collection. Complex or non-upgradeable workloads (JBoss EAP,
JBCS, databases) fall into this phase as custom GPS development.

**Phase 3** operationalizes the outcome: certificate lifecycle management, crypto-agile pipelines, and
sustained compliance, extending beyond the initial PoC scope of this engagement.

### Engagement positioning note

This engagement (financial-sector customer, AAP-managed RHEL) fits squarely within the Phase 1
scope of the standard GPS offer. The discovery and PoC remediation work we are proposing is the
execution layer that follows the no-cost review. Consider referencing the standard GPS offer when
positioning the engagement internally and in customer-facing communications.

## Repo relationship: ansible-tmm vs nmartins0611

`nmartins0611/pqc.ansible` is Nuno Martins' original personal dev repo, an earlier and simpler state
of the work. `ansible-tmm/pqc.ansible` is where it was adopted by the Red Hat Technical Marketing
team and is the current, complete version.

**Always reference `ansible-tmm/pqc.ansible` for delivery planning.**

| Feature | ansible-tmm | nmartins0611 |
|---------|-------------|--------------|
| Framework profiles (6) | Yes | No |
| Framework remediation roles | Yes | No |
| `discover_and_qualify.yml` | Yes | No |
| `remediate_framework.yml` | Yes | No |
| Presentation decks | Yes | No |
| Crypto-agility lab examples | Yes | No |
| Core snapshot + remediation roles | Yes | Yes |

## Collection capability summary

> **Status: Demo / PoC, unsupported. No Red Hat Support. No SLA. Not on Automation Hub.**
> GPS must validate all content before use in a customer engagement.

### RHEL version tiers

| Tier | Versions | PQC support level |
|------|----------|-------------------|
| PQC-native | RHEL 10.1+ | Full PQC algorithm support built-in |
| Transitional | RHEL 10.0, RHEL 9.7+ | PQC capable with hybrid approach |
| Legacy | RHEL 8.x, RHEL 9.0-9.6 | Classical only; remediation via crypto-policy subpolicy |

### Discovery: what `crypto_posture_snapshot` reads (RHEL 8/9/10)

| Category | Detail |
|----------|--------|
| OpenSSL runtime | Version, TLS 1.3 groups, KEM algorithms, providers |
| Trust stores | System (`/etc/pki/tls/certs`), NSS (`certutil`), Java (`keytool`) |
| TLS listeners | Ports 443, 8443, 636, 993, 995, negotiated group, cipher, TLS 1.3 handshake |
| SSH | Host key algorithms on disk, effective `sshd -T` KEX / ciphers / MACs |
| RHEL crypto-policy | Active policy name, FIPS mode, back-ends |
| nginx / Apache | `ssl_protocols` / `SSLProtocol` (read-only) |
| Manual-only assets | Service certs, private key paths, IPsec, certmonger, IdM, app keystores, 389 DS, DNSSEC |

Windows: `crypto_posture_snapshot_windows` reads Schannel groups, OpenSSH for Windows, and
LocalMachine certificate store. No Windows remediation role exists yet.

### Output formats

| Format | Module / role |
|--------|--------------|
| CycloneDX v1.6 CBOM | `pqc.ansible.generate_cbom` |
| CFF v1.0.0 | `pqc.ansible.normalize_pqc` |
| HTML fleet report | `playbooks/templates/profile_report.html.j2` |
| JSON fleet report | `playbooks/templates/profile_report.json.j2` |
| Per-host profile decision | `pqc.ansible.qualify_profile` |

### Framework profiles

| Profile | Scope (inventory group) | Automated change |
|---------|------------------------|-----------------|
| `nist-ir-8547` | every host | `:PQ` subpolicy, SSH, nginx |
| `nist-ir-8547-high-impact` | `high-impact` / `hva` | As above + nginx locked to TLS 1.3 |
| `bsi-tr-02102-1` | every host | SSH drop-in + nginx groups (no crypto-policies) |
| `eu-pqc-high-risk` | `finance` / `critical-infrastructure` | SSH drop-in + nginx groups only |
| `cnsa-2.0` | every host | None; gap stays manual |
| `pci-dss-12.3.3` | `cardholder` / `pci` | None; scan is the inventory |

### Remediation roles (automated)

| Role | What it changes | Notes |
|------|----------------|-------|
| `remediate_crypto_policy` | Appends `:PQ` subpolicy; restarts sshd only | RHEL 8/9/10; skips FIPS unless opt-in |
| `remediate_sshd` | Writes `10-pqc-kex.conf` drop-in with hybrid KEX | Only when `update-crypto-policies` absent |
| `remediate_nginx_tls` | Sets hybrid TLS curve list | Only when `update-crypto-policies` absent |
| `remediate_from_plan` | Applies automatable portion of a CBOM-driven plan | Manual items are reported, never executed |

Crypto-policy subpolicy application order: PQC first, then PQ, then TEST-PQ (first match wins).

All remediation roles support `pqc_safe_dry_run=true`. SSH and nginx changes are validated
(`sshd -t` / `nginx -t`) and rolled back on failure.

## Gap analysis: what the collection does NOT cover

| Gap | Category | Notes |
|-----|----------|-------|
| JBoss EAP crypto discovery | Discovery | No role; covers RHEL OS layer only |
| JBoss EAP crypto remediation | Remediation | No role |
| JWS (JBoss Web Server) discovery | Discovery | No role |
| JWS crypto remediation | Remediation | No role |
| JBCS Apache httpd discovery | Discovery | Only `SSLProtocol` read via nginx/Apache regex; no JBCS-specific role |
| Apache httpd TLS remediation | Remediation | `remediate_nginx_tls` is nginx-only |
| Database encryption metadata | Discovery | Not covered |
| Network device crypto settings | Discovery | Not covered |
| PQC certificate issuance | Remediation | Vault is classical CA; pending upstream PQC CA support |
| Windows remediation | Remediation | Read-only snapshot only; no remediation role |
| Source-code scanning | Discovery | Out of scope; noted as "dedicated tool" in collection README |

## GPS scope delivery fit

### Scope 1: Discovery and Reporting

| Sub-scope | Fit | Notes |
|-----------|-----|-------|
| RHEL SSH, TLS, OS crypto-policy discovery | Full | `discover_and_qualify.yml` out of the box |
| JBoss EAP / JWS discovery | None | Custom GPS role development required |
| JBCS Apache httpd discovery | Partial | Only `SSLProtocol`; custom role needed for full coverage |
| Database encryption discovery | None | Custom development required |
| Network device discovery | None | Custom development required |
| CycloneDX CBOM export | Full | `generate_cbom` module |
| CFF export | Full | `normalize_pqc` module |

### Scope 2: PoC Remediation (5 x RHEL nodes)

| Remediation target | Fit | Role |
|-------------------|-----|------|
| OS SSH hybrid KEX | Full | `remediate_sshd` / `remediate_crypto_policy` |
| Apache httpd TLS (JBCS) | None | Custom role required |
| JBoss EAP crypto | None | Custom role required |
| Rescan + verification | Full | Re-run `discover_and_qualify.yml`; built-in validation |

## Delivery architecture notes

- **Not on Automation Hub**: install from GitHub or build a local tarball
- **Execution environment**: build from `ee/execution-environment.yml`; push to a registry Controller can pull
- **Report persistence (critical difference between run modes)**:
  - **ansible-navigator (local)**: `ansible-navigator.yml` volume-mounts `/tmp/pqc-reports` into the
    EE container, so reports land on the control-node filesystem and survive after the run. No extra
    action needed.
  - **AAP / Controller**: the EE container is ephemeral. `/tmp/pqc-reports` is deleted the moment the
    job exits. You must transfer reports out of the container before it stops. Set `pqc_report_host`
    to a persistent inventory host; the `report_server` role copies all CBOMs and the HTML fleet report
    there (nginx on port 8080) during the play. Without this, all scan evidence is lost.
- **FIPS hosts**: `remediate_crypto_allow_fips=true` required to apply `:PQ` on FIPS systems; not a FIPS 140 validation claim
- **PQC certificates**: blocked until HashiCorp Vault can issue PQC certs; classical Vault issuance
  does not improve the PQC score
