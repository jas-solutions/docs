# Logbook

## 2026-12-22

I know it's not necessary to modularize `main.tf` but as preparation I summoned `variables.tf` with `agent_count` in it and `outputs.tf` with the two ouput blocks.

The k3s cluster is running now with the 3 nodes. I'm glad that I document everything. There are so many decisions, thoughts and information. This is my 3rd attempt dealing with kubernetes. After a pause I completely forgot where is running what and how to get access to everything. Questions appear in flash short moments. When I write I remember questions. Yes I use AI, but not to generate snippets and configuration anymore. It is just to save time I would spend on old school googleing everything. Also typing the bash commands etc instead of copy-pasting everything helps. First I started to write it analogally on a block but my writing is ugly af. Can't read sh!t. lol

I still have problems with YAGNI what IA tells me. "You ain't gonna need it" my a$$! How am I suppose to learn enterprise acting doing only least? I have time. This feels so good in comparison with all the things a I have to get done at work. Yes, I know - "work economical" and "internal things don't bring money". But how can I grow when solving things so bolemic - like "out of sight, out of mind"?

Gosh, I'm writing this like a diary and not like a logbook. But HEY! I am the captain of this local virtual ship and those are my thoughts. A little bit of humor doesn't kill anybody. 
But it should: Let the delinquents be keelhauled ARRRRRR! xD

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