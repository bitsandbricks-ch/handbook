# Decision records

One short file per decision: `NNNN-title.md` with Context, Decision, Consequences.
Agents read these before proposing a change to a settled question.

| # | Decision | Date |
| --- | --- | --- |
| [0001](0001-stack-standard.md) | React + Mantine frontends, Flask + SQLAlchemy backends for new apps | 2026-11-24 |
| [0002](0002-handbook-and-mason.md) | The handbook holds the rules, `.mason` enforces them | 2026-11-24 |
| [0003](0003-licence-per-app.md) | Licence chosen per app | 2026-11-24 |
| [0004](0004-labdex-agent-in-go.md) | The Labdex host agent moves to Go | 2026-11-24 |
| [0005](0005-renovate.md) | Renovate for dependency updates in every repo | 2026-11-24 |
| [0006](0006-several-migration-heads.md) | Several migration heads are allowed when a test checks them | 2026-11-24 |
| [0007](0007-validation-library-per-app.md) | Existing apps keep their validation library | 2026-11-24 |
| [0008](0008-runtime-settings-in-the-app.md) | Settings admins change live in the app, env gives the default | 2026-11-24 |
| [0011](0011-several-profiles-per-repo.md) | A repo may name several profiles | 2026-11-24 |
| [0012](0012-no-changelog-without-releases.md) | No changelog for repos that are never released | 2026-11-24 |
| [0013](0013-mortar-ch-org.md) | The mortar-ch org for the mortar.ch tools | 2026-11-24 |
| [0014](0014-one-release-flow.md) | One release flow: Mason tags, the workflow publishes and creates the release | 2026-11-24 |
| [0015](0015-image-tags.md) | Image tags: `dev` and `sha-*` from `main`, versions promoted on release | 2026-11-24 |
| [0016](0016-keyless-image-signing.md) | Images are signed keyless with cosign | 2026-11-24 |
| [0017](0017-auto-merge-by-default.md) | Pull requests merge themselves once green (auto-merge) | 2026-11-25 |
| [0022](0022-namespace-name-prefixes.md) | New namespaces are `app-<app>` or `infra-<layer>`; existing ones keep their names | 2026-12-09 |
| [0023](0023-cnsa-2-0.md) | Cryptography follows NSA CNSA 2.0, with P-384 and hybrid ML-KEM as the interim | 2026-12-09 |
