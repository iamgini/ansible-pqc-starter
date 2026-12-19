# GitHub Issue: RFE: Extended discovery and remediation for JBoss EAP, JWS, Apache httpd, databases, and network devices

> **Copy this text into a new issue at https://github.com/ansible-tmm/pqc.ansible/issues/new**
> Label suggestions: `enhancement`, `help wanted`

---

## Title

RFE: Extend discovery and remediation to cover JBoss EAP, JWS, Apache httpd (JBCS), database encryption, and network devices

---

## Body

### Summary

We have requirements similar to what `pqc.ansible` already delivers for RHEL OS-layer
cryptography, but covering a broader set of Red Hat and mixed-vendor components that are
common in enterprise estates. This issue tracks those gaps as a request for future
contribution. We plan to contribute when capacity allows, and wanted to record the
requirements here for community visibility and coordination.

---

### Context

We are using `pqc.ansible` to run PQC readiness assessments across AAP-managed
infrastructure. The collection handles RHEL SSH, TLS, crypto-policy, NSS, and Java trust
stores very well. The gaps below appear regularly in enterprise environments running the
broader Red Hat middleware and infrastructure stack.

---

### Requested capabilities

#### 1. JBoss EAP crypto discovery and remediation

**Discovery:**
- Read the active SSL/TLS configuration from a running JBoss EAP instance
  (e.g. via the management API or by parsing `standalone.xml` / `domain.xml`)
- Collect: enabled TLS protocol versions, cipher suite list, key store algorithm and key size,
  trust store entries
- Label each algorithm as `hybrid`, `pqc_only`, or `classical` using the same taxonomy
  as `crypto_posture_snapshot`
- Emit findings into the same `pqc_crypto_report` fact structure so `normalize_pqc` and
  `generate_cbom` can consume them without changes

**Remediation:**
- Apply hybrid key exchange or cipher configuration to JBoss EAP via the management API
  or configuration file
- Validate the change with a health check before committing
- Support dry-run mode consistent with existing roles

**Suggested role names:**
- `crypto_posture_snapshot_jboss_eap`
- `remediate_jboss_eap_tls`

---

#### 2. JWS (JBoss Web Server / Tomcat) crypto discovery and remediation

**Discovery:**
- Parse `server.xml` (or query JMX/management endpoint) for active `SSLHostConfig`
  entries: protocol, cipher suite, certificate algorithm and key size
- Collect connector-level TLS configuration per virtual host

**Remediation:**
- Write or patch `SSLHostConfig` to enable hybrid TLS cipher suites
- Validate with a Tomcat config test before restart

**Suggested role names:**
- `crypto_posture_snapshot_jws`
- `remediate_jws_tls`

---

#### 3. JBCS Apache httpd crypto discovery and remediation

The current `crypto_posture_snapshot` reads `SSLProtocol` from nginx and Apache configs
via regex, but does not cover JBCS-packaged Apache httpd specifically. A dedicated role
would improve coverage.

**Discovery:**
- Parse JBCS Apache httpd `ssl.conf` (default paths under `/opt/rh/jbcs-httpd24/root/`
  or as configured) for `SSLProtocol`, `SSLCipherSuite`, `SSLOpenSSLConfCmd`, and
  certificate file paths
- Read certificate metadata from those paths

**Remediation:**
- Write a `SSLOpenSSLConfCmd Groups` directive to enable hybrid ECDHE/ML-KEM groups
- Set `SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1 -TLSv1.2` for TLS 1.3 enforcement
- Validate with `httpd -t` before reload

**Suggested role names:**
- `crypto_posture_snapshot_jbcs`
- `remediate_jbcs_tls`

---

#### 4. Database encryption metadata discovery

Enterprise estates commonly run PostgreSQL, MySQL/MariaDB, and Oracle with TLS-protected
client connections. These are not visible from the OS-layer snapshot.

**Discovery:**
- PostgreSQL: read `pg_hba.conf` and `postgresql.conf` for `ssl`, `ssl_cert_file`,
  `ssl_key_file`, `ssl_ciphers`, `ssl_min_protocol_version`; query `pg_stat_ssl` if
  accessible
- MySQL / MariaDB: read `my.cnf` for `[mysqld] ssl_*` directives; query
  `SHOW VARIABLES LIKE 'ssl%'` if credentials are available
- Emit findings that surface the cipher and protocol as `hybrid`, `pqc_only`, or `classical`

**Suggested role name:**
- `crypto_posture_snapshot_db`

Remediation for database TLS is deferred because it typically requires CA reissuance, so
discovery-only is the useful first step.

---

#### 5. Network device crypto settings discovery

Where AAP manages network devices (Cisco IOS/IOS-XR, Arista EOS, Juniper Junos), the same
`hybrid` / `pqc_only` / `classical` taxonomy could be applied to SSH KEX and TLS settings
collected from device configurations.

**Discovery:**
- For SSH: collect `show ip ssh` / equivalent to record KEX algorithms in use
- For TLS (management plane): record cipher suite and protocol version
- Emit into the CBOM as `crypto-protocol` components with appropriate algorithm labels

**Suggested role name:**
- `crypto_posture_snapshot_network`

---

### Design notes / constraints

- All discovery roles should follow the existing pattern: read-only, no agent, using
  native tools or management APIs; output into `pqc_crypto_report` so the existing
  `normalize_pqc` → `generate_cbom` → `qualify_profile` pipeline works unchanged
- Remediation roles should support `dry_run` mode and validate changes before commit
- Where a component does not support PQC algorithms yet (e.g. because the upstream
  product has not shipped PQC support), the finding should be surfaced as `manual` in
  the CBOM plan rather than automated

---

### Tracking note

We are logging this here for community tracking and intend to contribute when capacity
allows. If others have overlapping requirements or are already working on any of these
areas, we would welcome coordination.

---

**Labels:** `enhancement`, `help wanted`
