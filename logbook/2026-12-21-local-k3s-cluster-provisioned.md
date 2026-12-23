---
title: "Local 3-Node K3s Cluster Provisioned"
date: 2026-12-21
tags:
  - k3s
  - terraform
  - libvirt
  - cloud
  - bsi-c5
  - git
---

## 2026-12-21

I canceled the subscription for my vServer hosted by Netcup because it's too expensive.
Checked Hetzner, but the low-cost options are not available anymore.
Guess I'm running a virtual multi-node cluster on my Fedora machine.

The ADRs for `jas-solutions` are finally in place, even if VSCodium keeps freezing on me every now and then.
Sometimes I wonder if keeping everything local and free is actually the smarter move for learning, or just another rabbit hole to maintain.

Successfully provisioned a local 3-node K3s cluster via Terraform with provider `dmacvicar/libvirt` (`11 added, 0 changed, 0 destroyed`).

Evaluated cloud destination platforms: **T Cloud Public (OTC)** (€250 start credits available with voucher `4UTCP250` until 2026-12-31, valid for 2 months) vs. **IONOS Cloud** (€0 HA control plane).

Knowledge: Migration / ClickOps pitfalls with missing IaC and the meaning of **BSI C5** (*Cloud Computing Compliance Criteria Catalogue* – 17 chapters).
Revise: `BSI`, `C5`, `MFA`, `CI/CD`, `RBAC`, `TLS`, `IAM`, `KMS`, `OIDC`, `CRY`, `BCM`, `PS`, `HR`, `INM`, `SIM` (wtf?!).

Terraform isn't that hard.
`providers.tf` is a small file with an easy and clear standardized structure -> understand local provisioning with `libvirt`, understand all enterprise solutions.
Revise `cloud-init-agent.yaml` and `cloud-init-server.yaml`.
Server -> Boss. Agents -> Minions.
`main.tf` started as a major brainfuck, but after splitting it up and understanding single resources, everything makes sense somehow.
I love the declarative principle.

Fck. Committed `.terraform/` and `terraform.tfstate`. Luckily none of them contained sensitive information.
To my future me: always create `README.md` AND filled `.gitignore` when creating new Repos. Maybe a good idea for an automated workflow :thinking:.