# 0022 Namespace name prefixes

**Context:** layer namespaces are the bare layer name (`storage`, `platform`) and app namespaces the
bare app name (`seatbit`, `hubra`). In `kubectl get ns` the two mix, and an app can take a name that
reads like a layer. The `cluster.local/layer` label already classifies every namespace. Kubernetes
can't rename a namespace: a rename recreates every object and PVC in it and breaks every
`<svc>.<ns>.svc` host, NetworkPolicy, RBAC subject and SOPS file that names it. Piloted on the Oak
cluster repo (GitLab `reykime-infrastructure/bitsandbricks` MR !115, merged 2026-12-08).

**Decision:** new app namespaces are `app-<app>` or `app-<app>-<env>`; a namespace for a new layer is
`infra-<layer>` (adding a layer still needs its own decision); GitOps agents keep their vendor's
names. Existing namespaces keep their names, and a cluster switches to the prefixes only when it is
rebuilt. `cluster.local/layer` stays the classifier: policies and queries select on the label, never
on a prefix. A Kyverno `namespace-name-prefix` policy checks CREATE only, in Audit mode first, with
the existing names in its exclude lists.

**Consequences:** running clusters show mixed names (old bare, new prefixed) until they are rebuilt;
the namespace index in each cluster's `CONVENTIONS.md` marks old names as kept. A new cluster uses
the prefixes everywhere, `infra-<layer>` for the layer namespaces included. The app template now
uses `app-<app>`. Cluster repos follow with one MR each (the policy plus their index); app repos are
unaffected.
