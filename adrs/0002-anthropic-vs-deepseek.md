# ADR 0002: Choose Anthropic API over DeepSeek for CI/CD Automation

* **Status:** Accepted
* **Date:** 2026-12-21

## Context

The `jas-solutions/workflows` repository uses an LLM API key inside GitHub Actions for lightweight automation tasks (e.g., summarizing changes, generating documentation assistance, and workflow helpers). To keep operational risk low, the key is subject to a **30-day rotation schedule** and a **strict hard budget limit** configured in the provider dashboard.

We evaluated Anthropic (Claude API) against DeepSeek as the primary API provider for this setup.

## Decision

Standardize on the **Anthropic API** (`ANTHROPIC_API_KEY`) for CI/CD automation in `jas-solutions`.

## Consequences

* **Positive:**
  * **Data Privacy & Compliance:** Anthropic provides clear API data-retention terms (API inputs/outputs are not used to train models by default) and operates under Western/US enterprise compliance standards, which aligns better with professional German/EU DevOps expectations.
  * **Reliability & Quality:** High API uptime, predictable rate limits, and consistently strong instruction-following and structured output (JSON/Markdown) reduce flaky CI/CD runs.
  * **Cost Transparency:** Dashboard-enforced monthly spend caps and straightforward per-token billing make it easy to guarantee near-zero surprise costs in a personal homelab.
* **Negative / Trade-offs:**
  * Higher per-token cost compared to DeepSeek for high-volume batch workloads (mitigated here by low CI/CD usage and hard budget caps).

## Alternatives Considered

* **DeepSeek API:** Lower raw token pricing, but rejected due to less predictable data-governance/compliance perception for enterprise-oriented portfolio setups, potential data-residency concerns, and higher risk of rate-limit or latency variance during automated runs.
* **Self-hosted local LLMs (e.g., Ollama on local VM):** Free per token, but rejected for GitHub Actions cloud runners because exposing a local endpoint to the public internet introduces unnecessary security surface area and operational overhead.