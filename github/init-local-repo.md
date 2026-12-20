```bash
mkdir docs && cd docs
echo "# jas-solutions Docs" > README.md
git init -b main
```
Leeres Git-Repository in /home/guaxinobi/code/jas-solutions/docs/.git/ initialisiert
```bash
git add .
git commit -m "chore: init private docs repo"
``` 
```console
[main (Root-Commit) bcba5a5] chore: init private docs repo
1 file changed, 1 insertion(+)
create mode 100644 README.md
```
```bash
GH_TOKEN=$(get-ghpat) gh repo create jas-solutions/docs --private --source=. --remote=origin --push
```
```console
✓ Created repository jas-solutions/docs on github.com
 https://github.com/jas-solutions/docs
✓ Added remote https://github.com/jas-solutions/docs.git
Objekte aufzählen: 3, fertig.
Zähle Objekte: 100% (3/3), fertig.
Schreibe Objekte: 100% (3/3), 246 Byte | 246.00 KiB/s, fertig.
Gesamt 3 (Delta 0), Wiederverwendet 0 (Delta 0), Paket wiederverwendet 0 (von 0)
To https://github.com/jas-solutions/docs.git
 * [new branch]      HEAD -> main
Branch 'main' folgt nun 'origin/main'.
✓ Pushed commits to https://github.com/jas-solutions/docs.git
 ```