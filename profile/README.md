<p align="center">
  <img src="assets/katakate-cover.png" alt="Katakate: self-hosted sandboxes for Kubernetes. Snapshot, pause, fork, fast-forward." width="100%">
</p>

**Open source tools to run, fork and search over running computer systems.**

Copy a system while it runs, try something different in each copy, and go
back to any copy you kept.

Self-hosted microVM sandboxes on Kubernetes: snapshot, pause, resume and
fork running sandboxes, run Docker safely inside them, and speed up their
clock.

- **[k7d](https://github.com/Katakate/k7d)** forks running computer systems.
  It runs microVMs on a Linux host with KVM and copies them while they run,
  one VM or a whole cluster at one instant. It keeps the forks as a tree
  inside a memory and disk budget, and can speed up the guest clock. It works
  on its own or as a Kubernetes RuntimeClass.
- **[k7](https://github.com/Katakate/k7)** runs AI agent sandboxes on
  Kubernetes, built on agent-sandbox. It adds pause, snapshots, suspend,
  forks, sandbox groups and egress policy as Kubernetes resources, on k7d.

## Install

**k7**, on a Kubernetes cluster whose nodes have KVM (alpha):

```sh
helm install k7 oci://ghcr.io/katakate/charts/k7 --namespace k7-system --create-namespace
```

This also installs k7d and agent-sandbox. It restarts the container runtime
once on each node it uses, so read the
[installation guide](https://github.com/Katakate/k7/blob/main/docs/install.md)
first.

**k7d** alone, on a Linux host with KVM: see the
[k7d README](https://github.com/Katakate/k7d#readme).

Both are open source under the Apache License 2.0.

Documentation: [k7d.org](https://k7d.org). Report security issues as
described in each repository's SECURITY.md.
