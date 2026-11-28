# 0020 Local accounts for single-household apps

**Context:** [security](../core/security.md) asks for SSO across apps and MFA for admins. A
household app has two or three users on one self-hosted instance; running Hubra's SSO for it
adds a dependency nobody needs.

**Decision:** an app with one household (one tenant, no sign-up) may use local accounts with
passkeys or a password, sessions that expire, and invites by link. SSO stays optional. Admin MFA
still applies when the app is reachable from the internet.

**Consequences:** [security](../core/security.md) names the exception. No existing repo changes.
