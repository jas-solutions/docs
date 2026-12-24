# Runbook: Remote-Zugriff auf `felisha` (Surface Pro X & Google Pixel 9 `gugu`)

Dieses Runbook beschreibt die Einrichtung und den Alltagstest für den Remote-Zugriff auf den Fedora-Host **`felisha`** (inkl. KVM/libvirt-VMs und K3s-Lab) via **Tailscale**, **SSH** und **Mosh/tmux**.

---

## 1. Vorbereitung auf dem Host (`felisha` / Fedora)

1. **SSH-Dienst aktivieren und sofort starten:**
   ```bash
   sudo systemctl enable --now sshd
   ```
   - `systemctl enable --now sshd`: Aktiviert den SSH-Server dauerhaft für den Systemstart (`enable`) und startet ihn sofort (`--now`).
   - *Verifikation:* `systemctl is-active sshd` gibt `active` zurück.

2. **Tailscale-Status und IPv4-Adresse prüfen:**
   ```bash
   tailscale status
   tailscale ip -4
   ```
   - `status`: Listet alle Geräte im Tailnet inklusive Online-Status auf.
   - `ip -4`: Gibt die eindeutige Tailscale-IPv4-Adresse von `felisha` zurück (z. B. `100.x.y.z`).
   - *Verifikation:* `felisha`, `mwajuma` und `gugu` erscheinen in `tailscale status`.

3. **Dateirechte für SSH-Keys prüfen:**
   ```bash
   ls -la ~/.ssh/authorized_keys
   ```
   - *Verifikation:* Die Dateirechte müssen `-rw-------` (`600`) sein.

---

## 2. Client 1: Surface Pro X (`mwajuma`, Windows + WSL Ubuntu)

1. **Tailscale in Windows verbinden:**
   - Tailscale-App starten und prüfen, ob der Status auf **Connected** steht.
   - *Verifikation:* `felisha` wird in der App als online angezeigt.

2. **SSH-Key in WSL erstellen und übertragen (einmalig):**
   ```bash
   ssh-keygen -t ed25519 -C "mwajuma-to-felisha"
   ssh-copy-id guaxinobi@<TAILSCALE-IP-ODER-HOSTNAME-FELISHA>
   ```
   - `-t ed25519`: Erstellt einen modernen, sicheren Ed25519-SSH-Schlüssel.
   - `-C`: Fügt einen Kommentar zur Identifikation in `authorized_keys` hinzu.
   - `ssh-copy-id`: Überträgt den öffentlichen Schlüssel auf `felisha`.
   - *Verifikation:* `ssh guaxinobi@<TAILSCALE-IP-ODER-HOSTNAME-FELISHA>` loggt dich ohne Passwortabfrage ein.

3. **SSH-Alias in `~/.ssh/config` (WSL) anlegen:**
   ```text
   Host felisha
       HostName felisha
       User guaxinobi
       ServerAliveInterval 60
       ServerAliveCountMax 3
   ```
   - `ServerAliveInterval 60`: Sendet alle 60 Sekunden ein Keep-Alive-Paket, um die Verbindung stabil zu halten.
   - `ServerAliveCountMax 3`: Beendet die Session erst nach 3 unbeantworteten Keep-Alives.
   - *Verifikation:* Ein einfaches `ssh felisha` öffnet direkt die Shell auf dem Fedora-Host.

4. **Session gegen Verbindungsabbrüche absichern (Mosh + tmux):**
   ```bash
   mosh felisha -- tmux new -A -s lab
   ```
   - `tmux new -A -s lab`: Erstellt die Session `lab` oder hängt sich automatisch wieder an sie an (`-A`), falls sie bereits läuft.
   - *Verifikation:* Nach einem Netzwerkwechsel oder Verbindungsabbruch läuft die Session exakt an derselben Stelle weiter.

---

## 3. Client 2: Google Pixel 9 (`gugu`, Termux)

1. **Tailscale-App auf `gugu` aktivieren und Namen prüfen:**
   - VPN-Tunnel in der Tailscale-App einschalten.
   - In der Tailscale Admin Console unter **Machines** den Gerätenamen auf `gugu` setzen (falls noch nicht geschehen).
   - *Verifikation:* Das VPN-/Schlüssel-Symbol erscheint in der Android-Statusleiste und `gugu` ist im Tailnet erreichbar.

2. **Benötigte Pakete in Termux installieren (einmalig):**
   ```bash
   pkg update && pkg install -y openssh mosh
   ```
   - `pkg update`: Aktualisiert die Termux-Paketquellen.
   - `pkg install -y`: Installiert `openssh` und `mosh` ohne Rückfrage (`-y`).
   - *Verifikation:* `which ssh mosh` gibt beide Pfade unter `/data/data/com.termux/files/usr/bin/` aus.

3. **SSH-Key auf `gugu` generieren und übertragen (einmalig):**
   ```bash
   ssh-keygen -t ed25519 -C "gugu-to-felisha"
   ssh-copy-id guaxinobi@felisha
   ```
   - *Verifikation:* `ssh guaxinobi@felisha` öffnet die Shell ohne Passwortabfrage.

4. **Schneller Health-Check (VMs + K3s-Nodes):**
   ```bash
   ssh guaxinobi@felisha "virsh -c qemu:///system list --all && echo '---' && kubectl get nodes"
   ```
   - `-c qemu:///system`: Verbindet sich mit der systemweiten libvirt-Instanz.
   - `&&`: Führt den nächsten Befehl nur bei Erfolg des vorherigen aus.
   - *Verifikation:* Der Status aller VMs (`running`/`shut off`) und K3s-Nodes wird direkt im Handy-Terminal ausgegeben.

---

## 4. Schnell-Troubleshooting

- **Timeout / Host nicht erreichbar:**
  - In der Tailscale-App prüfen, ob `felisha` bzw. `gugu` online ist (nicht im Standby/Suspend).

- **`Permission denied (publickey)`:**
  ```bash
  chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
  ```
  - `chmod 700`: Nur der Besitzer darf `.ssh` lesen, schreiben und betreten.
  - `chmod 600`: Nur der Besitzer darf `authorized_keys` lesen und schreiben.
  - *Verifikation:* `ssh -v felisha` meldet beim Verbinden `Server accepts key`.

- **Firewall blockiert Verbindung (`firewalld` auf Fedora):**
  ```bash
  sudo firewall-cmd --zone=trusted --add-interface=tailscale0 --permanent
  sudo firewall-cmd --reload
  ```
  - `--zone=trusted --add-interface=tailscale0`: Vertraut dem Tailscale-Interface (`tailscale0`) explizit.
  - `--permanent` + `--reload`: Speichert die Regel dauerhaft und lädt sie sofort.
  - *Verifikation:* `sudo firewall-cmd --zone=trusted --list-interfaces` führt `tailscale0` auf.