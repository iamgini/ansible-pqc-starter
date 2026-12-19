# CLAUDE.md: ansible-pqc-starter

## What this repo is

A thin AAP project wrapper around the `pqc.ansible` community collection.
All discovery and remediation logic is upstream. This repo provides:
- Playbooks that import upstream collection playbooks via FQCN
- Inventory templates with the group conventions the profiles expect
- Safe defaults in `group_vars/all.yml`
- An EE spec for AAP Controller
- A step-by-step runbook and comprehensive delivery guide

## Repo conventions

- Playbooks are thin single-line `import_playbook` wrappers. Keep them that way.
- All `pqc_*` defaults live in `inventory/group_vars/all.yml`. Do not scatter defaults into playbooks.
- `roles/` is for future custom roles (JBoss EAP, JBCS, database, network). Nothing goes there yet.
- Keep content generic and community-friendly.
- No em-dashes in any file. Use commas, colons, or semicolons instead.

## GPS engagement context

This repo was originally scoped around a Red Hat GPS (Global Professional Services) PQC readiness
engagement for a financial-sector customer running Red Hat products under AAP management.

The engagement references the community `pqc.ansible` collection as the primary automation vehicle.

## Red Hat GPS PQC consulting offer (announced Dec 17, 2026)

Red Hat Consulting launched a no-cost **PQC Readiness Review** globally on December 17, 2026.
This engagement maps to that offer's execution layer.

| Phase | Cost | Deliverable |
|-------|------|-------------|
| 1: Baseline assessment | No cost | Estate inventory, product readiness analysis, prioritized migration plan |
| 2: Upgrades and workshops | Paid | CBOM, impact-ranked risk report, phased roadmap, executive summary |
| 3: Remediation and modernization | Paid | Secured SOE, certificate lifecycle management, crypto-agility at scale |

The discovery and PoC remediation work in this engagement (scopes 1 and 2) corresponds to
Phases 1 and 2 of the standard GPS offer. The no-cost review can serve as a pre-sales entry
point for the customer, with this engagement as the follow-on execution.

Key links:
- Press release: https://www.redhat.com/en/about/press-releases/red-hat-launches-no-cost-post-quantum-cryptography-readiness-review-helping-organizations-assess-emerging-quantum-threats
- Consulting overview: https://www.redhat.com/en/resources/navigate-quantum-safe-cryptography-overview
- Schedule the no-cost review: https://www.redhat.com/en/engage/assess-pqc-readiness

## Key repositories

| Repo | Role |
|------|------|
| `ansible-tmm/pqc.ansible` | Canonical / current version (Red Hat TMM-adopted) |
| `nmartins0611/pqc.ansible` | Author's original dev repo, older and fewer features |

The `ansible-tmm` repo is the definitive reference for capability assessment and delivery planning.

## Collection status

`pqc.ansible` v1.0.0 is an **unsupported demo / PoC**.
- Not on Automation Hub
- No Red Hat Support, no SLA
- GPS must validate every playbook/role before using it in a customer engagement
- Installed from GitHub (`main` branch) or as a local tarball

## What the collection covers (for RHEL 8/9/10)

### Discovery (`crypto_posture_snapshot` role, read-only)

- OpenSSL runtime: version, TLS 1.3 groups, KEM algorithms, providers
- System, NSS (certutil), and Java (keytool) trust stores
- TLS listeners on 443, 8443, 636, 993, 995, negotiated group, cipher, TLS 1.3 handshake
- SSH host keys + live `sshd -T` KEX / cipher / MACs
- RHEL crypto-policy: name, FIPS mode, back-ends (OpenSSL, OpenSSH, GnuTLS, NSS, Java, Libreswan, Kerberos, BIND)
- nginx `ssl_protocols` / Apache `SSLProtocol` (read only; no JBCS-specific role)
- Also collected / left manual: service certs, private key paths, IPsec, certmonger, IdM/Dogtag,
  application keystores, 389 DS certificates, DNSSEC public keys

### Output formats

- CycloneDX v1.6 CBOM (`generate_cbom` module)
- CFF v1.0.0 / Common Findings Format (`normalize_pqc` module)
- HTML + JSON fleet report (served by `report_server` role via nginx on port 8080)
- Per-host profile decision JSON

### Framework profiles (6 built-in)

| Profile | Scope | Key bar | Safe automated change |
|---------|-------|---------|----------------------|
| `nist-ir-8547` | every host | PQ keys; deny from 2036 | `:PQ` subpolicy, SSH, nginx |
| `nist-ir-8547-high-impact` | `high-impact` / `hva` groups | TLS 1.3 + PQ keys | nginx held to TLS 1.3 |
| `bsi-tr-02102-1` | every host | Hybrid required; pure PQC fails | SSH drop-in + nginx groups |
| `eu-pqc-high-risk` | `finance` / `critical-infrastructure` | Hybrid + firmware evidence | SSH drop-in + nginx groups |
| `cnsa-2.0` | every host | ML-KEM-1024 (not 768) | None; gap stays manual |
| `pci-dss-12.3.3` | `cardholder` / `pci` groups | CBOM inventory, age < 365 days | None; scan is the inventory |

### Remediation roles (automated)

| Role | What it changes | Notes |
|------|----------------|-------|
| `remediate_crypto_policy` | Appends `:PQ` subpolicy; restarts sshd only | RHEL 8/9/10; skips FIPS unless opt-in |
| `remediate_sshd` | Writes `10-pqc-kex.conf` drop-in with hybrid KEX | Only when `update-crypto-policies` absent |
| `remediate_nginx_tls` | Sets hybrid TLS curve list | Only when `update-crypto-policies` absent |
| `remediate_from_plan` | Applies automatable portion of a CBOM-driven plan | Manual items are reported, never executed |

All remediation roles support `pqc_safe_dry_run=true`. SSH and nginx changes are validated
(`sshd -t` / `nginx -t`) and rolled back on failure.

## GPS use cases (current collection capabilities)

1. **PQC Estate Inventory**: Run `discover_and_qualify.yml` across all AAP-managed RHEL nodes. Produces one CycloneDX CBOM per host plus an HTML/JSON fleet report.
2. **Framework Compliance Verdict**: Score each host against one or more of the 6 built-in profiles and get a dated `allow` / `deprecated` / `deny` verdict per host.
3. **Remediation Readiness Assessment**: Run `report_scanned_assets.yml` to get a per-host split of what can be automated now vs what stays manual.
4. **Safe PQC Remediation (RHEL OS layer)**: Apply hybrid cryptography additively via `:PQ` subpolicy, SSH KEX drop-in, and nginx TLS groups. Dry-run first; built-in rollback on validation failure.
5. **CBOM Ingestion from External Scanners**: Ingest CycloneDX CBOMs from third-party tools via `remediate_from_cbom.yml`, evaluate with OPA Rego, apply the automatable portion.
6. **Continuous Compliance and Drift Detection**: Schedule the discovery playbook on a recurring AAP schedule; use `compare_posture.yml` to detect and fail on posture drift between runs.
7. **Windows Crypto Posture Snapshot**: Read-only discovery of Schannel groups, OpenSSH for Windows, and LocalMachine certificate store (no Windows remediation role yet).

## Known gaps (relevant to this engagement)

| Missing capability | Impact |
|-------------------|--------|
| JBoss EAP crypto discovery | No role; full gap |
| JWS (JBoss Web Server) discovery | No role; full gap |
| JBCS Apache httpd crypto discovery | Partial; only `SSLProtocol` read, no JBCS-specific role |
| Apache httpd TLS remediation | No role; nginx only |
| JBoss EAP crypto remediation | No role; full gap |
| Database encryption metadata | Not covered |
| Network device crypto settings | Not covered |
| PQC certificate issuance | Vault is classical CA; PQC CA support pending upstream |
| Windows remediation | Read-only (`crypto_posture_snapshot_windows`); no remediation role |
| CNSA 2.0 / PCI DSS host changes | Report only; no automated change |

## Engagement delivery scopes

### Scope 1: PQC Discovery and Reporting (all AAP managed nodes)

**1.1 Discovery:**
- Fully automatable for RHEL SSH, TLS, OS crypto-policy using `discover_and_qualify.yml`
- JBoss EAP / JWS / JBCS: requires custom role development by GPS

**1.2 Export:**
- CycloneDX CBOM and CFF export: fully covered by collection

### Scope 2: PoC PQC Remediation (5 x RHEL managed nodes)

| Remediation target | Available | Notes |
|-------------------|-----------|-------|
| OS SSH hybrid KEX | Yes | `remediate_sshd` or `remediate_crypto_policy` with `:PQ` |
| Apache httpd TLS | No | `remediate_nginx_tls` exists for nginx; JBCS Apache requires custom work |
| JBoss EAP crypto | No | Custom role required |
| Rescan + verification | Yes | Re-run `discover_and_qualify.yml`; built-in `sshd -t` / `nginx -t` |

## Key playbooks

| Playbook | Purpose |
|----------|---------|
| `playbooks/discover_and_qualify.yml` | Read-only scan, CBOM per host, HTML/JSON fleet report |
| `playbooks/report_scanned_assets.yml` | Per-host JSON: roles to run vs assets that stay manual |
| `playbooks/remediate.yml` | Discovery, then crypto-policy + nginx + SSH remediation |
| `playbooks/remediate_framework.yml` | One safe framework role (profile-driven) |
| `playbooks/remediate_from_cbom.yml` | CBOM ingestion, automated plan, apply |
| `playbooks/compare_posture.yml` | Drift detection between two report directories |

## Custom modules

| Module | Purpose |
|--------|---------|
| `normalize_pqc` | Scan data to CFF v1.0.0 JSON |
| `generate_cbom` | Scan data to CycloneDX v1.6 CBOM |
| `ingest_cbom` | CycloneDX CBOM to OPA Rego evaluation to remediation plan |
| `qualify_profile` | CBOM x profile to `allow` / `deprecated` / `deny` / `not_applicable` |

## Reference slide deck

`decks/pqc-ansible-breakout.pptx` in `ansible-tmm/pqc.ansible` covers the full talk:
"The deadline, The inventory, The rulebooks, Why Ansible". Use this as the technical
background for customer presentations.

## GPS delivery considerations

- Collection must be installed from GitHub; not available on Automation Hub
- Build a custom execution environment (`ee/execution-environment.yml`) with the collection baked in
- **Report persistence differs by run mode:**
  - `ansible-navigator` (local): `ansible-navigator.yml` volume-mounts `/tmp/pqc-reports` into the EE,
    so reports survive on the control node after the run. No extra action needed.
  - **AAP / Controller: the EE container is ephemeral.** `/tmp/pqc-reports` is gone the moment the job
    exits. Always set `pqc_report_host` to a persistent inventory host so the `report_server` role
    copies CBOMs and the HTML fleet report there (nginx port 8080) during the play. Without this, all
    scan evidence is lost.
- For FIPS hosts, `remediate_crypto_allow_fips=true` must be explicitly set; this is not a FIPS 140 claim
- PQC certificate rotation is blocked upstream (Vault cannot issue PQC certs yet)
- JBoss EAP / JBCS scope requires custom GPS-developed roles; budget separately

## Related files in this directory

- `README.md`: full context and reference links
- `github-issue-rfe.md`: draft GitHub issue for missing capabilities (no customer info)
