# Additional Case Studies: Proxmox TLS, API Permissions and Host Resolution

Three more real errors from the same homelab, written up the same way: symptom, what it meant, how it was diagnosed, and what it taught me. Hostnames, IPs and token names are replaced with placeholders.

| # | Date | Error | Layer | Status |
|---|------|-------|-------|--------|
| 1 | 5 Sep | `pve-cluster` failing, HTTPS on port 8006 timing out | Host configuration | Diagnosed |
| 2 | 8 Sep | `unable to verify the first certificate` (n8n to Proxmox) | TLS | Diagnosed |
| 3 | 8 Sep | `Permission check failed (/nodes/<node>, Sys.Audit)` | API authorisation | Diagnosed |

---

## 1. Proxmox host failure: node name would not resolve

**Symptom:** the web interface on port 8006 timed out.

**Logs:**

```
pve-cluster.service: Active: failed (Result: exit-code) status=255
Unable to resolve node name '<node>' to a non-loopback IP address
missing entry in '/etc/hosts' or DNS?
/etc/pve/local/pve-ssl.key: failed to load local private key
```

**What was happening:** a chain of failures, each caused by the one before.

1. The host could not resolve its own hostname to a non-loopback IP address.
2. `pve-cluster` (pmxcfs) refused to start.
3. `/etc/pve` was not mounted properly.
4. `pveproxy` could not load its SSL private key from `/etc/pve`.
5. Port 8006 timed out.

This was a host configuration problem, not a browser or network problem.

**Typical fix:** make sure `/etc/hosts` has a line mapping the host's LAN IP to its hostname, then restart the services.

> TODO: confirm which fix was actually applied.

**Lesson:** a TLS or timeout error on the web interface can be a symptom far below the web layer. Read `journalctl` for `pve-cluster` before touching certificates.

---

## 2. n8n to Proxmox: certificate verification failure

**Symptom:** n8n's request to the Proxmox API was rejected:

```
unable to verify the first certificate;
if the root CA is installed locally, try running Node.js with --use-system-ca
```

**What it meant:**

- Proxmox was presenting a locally signed certificate.
- Node.js (which n8n runs on) could not build a trust chain to it.
- The HTTPS connection was rejected during verification.

The login and token were not the problem. This was a certificate trust problem.

**Options:**

| Option | Trade-off |
|---|---|
| Enable n8n's "Ignore SSL Issues" | Quick, but turns off verification for that connection |
| Trust the local CA on the n8n host | Proper, but more setup |
| Serve Proxmox with a certificate from a trusted CA on my own domain | Cleanest: no warnings and verification stays on |

> TODO: note which option was used and how the certificate is issued and renewed.

**Lesson:** "Ignore SSL" fixes the symptom, not the cause. Prefer a certificate that clients can verify.

---

## 3. API permissions: authentication worked, authorisation did not

**Symptom:**

```
Forbidden - perhaps check your credentials?
Permission check failed (/nodes/<node>, Sys.Audit)
```

**What it meant:** the API token authenticated successfully, but it was not allowed to audit the node. This is authorisation, not authentication.

**Cause:** the token had privilege separation enabled (`privsep=1`). A token with privilege separation does not inherit its user's permissions, so it needs its own ACL entry.

**Fix:** give the token a read-only role, for example `PVEAuditor`:

```bash
pveum acl modify / --roles PVEAuditor --tokens '<user>@<realm>!<tokenid>'
```

Check the exact options with `pveum help acl modify`.

Note the single quotes around the token. In Bash, an unquoted `!` triggers history expansion and corrupts the value. The same trap caused a false "invalid token" error in the first case study.

**Lesson:** authentication answers "who are you?" and authorisation answers "what may you do?". Give automation tokens the least privilege they need, and start read-only.

---

## Takeaways

- Work from the bottom up: host, then TLS, then API, then application.
- Log messages name the layer. Read them before changing settings.
- Quote `!` in Bash.
- Prefer fixes that keep security on (verified TLS, least-privilege tokens) over fixes that switch checks off.
