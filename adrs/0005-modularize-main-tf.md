# 0005: Split Terraform configuration into standard file layout

- **Status:** Accepted
- **Date:** 2026-12-22

## Context

The `k3s-local-terraform` configuration currently manages a single 3-node local cluster (~80 lines in `main.tf`). Strictly following YAGNI, keeping everything in `main.tf` would be sufficient.

## Decision

We split the root module into the standard Terraform file layout (`main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`) instead of keeping everything in `main.tf`.

## Rationale

- **Practice & Convention:** Follows the idiomatic Terraform directory structure expected in team and enterprise environments.
- **Readability:** Separates configurable parameters (`variables.tf`) and exported values (`outputs.tf`) from resource definitions (`main.tf`).
- **Low Overhead:** Terraform automatically merges all `.tf` files in the same directory; no imports or extra tooling are required.

## Consequences

- Slightly more files to navigate for a very small setup.
- Cleaner starting point when adding configurable parameters (e.g., `agent_count`, static Cloud-Init IPs) later without changing resource blocks.