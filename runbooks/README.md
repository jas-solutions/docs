# Runbooks

This directory contains **step-by-step operational procedures** for recurring tasks, maintenance, and incident response across `jas-solutions`.

> **Rule of thumb:** While [Architecture](../architecture.md) explains *how* the system is built and [ADRs](../adrs/ADRS.md) explain *why* decisions were made, **runbooks** explain *what to do* when you need to execute a task reliably under pressure.

## What Belongs Here?

- **Routine Maintenance:** Key and token rotations (e.g., Anthropic API key, GitHub PATs), OS/K3s updates, and backups.
- **Incident Response:** Step-by-step troubleshooting guides (e.g., `ImagePullBackOff` with GHCR, failing GitHub Actions workflows, unreachable K3s nodes).
- **Recovery Procedures:** Restoring services, reverting broken GitOps deployments, or re-bootstrapping the local lab VM.
- **Access & Permissions:** Onboarding/offboarding steps or emergency access revocation.

## What Does *Not* Belong Here?

- **No actual secrets** (tokens, passwords, API keys, private SSH keys)—reference storage locations in [Secrets & Access](../linux/secrets.md) instead.
- **No architecture discussions**—put those in `architecture.md` or `adrs/`.
- **No incident analyses**—document root causes and lessons learned in `../postmortems/`.

## Naming & Template

Use clear, action-oriented filenames in lowercase kebab-case:
- `rotate-anthropic-api-key.md`
- `troubleshoot-ghcr-imagepullbackoff.md`
- `restore-k3s-vm.md`

### Minimal Runbook Structure

Every runbook should follow this pattern:

1. **Purpose / Trigger:** When do you use this runbook?
2. **Prerequisites:** Required tools, permissions, or access (e.g., `pass`, `gh`, SSH key).
3. **Steps:** Exact, copy-pasteable commands with brief explanations.
4. **Verification:** How to confirm the procedure succeeded.
5. **Rollback / Escalation:** What to do if a step fails.

## Active Runbooks

- *(Add links here as you create them, e.g., `[Rotate Anthropic API Key](rotate-anthropic-api-key.md)`)*