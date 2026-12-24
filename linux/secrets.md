# Secrets & Access (jas-solutions)

> **Important:** This file contains **no** actual secrets (tokens, API keys, passwords, or private SSH keys)—only storage locations, names, and procedures.

## Overview

| Access / Secret | Local Storage | Remote Storage | Next Rotation / Note |
| :--- | :--- | :--- | :--- |
| GitHub PAT (`ghpat`) | `pass` (e.g., `development/ghpat`) | GitHub account `Guaxinobi` | Used via `GH_TOKEN=$(get-ghpat)` |
| SSH access to GitHub | `~/.ssh/id_ed25519` | GitHub account `Guaxinobi` → **SSH keys** | Tied to the personal account, not the org |
| Anthropic API key | `pass` → `development/anthropic-api-key` | GitHub org `jas-solutions` → Secret `ANTHROPIC_API_KEY` | **Expires: 2027-01-19** (30-day validity) |
| GitHub Project Rollover Token (`jas-project-rollover`) | `pass` → `development/jas-project-rollover` | GitHub org `jas-solutions` → Secret `PROJECT_TOKEN` | **Expires: 2027-12-21** (366-day validity; Org `Projects: Read and write` only) |
| K3s Cluster Join Token (`K3S_TOKEN`) | `pass` → `infra/k3s-token` | Injected via Terraform variable (`TF_VAR_k3s_token`) into `k3s-local-terraform` | Local homelab only; never commit in plaintext |

---

## 1. GitHub PAT (`ghpat`) & `gh` CLI

GPG: GNU Privacy Guard
The Personal Access Token is stored GPG-encrypted in `pass` and passed temporarily to `gh` commands only:

```bash
GH_TOKEN=$(get-ghpat) gh auth status
```

- **Flag explanation:** No flags are used here; `status` is the `gh auth` subcommand that prints the current authentication state.
- **Principle:** The token is never stored permanently in plaintext inside shell configs or repositories.

---

## 2. SSH Access to GitHub

The SSH key identifies the personal account (`Guaxinobi`). Permissions for `jas-solutions/*` come from the organization membership.

### Check Key Path & Agent

```bash
ssh-add -l
ssh-add ~/.ssh/id_ed25519
```

- **Flag explanation:**
  - `-l` (on `ssh-add`): Lists the fingerprints of all identities currently loaded into the SSH agent.

### Test Connection

```bash
ssh -T git@github.com
```

- **Flag explanation:**
  - `-T`: Disables pseudo-terminal allocation (avoids TTY warnings when GitHub rejects interactive shell access).
- **Expected output:** `Hi Guaxinobi! You've successfully authenticated, but GitHub does not provide shell access.`
- **Display public key** (if needed on a new machine):

```bash
cat ~/.ssh/id_ed25519.pub
```

- **GitHub location:** Profile picture → **Settings** → **SSH and GPG keys** → **New SSH key** (Type: *Authentication Key*).

### Troubleshooting: `Permission denied (publickey)`

1. Check if the agent is empty (`ssh-add -l` → run `ssh-add ~/.ssh/id_ed25519` if needed).
2. Check which key is being offered:

```bash
ssh -vT git@github.com 2>&1 | grep -E "Offering|Server accepts|Authentications"
```

- **Flag explanation:**
  - `-v`: Enables verbose debugging output from SSH so you can trace key negotiation.
  - `-T`: Disables pseudo-terminal allocation.
  - `2>&1`: Redirects standard error (`stderr`, fd 2) into standard output (`stdout`, fd 1) so `grep` can filter SSH debug lines.
  - `-E` (on `grep`): Enables extended regular expressions so `|` works as an alternation operator.

3. If `Offering public key` appears without `Server accepts`, the `.pub` key is missing from the GitHub account.

---

## 3. Anthropic API Key

### Save / Update Locally in `pass`

```bash
pass insert development/anthropic-api-key
# or to update (always keep the key on line 1):
pass edit development/anthropic-api-key
```

### Use Locally in the Shell

```bash
export ANTHROPIC_API_KEY="$(pass show development/anthropic-api-key | head -n1)"
```

- **Flag explanation:**
  - `-n1` (on `head`): Outputs only the first line, keeping extra metadata lines (such as expiry dates or notes) out of the environment variable.

### Set / Rotate as a GitHub Organization Secret

Following the **principle of least privilege**, the key is only exposed to explicitly selected repositories (`--visibility selected`):

```bash
GH_TOKEN=$(get-ghpat) gh secret set ANTHROPIC_API_KEY \
  --org jas-solutions \
  --visibility selected \
  --repos workflows \
  --body "$(pass show development/anthropic-api-key | head -n1)"
```

- **Flag explanation:**
  - `--org`: Targets the `jas-solutions` GitHub organization instead of a single repository.
  - `--visibility selected`: Restricts secret access to explicitly listed repositories rather than all org repos.
  - `--repos`: Comma-separated list of allowed repositories (without the `jas-solutions/` prefix).
  - `--body`: Passes the secret value non-interactively from `pass`.
  - `-n1` (on `head`): Reads only line 1 from the `pass` entry.
- **Note:** `--repos` completely overwrites the existing repository selection. For single changes, the web UI is more convenient (**Org `jas-solutions` → Settings → Secrets and variables → Actions**).
- **Verification:**

```bash
GH_TOKEN=$(get-ghpat) gh secret list --org jas-solutions
```

- **Flag explanation:**
  - `--org`: Lists secrets scoped to the `jas-solutions` organization.

### Rotation (before 2027-01-19)

1. Create a new key in the Anthropic dashboard (check the budget limit).
2. Update it in `pass` (`pass edit development/anthropic-api-key`, key on line 1).
3. Re-run the `gh secret set` command above.
4. Trigger a test workflow and delete the old key in the dashboard.

---

## 4. GitHub Project Rollover Token (`PROJECT_TOKEN`)

Fine-grained Personal Access Token created under the personal GitHub account (`Guaxinobi`) for automated date rollovers in the `jas-solutions Roadmap` project via the GitHub Projects v2 GraphQL API.

- **Token name:** `jas-project-rollover`
- **Resource owner:** `jas-solutions`
- **Repository access:** `Public repositories` (least privilege; no access to private repo contents needed)
- **Organization permissions:** `Projects` → **Read and write** (all other permissions set to *No access*)
- **Approval:** Automatically active when created by an organization owner; otherwise approve via **Org `jas-solutions` → Settings → Personal access tokens → Pending requests** and verify under **Active tokens**.

### Save / Update Locally in `pass`

```bash
pass insert -m development/jas-project-rollover
# or to update (always keep the token on line 1):
pass edit development/jas-project-rollover
```

- **Flag explanation:**
  - `-m` (`--multiline` on `pass insert`): Allows entering multiple lines (finish with `Ctrl+D`) so you can store the token on line 1 and metadata (expiry date, scope, usage) below it.

### Set / Rotate as a GitHub Organization Secret

Following the **principle of least privilege**, the secret is only exposed to the `workflows` repository:

```bash
GH_TOKEN=$(get-ghpat) gh secret set PROJECT_TOKEN \
  --org jas-solutions \
  --visibility selected \
  --repos workflows \
  --body "$(pass show development/jas-project-rollover | head -n1)"
```

- **Flag explanation:**
  - `--org`: Targets the `jas-solutions` GitHub organization instead of a single repository.
  - `--visibility selected`: Restricts secret access to explicitly listed repositories rather than all org repos.
  - `--repos`: Comma-separated list of allowed repositories (without the `jas-solutions/` prefix).
  - `--body`: Passes the secret value non-interactively from `pass`.
  - `-n1` (on `head`): Outputs only the first line (the token) from the `pass` entry, ignoring metadata lines.
- **Verification:**

```bash
GH_TOKEN=$(get-ghpat) gh secret list --org jas-solutions
```

- **Flag explanation:**
  - `--org`: Lists secrets scoped to the `jas-solutions` organization.

### Rotation (before 2027-12-21)

1. Generate a new fine-grained PAT under **Profile → Settings → Developer settings → Personal access tokens → Fine-grained tokens** with `Resource owner: jas-solutions`, `Repository access: Public repositories`, and `Organization permissions: Projects (Read and write)`.
2. Update it in `pass` (`pass edit development/jas-project-rollover`, token on line 1).
3. Re-run the `gh secret set PROJECT_TOKEN` command above.
4. Trigger the rollover workflow manually (`workflow_dispatch`) to verify, then revoke the old token in GitHub.

## 5. K3s Cluster Join Token (`K3S_TOKEN`)

Shared secret used by `k3s-agent` nodes to authenticate against `k3s-server` when joining the local cluster (`https://<server_ip>:6443`).

### Save / Generate Locally in `pass`

```bash
pass generate infra/k3s-token 32
# or insert manually:
pass insert -m infra/k3s-token