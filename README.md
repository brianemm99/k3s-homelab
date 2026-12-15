# Kubernetes Homelab

A self-hosted Kubernetes cluster managed entirely through GitOps. Every app, controller, and secret in the cluster is declared in this repo and reconciled by FluxCD. Nothing is applied by hand after a bootstrap.

The cluster runs on two nodes: mini NAS for the control plane and general workloads, and a desktop tower PC, which is used as a GPU compute node for workloads that are specifically scheduled there. The plan is to expand this to a 3 node cluster once my other hardware becomes available. The additional nodes are currently being used for kubeadm cluster studying for CKA with VMs.

## Highlights

- GitOps end-to-end. Flux watches `main` and reconciles infrastructure, monitoring, and apps in dependency order.
- Encrypted secrets in Git. Every credential is encrypted with SOPS + age and decrypted in cluster by Flux
- Private by default. Apps are reachable through the Tailscale Kubernetes Operator over my tailnet, with automatic TLS. Only apps that need to be public go out through Cloudflare tunnels. No ports are opened on the router.
- Automated dependency updates. Self-hosted Renovate CronJob scans images, Helm charts, and admin toolchain every four hours and opens PRs.
- Hardened workloads. Pod Security is enforced per namespace, `restricted` whereever possible. A few namespaces are set to `privileged` where needed, which are labeled and documented. Internet facing pods have NetworkPolicies on both Ingress and Egress.
- Reproducible tooling. A devcontainer plus `mise` version-pinned admin toolchain.
  - kubectl, helm, k9s, flux, Cilium, hubble, SOPS + age, cloudflared.
- Local LLM on the GPU node. llama-cpp servers a pinned, checksum verified model on an AMD RX 9070XT, with Open WebUI as the chat frontend.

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
| Disribution | k3s | Lightweight Kubernetes |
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

## Screenshots

Homepage:
![Homepage](docs/images/homepage20261101.png)

## Design Decisions

- Tailscale for private access: Want to keep any applications that only need to be reached by me. Tailscale traffic is encrypted end-to-end with WireGuard, with TLS on top.
- Cloudflare for public access: Anything that needs to be reachable from the internet goes through Cloudflare tunnels. The tunnels are outbound only, so no open ports on my home network.
  - Forgejo for public readability: tunnel blocks sign-in, admin, and git push. sign-in is tailscale only.
  - n8n for webhooks
  - ntfy for push notifications to my phone even when tailscale is disabled.
- Plain manifests over Helm charts: For single container applications, explicit manifests keep the security context, resources, and probes easier to review and maintain than large values files.
- Update policy for kube-prometheus-stack: Minor and patch updates happen automatically. Major versions done by hand, so any breaking changes can be reviewed before they are applied.
- Self-hosted Renovate: Using a CronJob in the cluster keeps the updating in the same GitOps loop that it manages.

## Admin Environment

Designed to run inside a devcontainer. Mise installs the toolchain, and defines env variable for `~/.kube`
devcontainer mounts `~/.kube`
