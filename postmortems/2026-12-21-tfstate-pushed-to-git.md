# Postmortem: Terraform State & Provider Binaries Committed to Git

- **Date:** 2026-12-21
- **Repository:** `jas-solutions/k3s-local-terraform`
- **Severity:** Low (Near Miss — no secrets leaked, local lab repo)
- **Status:** Resolved

## Summary
During the initial setup of `k3s-local-terraform`, the `.terraform/` directory and `terraform.tfstate` were accidentally committed and pushed to GitHub before a `.gitignore` file was in place.

## Impact
- No real secrets, credentials, or private keys were exposed (`betterleaks git -v .` reported `no leaks found`).
- Repository history temporarily contained unnecessary local provider binaries and Terraform state files.

## Root Cause
The repository was initialized and pushed before adding a standard Terraform `.gitignore` template (missing `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars`).

## Resolution
1. Scanned full Git history with `betterleaks git -v .` (57.06 KB scanned, no leaks found).
2. Added a Terraform `.gitignore` file and committed it.
3. Rewrote Git history using `git filter-repo --invert-paths --path .terraform --path terraform.tfstate --path terraform.tfstate.backup --force` (4 commits cleaned).
4. Verified removal with `git log --all --stat -- terraform.tfstate` (empty output).
5. Re-added `origin` and force-pushed the cleaned history to GitHub.

## Action Items / Prevention
- [x] Add `.gitignore` to `k3s-local-terraform`.
- [ ] Create Terraform repos with a standard `.gitignore` **before** running the first `git add` / `git commit`.
- [ ] Run `betterleaks` before pushing new infrastructure repositories.