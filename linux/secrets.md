# Secrets & Zugriff (jas-solutions)

> **Wichtig:** Diese Datei enthält **keine** echten Secrets (Tokens, API-Keys, Passwörter oder private SSH-Keys), sondern ausschließlich Speicherorte, Namen und Abläufe.

## Übersicht

| Zugang / Secret | Speicherort lokal | Speicherort remote | Nächste Rotation / Hinweis |
| :--- | :--- | :--- | :--- |
| GitHub PAT (`ghpat`) | `pass` (z. B. `development/ghpat`) | GitHub-Account `Guaxinobi` | Nutzung per `GH_TOKEN=$(get-ghpat)` |
| SSH-Zugriff auf GitHub | `~/.ssh/id_ed25519` | GitHub-Account `Guaxinobi` → **SSH keys** | Hängt am persönlichen Account, nicht an der Org |
| Anthropic API-Key | `pass` → `development/anthropic-api-key` | GitHub Org `jas-solutions` → Secret `ANTHROPIC_API_KEY` | **Ablauf: 19.01.2027** (30 Tage Laufzeit) |

---

## 1. GitHub PAT (`ghpat`) & `gh` CLI

Der Personal Access Token liegt GPG-verschlüsselt in `pass` und wird für `gh`-Befehle nur temporär übergeben:

```bash
GH_TOKEN=$(get-ghpat) gh auth status
```

* **Prinzip:** Token wird nicht dauerhaft als Klartext in Shell-Configs oder Repos gespeichert.

---

## 2. SSH-Zugriff auf GitHub

Der SSH-Key identifiziert den persönlichen Account (`Guaxinobi`). Die Berechtigungen für `jas-solutions/*` ergeben sich über die Org-Mitgliedschaft.

### Key-Pfad & Agent prüfen

```bash
ssh-add -l
ssh-add ~/.ssh/id_ed25519
```

### Verbindung testen

```bash
ssh -T git@github.com
```

* **Erwartete Ausgabe:** `Hi Guaxinobi! You've successfully authenticated, but GitHub does not provide shell access.`
* **Public Key anzeigen** (falls auf einem neuen Rechner nötig):
```bash
cat ~/.ssh/id_ed25519.pub
```


* **Ablage auf GitHub:** Profilbild → **Settings** → **SSH and GPG keys** → **New SSH key** (Type: *Authentication Key*).

### Troubleshooting: `Permission denied (publickey)`

1. Prüfen, ob der Agent leer ist (`ssh-add -l` → ggf. `ssh-add ~/.ssh/id_ed25519`).
2. Prüfen, welcher Key angeboten wird:
```bash
ssh -vT git@github.com 2>&1 | grep -E "Offering|Server accepts|Authentications"
```


3. Wenn `Offering public key` erscheint, aber kein `Server accepts`, fehlt der `.pub`-Key im GitHub-Account.

---

## 3. Anthropic API-Key

### Lokal in `pass` speichern / aktualisieren

```bash
pass insert development/anthropic-api-key
# oder zum Aktualisieren (Key immer in Zeile 1 lassen):
pass edit development/anthropic-api-key
```

### Lokal in der Shell nutzen

```bash
export ANTHROPIC_API_KEY="$(pass show development/anthropic-api-key | head -n1)"
```

### Als GitHub Organization-Secret setzen / rotieren

Der Key wird nach dem **Least-Privilege-Prinzip** nur für explizit ausgewählte Repositories freigegeben (`--visibility selected`):

```bash
GH_TOKEN=$(get-ghpat) gh secret set ANTHROPIC_API_KEY \
  --org jas-solutions \
  --visibility selected \
  --repos workflows \
  --body "$(pass show development/anthropic-api-key | head -n1)"
```

* **Achtung:** `--repos` überschreibt die bestehende Repo-Auswahl komplett. Für einzelne Änderungen ist die Web-Oberfläche bequemer (**Org `jas-solutions` → Settings → Secrets and variables → Actions**).
* **Verifikation:**
```bash
GH_TOKEN=$(get-ghpat) gh secret list --org jas-solutions
```



### Rotation (vor dem 19.01.2027)

1. Neuen Key im Anthropic-Dashboard erstellen (Budget-Limit prüfen).
2. In `pass` aktualisieren (`pass edit development/anthropic-api-key`, Key in Zeile 1).
3. `gh secret set`-Befehl oben erneut ausführen.
4. Test-Workflow auslösen und alten Key im Dashboard löschen.

