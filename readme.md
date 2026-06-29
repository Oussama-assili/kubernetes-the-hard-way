# Kubernetes The Hard Way — on AWS EC2

> A from-scratch Kubernetes cluster built on raw EC2 instances — no EKS, no
> `kubeadm`, no bootstrapping shortcuts. Every component was wired by hand to
> understand what managed Kubernetes abstracts away.

This is my walkthrough and write-up of completing Kelsey Hightower's
[Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
on AWS. The goal wasn't to produce a production cluster — it was to deepen my
understanding of Kubernetes internals and AWS networking by building the whole
thing manually and debugging it when (repeatedly) it broke.

---

## What I built

A 4-machine Kubernetes cluster on Debian 12 EC2 instances:

| Machine   | Role                         | Components |
|-----------|------------------------------|------------|
| `jumpbox` | Admin / staging host         | `kubectl`, cert generation, binary distribution |
| `server`  | Control plane                | `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` |
| `node-0`  | Worker                       | `kubelet`, `kube-proxy`, `containerd`, `runc`, CNI |
| `node-1`  | Worker                       | `kubelet`, `kube-proxy`, `containerd`, `runc`, CNI |

Everything was provisioned on raw EC2 — the control plane and kubelets were
configured and started by hand, rather than delegated to EKS.

---

## Architecture

```
                        ┌─────────────┐
       you / kubectl ──▶│   jumpbox   │  admin host (cert gen, binaries, kubectl)
                        └──────┬──────┘
                               │ private network (single VPC / subnet / AZ)
              ┌────────────────┼────────────────┐
              ▼                ▼                 ▼
       ┌────────────┐   ┌────────────┐    ┌────────────┐
       │   server   │   │   node-0   │    │   node-1   │
       │ control    │   │ worker     │    │ worker     │
       │ plane      │   │ pods:      │    │ pods:      │
       │ etcd/api/  │   │ 10.200.0.0 │    │ 10.200.1.0 │
       │ ctrl/sched │   │   /24      │    │   /24      │
       └────────────┘   └────────────┘    └────────────┘

  Pod network: 10.200.0.0/16, carved into per-node /24s
  Cross-node pod traffic via manually-added routes (10.200.x.0/24 → node IP)
```

All four instances share one VPC, subnet, and AZ for a flat private network.
Security groups allow SSH from my IP only, plus a self-referencing rule for
intra-cluster traffic.

---

## What I set up

- **PKI from scratch** — a Certificate Authority plus per-component TLS certs
  (apiserver, kubelet, controller-manager, scheduler, kube-proxy, admin user),
  distributed with least-privilege so the CA private key only lives where the
  controller-manager needs it and never reaches worker nodes.
- **SSH bootstrap** — separate key pairs for external access (laptop → instances)
  and intra-cluster automation (jumpbox → nodes), with private keys never copied
  off their origin machine.
- **Control plane** — `etcd` as the backing store, `kube-apiserver` as the single
  entry point, `kube-controller-manager` and `kube-scheduler` running the
  reconciliation and placement loops.
- **Workers** — `kubelet`, `kube-proxy`, `containerd`, and `runc`, with `swap`
  disabled (so memory-limit breaches surface as clean OOMKills rather than silent
  disk-thrashing).
- **Pod networking** — CNI bridge plugin per node assigning pod IPs from each
  node's `/24`, plus cross-node routes so pods on different nodes can reach each
  other (with AWS source/destination check disabled on the workers).
- **Encryption at rest** — an `EncryptionConfiguration` so Secrets are encrypted
  in `etcd`, with the key file locked down and kept out of version control.
- **Hardened AWS security groups** — SSH restricted to my IP, intra-cluster
  traffic via a security-group self-reference rule.

---

## Outcome

The cluster came up fully working and passed the smoke tests:

- Both worker nodes `Ready`
- A test `nginx` deployment scheduled and `Running` with a pod IP from the node's CIDR
- Cross-node pod-to-pod networking, DNS, and `kubectl exec` / `logs` / `port-forward` all functional
- Encryption-at-rest verified for Secrets stored in `etcd`
- An application exposed via a `NodePort` Service returning HTTP 200

```
# kubectl get nodes
[VERIFY — paste your real, IP-redacted `kubectl get nodes -o wide` output here]

# kubectl get pods -o wide
[VERIFY — paste your real, IP-redacted `kubectl get pods -o wide` output here]
```

Kubernetes version: **v1.32.x** &nbsp;·&nbsp; Runtime: **containerd** &nbsp;·&nbsp; OS: **Debian 12 (bookworm)** &nbsp;·&nbsp; Cloud: **AWS EC2**

---

## Troubleshooting & lessons learned

The build was the easy part. The real learning came from debugging a cascade of
failures down to root cause — and almost all of it traced back to **one corrupted
source file**.

### A pod stuck in `Pending`, peeled layer by layer

A test deployment never produced a running pod. Tracing it down:

1. **Deployment existed, but no ReplicaSet / Pod** → the `kube-controller-manager`
   wasn't reconciling. It was running but failing leader election with
   `context deadline exceeded` — it couldn't reach the API server.
2. **Why couldn't it reach the API server?** The control-plane node couldn't
   resolve its own API endpoint — `server.kubernetes.local` pointed at a stale
   public IP in `/etc/hosts`, and the security group only allows the private path.
3. **Once that was fixed**, the pod scheduled to a node but stayed `Pending` with
   no IP → the node was `NotReady`.
4. **Why `NotReady`?** The kubelet couldn't patch its node status — `100% packet
   loss` to the API server.
5. **Why packet loss?** `ip route get` showed traffic to a same-subnet host being
   sent **via a gateway** instead of directly.
6. **Root cause:** a duplicate, rogue route (`172.31.0.0/20 via <gateway>`) was
   shadowing the kernel's correct on-link route — on **every** node — black-holing
   intra-subnet traffic.

### The common root cause

The rogue routes *and* a set of empty CNI bridge subnets (`"subnet": ""`) both came
from the **same corrupted `machines.txt`**: its pod-CIDR column had been lost during
earlier edits, so every config generated from it (`cut`/`sed` templating) inherited
empty or wrong values — which then fanned out into broken routes and broken CNI
configs across all three machines.

**The fix wasn't to patch each symptom.** It was to correct the single source of
truth, regenerate the derived configs, redistribute them, and verify on every node.

### What I took away

- **Single source of truth, done wrong, fails everywhere at once.** One bad column
  in `machines.txt` corrupted both the network routes and the CNI configs. The fix
  is always: correct the source → regenerate → redistribute → verify on every node
  — not patch symptoms machine by machine.
- **Read the error, don't guess.** `connection refused` (something's there, port
  closed) vs `i/o timeout` (packets dropped, wrong path/firewall) vs `No such file`
  point at completely different layers. Each one narrowed the search instantly.
- **`No resources found` can mean "working, but nothing here yet."** An empty
  `kubectl get nodes` early on meant the control plane was healthy and no kubelet
  had registered — not a failure.
- **EC2-specific gotchas** the generic tutorial doesn't cover: instances drop pod
  traffic unless source/destination check is disabled; private IPs persist across
  stop/start while public IPs don't (so they belong in certs and configs, not
  public IPs); security-group self-reference is what lets instances talk to each
  other.
- **Why Kubernetes disables swap:** its memory guarantees depend on RAM being a
  hard, accountable resource. Swap-off means a pod exceeding its limit gets cleanly
  OOMKilled instead of silently thrashing to disk — predictable failure over murky
  degradation.

---

## Notes

- This is a learning environment, not a production cluster. The manually-added pod
  routes are not persisted across reboots (they live in the running kernel only),
  and the static encryption key would be replaced by a KMS provider in a real setup.
- No secrets, private keys, kubeconfigs, or real IPs are included in this
  repository.

---

## References

- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) by Kelsey Hightower