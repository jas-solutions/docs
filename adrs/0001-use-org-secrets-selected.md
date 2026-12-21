# ADR 0001: Use Organization Secrets with `selected` Visibility

* **Status:** Accepted
* **Date:** 2026-12-21

## Context

CI/CD automation in the `jas-solutions` GitHub organization requires sensitive credentials—specifically `ANTHROPIC_API_KEY` and `PROJECT_TOKEN` (for GitHub Projects v2 rollover automation). These credentials are generated and stored locally in `pass` (GPG-encrypted password store) and pushed to GitHub using the GitHub CLI (`gh`).

We need a repeatable secret-management pattern that enforces the **Principle of Least Privilege**, avoids credential sprawl across repositories, and keeps the setup free and easy to rotate.

## Decision

Store shared CI/CD credentials as **GitHub Organization Secrets** with `--visibility selected`, granting access only to the specific repositories that strictly require them (currently `workflows`):

```bash
pass show github/jas-solutions/anthropic-api-key | \
  gh secret set ANTHROPIC_API_KEY \
  --org jas-solutions \
  --visibility selected \
  --repos workflows
```

* `--org jas-solutions`: Sets the secret at the organization scope rather than duplicating it per repository.
* `--visibility selected`: Restricts secret exposure strictly to an explicit allowlist of repositories.
* `--repos workflows`: Specifies the exact target repository (or comma-separated list) permitted to read the secret during GitHub Actions runs.

Repository-level access must be explicitly approved per repository; no secret may default to `all`.

## Consequences

* **Positive:**
  * Enforces least privilege: new or unrelated repositories (including public repos or experimental sandboxes) cannot access sensitive tokens.
  * Centralizes rotation: updating a key in `pass` and running `gh secret set` once updates it across all authorized repositories.
  * Matches real-world platform engineering and compliance standards without incurring extra costs (no paid Vault/KMS required).
* **Negative / Trade-offs:**
  * Slightly higher operational friction: adding a new repository that needs an existing secret requires updating the allowlist.
  * Relies on the local `pass` store and GPG key remaining backed up and accessible for future rotations.

## Alternatives Considered

* **Organization secrets with `--visibility all`:** Rejected because it violates least privilege and increases the blast radius if any repository workflow is misconfigured or compromised.
* **Duplicated repository secrets:** Rejected because it creates drift during 30-day key rotations and increases the risk of stale or forgotten credentials.