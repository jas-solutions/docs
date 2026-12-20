# Architecture (`jas-solutions`)

This document describes the high-level architecture, trust boundaries, and data flows for `jas-solutions`. It is designed as a **100% free, career-relevant, and security-conscious** homelab and platform engineering setup.

> **Scope:** For active hosts, VMs, and repositories, see [Inventory](inventory.md). For secret locations and rotation procedures, see [Secrets & Access](linux/secrets.md). For historical trade-offs, see [ADRs](adrs/ADRS.md).

## 1. System Overview

```text
+-------------------------------------------------------------------+
|                        GitHub Organization                        |
|                         (jas-solutions)                           |
|                                                                   |
|  +------------------+  +-------------------+  +---------------+   |
|  |       docs       |  |     workflows     |  |  Project v2   |   |
|  |  (Docs-as-Code)  |  | (Actions / CI/CD) |  |  (Roadmap)    |   |
|  +------------------+  +---------+---------+  +-------+-------+   |
|                                  |                    ^           |
|                                  v                    |           |
|                        +-------------------+  GraphQL |           |
|                        |  GHCR (ghcr.io)   |  (PROJECT_TOKEN)     |
|                        | Container Images  |          |           |
|                        +---------+---------+          |           |
+----------------------------------|------------------- |-----------+
                                   |                    |
                     Pull / Image  |                    | Scheduled
                     (planned)     |                    | Rollover
                                   v                    |
+-------------------------------------------------------------------+
|                    Local Homelab Workstation                      |
|                                                                   |
|  +-------------------------------------------------------------+  |
|  | Local Secret Store: pass (GPG-encrypted, never in Git)      |  |
|  +-------------------------------------------------------------+  |
|                                                                   |
|  +-------------------------------------------------------------+  |
|  | k3s-vm (Ubuntu Server VM, planned)                          |  |
|  |  - K3s (lightweight Kubernetes)                             |  |
|  |  - ArgoCD (planned GitOps sync)                             |  |
|  |  - imagePullSecrets (planned GHCR auth)                     |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

## 2. Core Components & Responsibilities

- **Documentation (`jas-solutions/docs`):** Single source of truth for architecture, inventory, onboarding, ADRs, runbooks, and blameless postmortems.
- **CI/CD & Automation (`jas-solutions/workflows`):** Reusable GitHub Actions workflows for builds, security checks, and automated maintenance (such as rolling over overdue dates in the `jas-solutions Roadmap` project).
- **Container Registry (`ghcr.io/jas-solutions/*`):** Stores built container images close to source repositories; favors public packages for non-sensitive demo workloads to stay comfortably inside free tiers.
- **Local Kubernetes Lab (`k3s-vm`):** Provides a real Kubernetes API, RBAC, networking, and GitOps practice environment without cloud compute costs.
- **GitOps Controller (Planned — ArgoCD):** Reconciles desired cluster state from Git into K3s once the base VM and registry pull flow are verified.

## 3. Security & Trust Boundaries

1. **Local Workstation ↔ Git:** Uses SSH keys (`~/.ssh/id_ed25519`) tied to the personal GitHub account (`Guaxinobi`), with access scoped by organization membership.
2. **Local Secrets ↔ CLI / Automation:** Secrets live GPG-encrypted in `pass` and are injected at runtime (e.g., `pass show ... | head -n1`) rather than stored in shell history or repositories.
3. **GitHub Actions ↔ Organization Resources:** Follows **least privilege** using fine-grained PATs and scoped Organization Secrets:
   - `PROJECT_TOKEN` is restricted to `jas-solutions` Organization **Projects (Read and write)** and exposed only to selected repositories.
   - `ANTHROPIC_API_KEY` is scoped to selected repositories with explicit expiration and rotation tracking.
4. **Cluster ↔ Registry (Planned):** Private image pulls will use scoped `imagePullSecrets` rather than overly broad credentials.

## 4. Key Design Principles

- **Docs-as-Code:** Operational knowledge lives next to code in version-controlled Markdown with peer-style templates.
- **Least Privilege & Short Lifecycles:** Prefer fine-grained tokens, selected repository visibility, and documented expiration dates.
- **Signal Over Noise:** Separate planning views (`Roadmap` vs. `Board`) and keep automation reversible and auditable.
- **Zero-Cost Portability:** Favor open standards (OCI images, Kubernetes API, GitOps, GPG) that transfer directly to enterprise platforms.

## 5. Planned Evolution

- **Phase 2 (CI & Registry):** Build and push a minimal test image to GHCR and add baseline scanning checks.
- **Phase 3 (Local K3s):** Stand up `k3s-vm`, verify GHCR pull secrets, and deploy a sample workload.
- **Phase 4 (GitOps & Secrets-in-Git):** Introduce ArgoCD reconciliation and evaluate encrypted manifests (e.g., SOPS or Sealed Secrets).