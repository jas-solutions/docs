# Lokales 2-Node K3s-Cluster mit Terraform & libvirt (Fedora)

## 1. Voraussetzungen prüfen & Virtualisierung einrichten

### 1.1 Hardware-Virtualisierung (KVM) prüfen
```bash
lsmod | grep kvm
```
- `lsmod`: Listet alle aktuell geladenen Linux-Kernelmodule auf.
- `grep kvm`: Filtert die Ausgabe nach KVM-Modulen.
- *Erwartetes Ergebnis:* `kvm_amd` (bei AMD-CPUs) oder `kvm_intel` (bei Intel-CPUs) wird angezeigt.

### 1.2 Virtualisierungs-Stack installieren (falls noch nicht vorhanden)
```bash
sudo dnf install -y @virtualization
```
- `-y`: Bestätigt alle Rückfragen automatisch mit „Yes“.
- `@virtualization`: Installiert die Paketgruppe für KVM, QEMU, `libvirt`, `virt-install` und `virt-manager`.

### 1.3 Modularen libvirt-Socket prüfen / aktivieren
Fedora nutzt standardmäßig modulare Daemons (`virtqemud`) statt des alten monolithischen `libvirtd`.
```bash
sudo systemctl enable --now virtqemud.socket
```
- `enable`: Aktiviert den Socket dauerhaft für den Systemstart.
- `--now`: Startet ihn sofort in der aktuellen Sitzung.
- *Prüfung:* `systemctl status virtqemud.socket` sollte **`active (listening)`** anzeigen.

### 1.4 Benutzerrechte setzen
Damit VMs ohne `sudo` verwaltet werden können:
```bash
sudo usermod -aG libvirt $USER
```
- `-aG`: Fügt den Benutzer zusätzlich (`-a`, append) zur Gruppe (`-G`) `libvirt` hinzu, ohne bestehende Gruppen zu entfernen.
- *Hinweis:* Einmal ab- und wieder anmelden (oder `newgrp libvirt` ausführen).
- *Prüfung:* `groups` enthält `libvirt` und `virsh list --all` läuft ohne Berechtigungsfehler durch.

---

## 2. Terraform auf Fedora installieren

Da die Standard-Doku oft Ubuntu/Debian (`apt`) zeigt, wird auf Fedora das offizielle RPM-Repository von HashiCorp über `dnf` eingebunden:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf install -y terraform
```
- `dnf-plugins-core`: Stellt das Plugin `config-manager` bereit.
- `config-manager addrepo --from-repofile=...`: Lädt die offizielle HashiCorp-`.repo`-Datei und legt sie in `/etc/yum.repos.d/` ab. *(Auf älteren `dnf4`-Systemen lautet der Befehl `sudo dnf config-manager --add-repo <URL>`.)*
- `-y`: Bestätigt Installation und GPG-Key-Import automatisch.
- *Prüfung:* `terraform -version` gibt die installierte Version aus.

---

## 3. Terraform-Projekt anlegen

### 3.1 Verzeichnis erstellen
```bash
mkdir -p ~/code/jas-solutions/k3s-local-terraform
cd ~/code/jas-solutions/k3s-local-terraform
```
- `-p`: Erstellt auch fehlende übergeordnete Verzeichnisse ohne Fehlermeldung.

### 3.2 `providers.tf`
```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.8"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

### 3.3 `cloud-init-server.yaml`
*(Ersetze `<DEIN_PUBLIC_SSH_KEY>` mit dem Inhalt deiner `~/.ssh/id_ed25519.pub`.)*
```yaml
#cloud-config
hostname: k3s-server
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    ssh_authorized_keys:
      - <DEIN_PUBLIC_SSH_KEY>
package_update: true
packages:
  - curl
  - qemu-guest-agent
runcmd:
  - systemctl enable --now qemu-guest-agent
  - curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --token=lokales-lab-token-123" sh -
```

### 3.4 `cloud-init-agent.yaml`
```yaml
#cloud-config
hostname: k3s-agent
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    ssh_authorized_keys:
      - <DEIN_PUBLIC_SSH_KEY>
package_update: true
packages:
  - curl
  - qemu-guest-agent
runcmd:
  - systemctl enable --now qemu-guest-agent
  - curl -sfL https://get.k3s.io | K3S_URL="https://${server_ip}:6443" K3S_TOKEN="lokales-lab-token-123" sh -
```

### 3.5 `main.tf`
Alle Volumes und Cloud-Init-ISOs bleiben bewusst im `default`-Pool (`/var/lib/libvirt/images`), um SELinux-Probleme unter Fedora zu vermeiden.

```hcl
resource "libvirt_network" "k3s_net" {
  name      = "k3s-network"
  mode      = "nat"
  domain    = "k3s.local"
  addresses = ["10.17.3.0/24"]
  dhcp {
    enabled = true
  }
}

resource "libvirt_volume" "ubuntu_base" {
  name   = "ubuntu-24.04-base.qcow2"
  pool   = "default"
  source = "https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img"
}

resource "libvirt_volume" "k3s_server_disk" {
  name           = "k3s-server.qcow2"
  pool           = "default"
  base_volume_id = libvirt_volume.ubuntu_base.id
  size           = 21474836480 # 20 GB
}

resource "libvirt_volume" "k3s_agent_disk" {
  name           = "k3s-agent.qcow2"
  pool           = "default"
  base_volume_id = libvirt_volume.ubuntu_base.id
  size           = 21474836480 # 20 GB
}

resource "libvirt_cloudinit_disk" "server_init" {
  name      = "k3s-server-cloudinit.iso"
  pool      = "default"
  user_data = file("${path.module}/cloud-init-server.yaml")
}

resource "libvirt_domain" "k3s_server" {
  name      = "k3s-server"
  memory    = 4096
  vcpu      = 2
  cloudinit = libvirt_cloudinit_disk.server_init.id

  disk {
    volume_id = libvirt_volume.k3s_server_disk.id
  }

  network_interface {
    network_id     = libvirt_network.k3s_net.id
    wait_for_lease = true
  }
}

resource "libvirt_cloudinit_disk" "agent_init" {
  name = "k3s-agent-cloudinit.iso"
  pool = "default"
  user_data = templatefile("${path.module}/cloud-init-agent.yaml", {
    server_ip = libvirt_domain.k3s_server.network_interface[0].addresses[0]
  })
}

resource "libvirt_domain" "k3s_agent" {
  name      = "k3s-agent"
  memory    = 4096
  vcpu      = 2
  cloudinit = libvirt_cloudinit_disk.agent_init.id

  disk {
    volume_id = libvirt_volume.k3s_agent_disk.id
  }

  network_interface {
    network_id     = libvirt_network.k3s_net.id
    wait_for_lease = true
  }
}

output "k3s_server_ip" {
  value = libvirt_domain.k3s_server.network_interface[0].addresses[0]
}

output "k3s_agent_ip" {
  value = libvirt_domain.k3s_agent.network_interface[0].addresses[0]
}
```

---

## 4. Cluster starten, prüfen & aufräumen

### 4.1 Initialisieren, prüfen und ausrollen
```bash
terraform init
terraform validate
terraform apply
```
- `terraform init`: Lädt den `dmacvicar/libvirt`-Provider herunter.
- `terraform validate`: Prüft Syntax und Referenzen in den `.tf`-Dateien vor dem Start.
- `terraform apply`: Erstellt Netzwerk, Basis-Volume, Node-Disks, Cloud-Init-ISOs und startet beide VMs.

### 4.2 Nodes prüfen
Nach etwa 1–2 Minuten (wenn Cloud-Init K3s installiert hat):
```bash
ssh ubuntu@$(terraform output -raw k3s_server_ip) "sudo kubectl get nodes"
```
- `-raw`: Gibt die IP-Adresse ohne Anführungszeichen aus, damit `ssh` sie direkt verwenden kann.
- *Erwartetes Ergebnis:* `k3s-server` und `k3s-agent` stehen beide im Status `Ready`.

### 4.3 Cluster rückstandslos entfernen
```bash
terraform destroy
```
- Löscht exakt alle von Terraform angelegten VMs, Disks, Cloud-Init-ISOs und das virtuelle Netzwerk.