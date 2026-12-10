# Security

Secure by design: everything starts closed and read-only, and each extra right is asked for, granted and logged.

## Rules

- **Deny by default.** Read-only first; each write ability is opted into separately. Infrastructure changes go through plan, approve and apply. Public production needs Mike's go-ahead.
- **RBAC.** A permission is `resource:action` (`host:edit`). A role is a set of permissions. Users get roles through groups, scoped to a site, club or tenant. Built-in roles: `viewer`, `operator`, `admin`, `owner`. The server checks every request; hiding a button is not a check.
- **Least access for machines.** Service accounts and API tokens are scoped, expiring, revocable and hashed at rest. Agents run as a limited user; root is a per-host opt-in on both ends.
- **Sign-in.** SSO across apps where possible, MFA required for admins, sessions that expire.
- **Secrets.** Environment variables or `*_FILE`, a vault, never in a repo, screenshot or log. Each secret has an owner and a rotation plan.
- **Web and data.** Validate all input (Pydantic, zod, or the schema library an existing app already uses, [0007](../decisions/0007-validation-library-per-app.md)), CSP, CSRF protection, rate limits, no secrets or personal data in logs.
- **Audit.** Every write is logged with who, what and when, and kept for a set period.
- **Cryptography.** NSA CNSA 2.0 ([0023](../decisions/0023-cnsa-2-0.md)): ML-KEM-1024, ML-DSA-87, LMS/XMSS for software signing, AES-256, SHA-384. Until a tool supports them: hybrid `SecP384r1MLKEM1024` first, P-384 or RSA 3072+ keys, never new Ed25519 or P-256 keys, nothing in plain text.
- **Supply chain.** Pinned actions, signed releases and plugins, images signed keyless with cosign ([0016](../decisions/0016-keyless-image-signing.md)), an SBOM per image, dependency review on every PR. `CODEOWNERS` routes keys, signing, sign-in and plugin sandboxes to a security review; PRs that touch them say so.
- **Threat model.** One page per app (`docs/threat-model.md`), updated when a new way in is added (API, agent, plugin, webhook).

## Checklist for a new feature

- [ ] Which permission does it need? Is it checked on the server?
- [ ] Does it write anything outside the app? Is that off by default?
- [ ] Is every write audited?
- [ ] Any new secret? Where does it live, who rotates it?
- [ ] Any new input? Validated and size-limited?
- [ ] Any new key, certificate or TLS setting? CNSA 2.0 or its listed interim ([0023](../decisions/0023-cnsa-2-0.md))?
