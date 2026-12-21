# ADR 0003: Introduce Terraform for Declarative Infrastructure

* **Status:** Proposed / In Progress
* **Date:** 2026-12-21

## Context

Until now, infrastructure and repository configurations in `jas-solutions` have been managed manually or via ad-hoc Bash scripts. While sufficient for early bootstrapping, manual changes are harder to reproduce, audit, and recover from, and do not reflect modern Platform Engineering / GitOps practices.

We want to adopt **Terraform** for the first time in `jas-solutions` in a controlled, low-risk, and 100% free way.

## Decision

Adopt Terraform as a small, reproducible **Proof of Concept (PoC)** in a dedicated repository (`jas-solutions/infra`), following strict boundaries:

1. **Scope Separation:**
   * **Terraform (`infra` repo):** Manages foundational infrastructure and external providers (e.g., GitHub org/repo settings, cloud/VM provisioning, or base network resources).
   * **Kustomize & ArgoCD:** Manage everything *inside* the K3s cluster (deployments, services, manifests, and application lifecycle).
2. **State & Secret Hygiene:**
   * Terraform state files (`*.tfstate`, `*.tfstate.*`) and variable files containing secrets (`*.tfvars`) must **never** be committed to Git (enforced via `.gitignore`).
   * Start with local state (encrypted/backed up outside Git) or evaluate a free remote backend once the PoC stabilizes.
3. **Incremental Rollout:** Begin with a single, non-destructive resource block to validate workflow, formatting (`terraform fmt`), validation (`terraform validate`), and planning (`terraform plan`) before managing critical resources.

## Consequences

* **Positive:**
  * Infrastructure becomes version-controlled, reviewable via pull requests, and reproducible from scratch.
  * Establishes a clean architectural boundary between Infrastructure as Code (Terraform) and Kubernetes GitOps (Kustomize/ArgoCD).
  * Builds hands-on, career-relevant experience with industry-standard IaC tooling at zero financial cost.
* **Negative / Trade-offs:**
  * Initial learning curve for HCL, state lifecycle, and drift detection.
  * Local state limits collaborative workflows and CI/CD execution until a remote backend is introduced.

## Alternatives Considered

* **Continued manual setup / Bash scripts:** Rejected because imperative scripts are prone to configuration drift, lack built-in state tracking, and require manual idempotency handling.
* **Managing Kubernetes workloads directly with Terraform:** Rejected because mixing cluster provisioning and app manifests in Terraform creates slow, brittle plans and bypasses the reconciliation benefits of ArgoCD/GitOps.