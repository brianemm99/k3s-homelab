# Kubernetes Homelab

A self-hosted Kubernetes cluster managed entirely through GitOps. Every app, controller, and secret in the cluster is declared in this repo and reconciled by FluxCD. Nothing is applied by hand after a bootstrap.

The cluster runs on two nodes: mini NAS for the control plane and general workloads, and a desktop tower PC, which is used as a GPU compute node for workloads that are specifically scheduled there. The plan is to expand this to a 3 node cluster once my other hardware becomes available. The additional nodes are currently being used for kubeadm cluster studying for CKA with VMs.

## Highlights

- GitOps end-to-end. Flux watches `main` and reconciles infrastructure, monitoring, and apps in dependency order.
- Encrypted secrets in Git. Every credential is encrypted with SOPS + age and decrypted in cluster by Flux
- Private by default. Apps are reachable through the Tailscale Kubernetes Operator over my tailnet, with automatic TLS. Only apps that need to be public go out through Cloudflare tunnels. No ports are opened on the router.
- Automated dependency updates. Self-hosted Renovate CronJob scans images, Helm charts, and admin toolchain every four hours and opens PRs.
- Hardened workloads. Pod Security is enforced per namespace, `restricted` wherever possible. A few namespaces are set to `privileged` where needed, which are labeled and documented. Internet facing pods have NetworkPolicies on both Ingress and Egress.
- Reproducible tooling. A devcontainer plus `mise` version-pinned admin toolchain.
  - kubectl, helm, k9s, flux, Cilium, hubble, SOPS + age, cloudflared.
- Local LLM on the GPU node. llama-cpp serves a pinned, checksum verified model on an AMD RX 9070XT, with Open WebUI as the chat frontend.

## Architecture

![Cluster Architecture](docs/images/homelab-architecture-v2.png)

**Reconciliation order**
Flux applies repo as three kustomizations:

- infra-controllers
- monitoring-controllers
- apps (dependsOn infra-controllers)

## Hardware

- Beelink ME mini 6-Slot Home Storage NAS PC Intel® N150

| Node | Role | OS | CPU Cores/Threads | RAM | GPU | Storage |
| ----- | -------- | -------------- | ----------------- | ---- | ------------ | ------- |
| NAS | Control plane + general workloads | Ubuntu Server | 4/4 | 12GB LPDDR5 | - | 4TB |
| Tower | GPU compute (tainted) | Ubuntu Server | 12/24 | 32GB | AMD RX 9070 XT 16GB | 512 GB |

## Stack

| Layer | Tool | Notes |
| ---- | ---- | ---- |
| Distribution | k3s | Lightweight Kubernetes |
| GitOps | FluxCD | Reconciles main every 10 minutes |
| CNI | Cilium + Hubble | eBPF networking and flow monitoring |
| GPU | AMD GPU device plugin | Exposes RX 9070 XT to Pods as `amd.com/gpu` |
| Monitoring | kube-prometheus-stack | Prometheus, Alertmanager, Grafana |
| Ingress (Private) | Tailscale Operator | MagicDNS hostnames, automatic TLS certs |
| Ingress (Public) | Cloudflare Tunnels | Outbound only, no open ports |
| Secrets | SOPS + age | Decrypted by Flux at deploy time |
| Updates | Renovate Bot | CronJob every 4 hours, PRs to GitHub |

## Applications

| Applications | Description | Access | Node | Deployment | Status |
| ------- | --------- | ------ | ------ | ---- | ----- |
| Homepage | browser dashboard | Tailscale | NAS | Manifests | Active |
| Grafana | monitoring dashboard | Tailscale | NAS | Helm (kube-prometheus-stack) | Active |
| linkding | bookmark manager | Tailscale | NAS | Manifests | Active |
| [Forgejo](https://git.brianemm99.net/brianemm99) | self-hosted Git | Cloudflare tunnel (read-only) + Tailscale (sign-in) | NAS | Helm | Active |
| Forgejo Runner | CI Forgejo Actions (Docker-in-Docker) | In cluster only | Tower | Manifests | Active |
| ntfy | notification center | Cloudflare tunnel | NAS | Manifests | Active |
| llama.cpp | Local LLM server | Tailscale (tagged) | Tower | Manifests | Active |
| Open WebUI | Chat UI for LLM | Tailscale (tagged) | Tower | Manifests | Active |
| n8n | workflow automation | Cloudflare tunnel | NAS | Manifests | Paused |
| Mealie | recipe manager | Tailscale | NAS | Manifests | Paused |
| Audiobookshelf | audiobook library | Tailscale | NAS | Manifests | Paused |

## Security

**Exposure:** Only two hostnames are public, both outbound only Cloudflare tunnels.

- git: Forgejo read only. The tunnel rejects sign-in, registration, admin, the API docs, and `git push` before requests reach Forgejo. Forgejo itself has registration and password based API access disabled. Sign-in and SSH are only reachable through tailnet.
- ntfy: ntfy has `deny-all` default access, so every topic needs a login.

Everything else is reachable only from my tailnet.

**NetworkPolicies**: Enforced by Cilium.

| Namespace | Policy |
| ----- | ---- |
| forgejo | Forgejo accepts web traffic only from cloudflared and tailscale proxies. The CI runner and SSH only from the tailscale proxy. cloudflared accepts nothing and can only reach DNS, Forgejo, and Cloudflare edge. |
| ntfy | ntfy accepts traffic only from cloudflared, Alertmanager, and pods labeled `homelab/ntfy-publisher: "true"`. Can only reach DNS and HTTPS on the internet. cloudflared accepts nothing and can only reach DNS, ntfy, and the Cloudflare edge. |
| llm | llama-server accepts traffic only from Open WebUI and the Tailscale proxies, and has no egress. A separate, temporary policy allows HTTPS out for the initial model download only. |
| open-webui | Open WebUI accepts traffic only from the tailscale proxy. Can only reach DNS and llama-server. |
| forgejo-runner | No Ingress. Egress to DNS, Forgejo, and HTTPS on the internet. Private ranges (LAN, cluster, tailnet) are blocked. |

**Pod Security**. Enforced per namespace.

| Level | Namespaces |
| ---- | ----- |
| `restricted` | forgejo, homepage, linkding, llm, ntfy, open-webui, renovate |
| `privileged` | monitoring (node-exporter needs host access), tailscale (proxy init container enables IP forwarding), forgejo-runner (Docker-in-Docker) |

**Secrets**: Encrypted with SOPS + age and decrypted only inside the cluster by Flux. Age private key is backed up offline, outside the repo and admin workstation.

**Supply Chain**:

- Images and charts are pinned to versions where Renovate can maintain them. Nothing running on `latest`.
- The LLM model is pinned to a Hugging Face revision and verified by SHA-256 before being used
- Renovate authenticates using a fine-grained token limited to only this repo.
- A branch ruleset on `main` blocks force pushes and deletion. History Flux has applied can not be rewritten.

## Screenshots

Homepage:
![Homepage](docs/images/homepage20261101.png)

## Bootstrap and Manual steps

These steps live outside of git and need to rebuild them by hand:

1) Install k3s with Flannel(default CNI controller) disabled, then install Cilium with `cilium install --values`
2) Label and taint GPU node: `homelab/role=compute`, `homelab/gpu=amd` (for amd GPU), and the taint `homelab/compute:NoSchedule`.
3) Create the `sops-age` Secret in `flux-system` from the age private key.
4) Run `flux bootstrap github` against the repo.
5) External Accounts: a Tailscale OAuth client for the operator plus ACL's for defined tags. Cloudflare tunnels for Forgejo and ntfy. A fine-grained token in GitHub for Renovate.
6) In-App setup: ntfy users and tokens (Alertmanager publishing token), and register the Forgejo runner.

## Design Decisions

- Tailscale for private access: Want to keep any applications that only need to be reached by me. Tailscale traffic is encrypted end-to-end with WireGuard, with TLS on top.
- Cloudflare for public access: Anything that needs to be reachable from the internet goes through Cloudflare tunnels. The tunnels are outbound only, so no open ports on my home network.
  - Forgejo for public readability: tunnel blocks sign-in, admin, and git push. sign-in is tailscale only.
  - ntfy for push notifications to my phone even when tailscale is disabled.
  - n8n(paused) for webhooks
- Contained public pods. Any Internet facing Pods get Egress as well as Ingress policies. If any Pod were to be compromised, nothing else in the cluster can be reached.
- Specified scheduled GPU node. A taint keeps everything off this node by default. A single Kustomize component lets only specified apps on the node, so placement must be explicit and is visible in the apps own `kustomization.yaml`.
- Plain manifests over Helm charts: For single container applications, explicit manifests keep the security context, resources, and probes easier to review and maintain than large values files.
- Update policy for kube-prometheus-stack: Minor and patch updates happen automatically. Major versions done by hand, so any breaking changes can be reviewed before they are applied.
- Self-hosted Renovate: Using a CronJob in the cluster keeps the updating in the same GitOps loop that it manages.

## CI

- `ci.yaml`
  - yaml linting
  - renovate config validation
  - encrypted secrets verification
  - kustomize build verification
  - shellcheck runs for scripts

- `pr-title.yaml`
  - PRs following conventional commit verification

## Backup

restic runs once daily on the NAS and backs up `/var/lib/rancher/k3s/storage` (excluding prometheus) to the NAS backup drive. If no backup happens for 26 hours, an alert is sent to ntfy.

## Admin Environment

Designed to run inside a devcontainer. Mise installs the toolchain, and defines env variable for `~/.kube`
devcontainer mounts `~/.kube`
