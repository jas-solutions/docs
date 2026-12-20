# Initialize a Local Repository (`jas-solutions`)

Quick reference for creating a new local Git repository and publishing it to the `jas-solutions` GitHub organization via `gh`.

## Steps

```bash
mkdir <repo-name> && cd <repo-name>
echo "# <repo-name>" > README.md
git init -b main
git add README.md
git commit -m "chore: init private <repo-name> repo"
GH_TOKEN=$(get-ghpat) gh repo create jas-solutions/<repo-name> --private --source=. --remote=origin --push
```