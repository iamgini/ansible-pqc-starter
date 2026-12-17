# CLAUDE.md: ansible-pqc-starter

## What this repo is

A thin AAP project wrapper around the `pqc.ansible` community collection.
All discovery and remediation logic is upstream. This repo provides:
- Playbooks that import upstream collection playbooks via FQCN
- Inventory templates with the group conventions the profiles expect
- Safe defaults in `group_vars/all.yml`
- An EE spec for AAP Controller

## What this repo is NOT

- A fork of `pqc.ansible`
- An Ansible collection (no `galaxy.yml`, no namespace)

## Upstream collection

https://github.com/ansible-tmm/pqc.ansible

Read the upstream README before making any changes here.
The upstream README is the authoritative reference for all variables, roles, and playbooks.

## Repo conventions

- Playbooks are thin single-line `import_playbook` wrappers. Keep them that way.
- All `pqc_*` defaults live in `inventory/group_vars/all.yml`. Do not scatter defaults into playbooks.
- `roles/` is for future custom roles (JBoss EAP, JBCS, database, network). Nothing goes there yet.
- Keep content generic and community-friendly.
- No em-dashes in any file. Use commas, colons, or semicolons instead.

## Key upstream playbooks (imported by this repo)

| Upstream FQCN | Wrapped by |
|---------------|-----------|
| `pqc.ansible.discover_and_qualify` | `playbooks/01-discover.yml` |
| `pqc.ansible.report_scanned_assets` | `playbooks/02-assess.yml` |
| `pqc.ansible.remediate_framework` | `playbooks/03-remediate.yml` |
| `pqc.ansible.compare_posture` | `playbooks/04-drift.yml` |

## Key upstream roles

| Role | Purpose |
|------|---------|
| `pqc.ansible.crypto_posture_snapshot` | Read-only discovery (RHEL 8/9/10) |
| `pqc.ansible.remediate_crypto_policy` | Appends `:PQ` subpolicy |
| `pqc.ansible.remediate_sshd` | Hybrid SSH KEX drop-in |
| `pqc.ansible.remediate_nginx_tls` | Hybrid TLS curve list |
| `pqc.ansible.remediate_from_plan` | CBOM-driven plan execution |

## Gaps not yet in upstream or this repo

- JBoss EAP crypto discovery and remediation
- JWS (JBoss Web Server) discovery and remediation
- JBCS Apache httpd (beyond SSLProtocol read)
- Database encryption metadata
- Network device crypto settings
- PQC certificate issuance (Vault is a classical CA; pending upstream)
- Windows remediation (read-only snapshot only)

Future custom roles for the above go in `roles/`.

## EE-based execution (preferred)

Build once:
```bash
ansible-builder build -f ee/execution-environment.yml -t pqc-ee:latest -v3
```

Run with ansible-navigator (picks up `ansible-navigator.yml` automatically):
```bash
ansible-navigator run playbooks/01-discover.yml -i inventory/hosts.yml
```

The EE installs `pqc.ansible` from GitHub main at build time.
`ansible-navigator.yml` mounts `/tmp/pqc-reports` from the host into the container so
report files survive after the run.

Optional collections (`community.hashi_vault`, `community.crypto`, `community.general`) are
commented out in `ee/requirements.yml`. Uncomment the rows you need and rebuild the EE.

## Collection install (local fallback, no EE)

Only needed when running with `ansible-playbook` directly instead of `ansible-navigator`:

```bash
ansible-galaxy collection install -r collections/requirements.yml -p ./collections
ansible-playbook playbooks/01-discover.yml -i inventory/hosts.yml
```

`ansible.cfg` sets `collections_path = ./collections:~/.ansible/collections` so Ansible
finds the locally installed copy first.
