# 0004: Run K3s cluster locally instead of on a vServer

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

Running a Kubernetes (K3s) cluster for testing, learning, and portfolio development requires compute and memory resources. Renting a dedicated vServer incurs ongoing monthly costs that are unnecessary for a purely local learning lab.

## Decision

We run the K3s cluster locally on the Fedora host workstation using KVM/QEMU (`@virtualization`) and `libvirt` with 3 virtual nodes (1 control plane, 2 workers) provisioned via Terraform (`dmacvicar/libvirt`).

## Rationale

- **Cost Efficiency:** Zero recurring hosting costs for testing, breaking, and rebuilding clusters.
- **Full Control:** Direct access to host resources, networking (`k3s-network`), snapshots, and serial consoles without cloud provider limits.
- **Fast Iteration:** Creating, destroying, and re-provisioning VMs via Terraform and local Copy-on-Write (`qcow2`) images takes seconds.

## Consequences

- **Resource Usage:** Cluster consumes host RAM and CPU while running (mitigated by shutting down VMs when not in use).
- **No Public Exposure:** The cluster is only accessible locally (no built-in public IP, TLS/ACME, or external DNS testing without tunneling).
- **Host Dependency:** Cluster availability depends on the local workstation being powered on and `k3s-network` being active.