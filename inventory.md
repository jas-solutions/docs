# Inventory (`jas-solutions`)

This document tracks all active **hosts, virtual machines, repositories, services, and registries** managed under `jas-solutions`.

> **Important:** Keep this inventory up to date whenever you add, rename, or decommission infrastructure. Never store secrets, passwords, or private keys here—reference [Secrets & Access](linux/secrets.md) instead.

## 1. Local Hosts & Virtual Machines

| Host / VM | Role | OS / Platform | Access / Network | Status |
| :--- | :--- | :--- | :--- | :--- |
| Primary Workstation | Local admin, coding, homelab host | Fedora 45 (KDE Plasma) | Local / SSH client | Active |
| `k3s-server` | K3s Control Plane | Ubuntu 24.04 (`amd64`, KVM/libvirt) | SSH (`10.17.3.124`) | Provisioned |
| `k3s-agent-1` | K3s Worker Node | Ubuntu 24.04 (`amd64`, KVM/libvirt) | SSH (`10.17.3.201`) | Provisioned |
| `k3s-agent-2` | K3s Worker Node | Ubuntu 24.04 (`amd64`, KVM/libvirt) | SSH (`10.17.3.245`) | Provisioned |
| Surface Pro X | Portable SSH access | Windows / WSL | SSH via Tailscale | Active |

### Cluster Topology & Storage (`k3s-network` / `10.17.3.0/24`)
- **Control Plane (1):** `k3s-server` (`10.17.3.124`)
- **Worker Agents (2):** `k3s-agent-1` (`10.17.3.201`), `k3s-agent-2` (`10.17.3.245`)
- **Storage Pool (`default`):** `/var/lib/libvirt/images`
  - Base image: `ubuntu-24.04-base.qcow2`
  - Node disks: `k3s-server.qcow2`, `k3s-agent-1.qcow2`, `k3s-agent-2.qcow2`
  - Cloud-init ISOs: `k3s-server-cloudinit.iso`, `k3s-agent-cloudinit-1.iso`, `k3s-agent-cloudinit-2.iso`

## 2. GitHub Organization & Repositories

- **Organization:** `jas-solutions`
- **Project Board / Roadmap:** `jas-solutions Roadmap` (GitHub Projects v2)

| Repository | Visibility | Purpose |
| :--- | :--- | :--- |
| `jas-solutions/docs` | Private | Central Docs-as-Code repository (architecture, ADRs, runbooks, postmortems) |
| `jas-solutions/workflows` | Private | Reusable GitHub Actions workflows (CI, security scans, project rollover) |
| `jas-solutions/k3s-nserver-config` | *(verify)* | Kubernetes / GitOps manifests *(optional / legacy reference)* |

## 3. Container Registry & CI/CD

| Component | Service | Scope / Endpoint | Notes |
| :--- | :--- | :--- | :--- |
| Container Registry | GitHub Container Registry (GHCR) | `ghcr.io/jas-solutions/<image>` | Public images free; private images within GitHub Free tier |
| CI/CD | GitHub Actions | Org-level / `workflows` | 2,000 free minutes/month for private repos |
| Automation | `jas-project-rollover` | GitHub Projects v2 GraphQL API | Uses org secret `PROJECT_TOKEN` (see [Secrets & Access](linux/secrets.md)) |

## 4. Cluster Components (K3s)

| Component | Purpose | Status |
| :--- | :--- | :--- |
| K3s | Lightweight Kubernetes distribution | Provisioned (verification pending) |
| ArgoCD | GitOps continuous delivery | Planned |
| `imagePullSecrets` | Authenticated pulls from private GHCR packages | Planned |
| SOPS / Sealed Secrets | Encrypted secrets in Git | Future |