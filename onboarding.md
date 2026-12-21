# Onboarding (`jas-solutions`)

Welcome to `jas-solutions`. This guide gets a new workstation or team member ready to work safely with our repositories, secrets, and local K3s homelab.

> **Important:** Never commit real secrets (tokens, API keys, passwords, or private SSH keys) to Git. Reference [Secrets & Access](linux/secrets.md) for all storage locations and rotation rules.

## 1. Prerequisites

Ensure the following tools are installed on your Linux workstation:

- `git`
- `ssh` (OpenSSH client)
- `gh` (GitHub CLI)
- `pass` (with a working GPG key pair)
- `terraform` *(required for local K3s provisioning)*
- `@virtualization` / `virsh` *(KVM/QEMU + libvirt on Fedora)*
- `kubectl` *(required to interact with the local K3s cluster)*

### Verify Installed Tools

```bash
git --version && gh --version && pass --version && ssh -V && terraform -version && virsh --version
```

- **Flag explanation:**
  - `--version` (on `git`, `gh`, `pass`, `virsh`): Prints the installed version and exits.
  - `-V` (on `ssh`): Prints the OpenSSH client version (capital `V`; lowercase `-v` enables verbose debug mode).
  - `-version` (on `terraform`): Single-dash flag used by Terraform to print its version.

## 2. GitHub Access & Authentication

1. **GitHub Organization:** Accept the invitation to the `jas-solutions` organization.
2. **SSH Key:** Generate or load your personal SSH key (`~/.ssh/id_ed25519`) and add the public key to your personal GitHub account under **Settings → SSH and GPG keys → New SSH key** (*Authentication Key*).
3. **GitHub PAT (`ghpat`):** Store your fine-grained Personal Access Token GPG-encrypted in `pass` (see [Secrets & Access](linux/secrets.md)).

### Verify Access

```bash
ssh -T git@github.com
GH_TOKEN=$(get-ghpat) gh auth status
```

- **Flag explanation:**
  - `-T` (on `ssh`): Disables pseudo-terminal allocation to avoid TTY warnings when GitHub declines interactive shell access.
  - `status`: Subcommand of `gh auth` that prints the current authentication state.

## 3. Clone Core Repositories

Clone repositories over SSH into your local workspace (e.g., `~/code/jas-solutions/`):

```bash
mkdir -p ~/code/jas-solutions && cd ~/code/jas-solutions
git clone git@github.com:jas-solutions/docs.git
git clone git@github.com:jas-solutions/workflows.git
```

- **Flag explanation:**
  - `-p` (on `mkdir`): Creates parent directories if they do not exist and avoids errors if the directory already exists.

If you need to create and initialize a brand-new repository locally, follow [Initialize a Local Repository](runbooks/init-local-repo.md).

## 4. Recommended Reading Order

1. [Architecture](architecture.md) — Understand the overall system design.
2. [Inventory](inventory.md) — Review active hosts, VMs, and repositories.
3. [Secrets & Access](linux/secrets.md) — Learn how tokens, SSH keys, and `pass` are managed.
4. [Architecture Decision Records (ADRs)](adrs/) — Read the reasoning behind key technical choices.
5. [Runbooks](runbooks/README.md) — Operational procedures, starting with [Local 3-Node K3s Cluster](runbooks/local-k3s-terraform-libvirt-fedora.md).
6. [Postmortems](postmortems/README.md) — Blameless incident reviews and lessons learned.

## 5. First-Day Workflow & Task Management

- **Roadmap & Issues:** All work across `jas-solutions` repositories is tracked in the GitHub Project board **`jas-solutions Roadmap`**.
- **Branching & PRs:** Work on a feature branch, open a Pull Request, and reference the issue (e.g., `Closes #12`) so the board updates automatically on merge.
- **No Plaintext Secrets:** Always inject secrets at runtime (e.g., `pass show ... | head -n1`) instead of hardcoding them in scripts or shell configs.

## Onboarding Checklist

- [ ] Required CLI tools installed and verified (`git`, `gh`, `pass`, `ssh`, `terraform`, `virsh`)
- [ ] Joined `jas-solutions` organization on GitHub
- [ ] SSH connection tested (`ssh -T git@github.com`)
- [ ] `ghpat` stored in `pass` and verified with `gh auth status`
- [ ] `docs` and `workflows` repositories cloned locally
- [ ] Local 3-node K3s cluster provisioned ([Runbook](runbooks/local-k3s-terraform-libvirt-fedora.md))
- [ ] Access to the `jas-solutions Roadmap` project board confirmed