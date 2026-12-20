# Inventory (`jas-solutions`)

This document tracks all active **hosts, virtual machines, repositories, services, and registries** managed under `jas-solutions`.

> **Important:** Keep this inventory up to date whenever you add, rename, or decommission infrastructure. Never store secrets, passwords, or private keys here—reference [Secrets & Access](linux/secrets.md) instead.

## 1. Local Hosts & Virtual Machines

| Host / VM | Role | OS / Platform | Access / Network | Status |
| :--- | :--- | :--- | :--- | :--- |
| Primary Workstation | Local admin, coding, homelab host | Fedora 45 (KDE Plasma) | Local / SSH client | Active |
| `k3s-vm` | Local Kubernetes cluster (K3s) | Ubuntu Server ARM64 (KVM/libvirt) | SSH / Tailscale | Planned / Setup |
| Surface Pro X | Portable SSH access | Windows / WSL | SSH via Tailscale | Active |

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

## 4. Planned Cluster Components (K3s)

| Component | Purpose | Status |
| :--- | :--- | :--- |
| K3s | Lightweight Kubernetes distribution | Planned |
| ArgoCD | GitOps continuous delivery | Planned |
| `imagePullSecrets` | Authenticated pulls from private GHCR packages | Planned |
| SOPS / Sealed Secrets | Encrypted secrets in Git | Future |