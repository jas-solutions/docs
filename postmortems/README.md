# Postmortems

This directory contains **blameless incident reviews** documenting what went wrong, why it happened, and how we prevent it from happening again across `jas-solutions`.

> **Rule of thumb:** While [Runbooks](../runbooks/README.md) tell you *what to do* during an incident, **postmortems** capture *what we learned* after the incident is resolved.

## What Belongs Here?

- **Outages & Downtime:** Service interruptions in the local K3s cluster, unreachable VMs, or failed deployments.
- **Pipeline & Automation Failures:** Broken GitHub Actions workflows, failed GHCR pushes, or misconfigured GitOps syncs.
- **Security & Access Incidents:** Expired tokens causing failures, accidentally exposed configs, or permission lockouts (without pasting real secrets).
- **Near Misses:** Issues caught just before causing impact that still reveal a systemic weakness.

## What Does *Not* Belong Here?

- **No blaming individuals:** Focus on **systems, processes, and missing guardrails**, never on human error alone.
- **No actual secrets** (tokens, API keys, passwords, private SSH keys)—reference names and storage locations in [Secrets & Access](../linux/secrets.md) instead.
- **No step-by-step fix instructions:** Turn recurring fixes into [Runbooks](../runbooks/README.md) and link to them from the postmortem.

## Naming & Template

Use a date prefix followed by a short, descriptive title in lowercase kebab-case:
- `2026-12-20-ghcr-imagepullbackoff.md`
- `2027-01-20-expired-anthropic-api-key.md`

### Minimal Postmortem Structure

Every postmortem should follow this pattern:

1. **Summary:** 2–3 sentences describing what broke, impact, and duration.
2. **Timeline (UTC):** Key events with timestamps (detected → mitigated → resolved).
3. **Root Cause:** The underlying technical or process reason the failure occurred.
4. **Resolution:** How the issue was fixed.
5. **Action Items:** Concrete follow-up tasks (ideally linked to GitHub Issues in the `jas-solutions Roadmap`) to prevent recurrence—e.g., adding an alert, updating a runbook, or tightening a workflow check.

## Incident History

- *(Add links here as incidents occur, e.g., `[2026-12-20: GHCR ImagePullBackOff](2026-12-20-ghcr-imagepullbackoff.md)`)*