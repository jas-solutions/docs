# Local 3-Node K3s Cluster with Terraform & libvirt (Fedora)

## 1. Check Prerequisites & Set Up Virtualization

### 1.1 Verify Hardware Virtualization (KVM)
```bash
lsmod | grep kvm
```
- `lsmod`: Lists all currently loaded Linux kernel modules.
- `grep kvm`: Filters the output for KVM-related modules.
- *Expected result:* `kvm_amd` (for AMD CPUs) or `kvm_intel` (for Intel CPUs) is listed.

### 1.2 Install the Virtualization Stack (if not already present)
```bash
sudo dnf install -y @virtualization
```
- `-y`: Automatically answers "yes" to all prompts.
- `@virtualization`: Installs the package group containing KVM, QEMU, `libvirt`, `virt-install`, and `virt-manager`.

### 1.3 Enable the Modular libvirt Socket
Fedora uses modular daemons (`virtqemud`) by default instead of the legacy monolithic `libvirtd`.
```bash
sudo systemctl enable --now virtqemud.socket
```
- `enable`: Enables the socket persistently on boot.
- `--now`: Starts it immediately in the current session.
- *Verification:* `systemctl status virtqemud.socket` should show **`active (listening)`**.

### 1.4 Configure User Permissions
Allow managing VMs without `sudo`:
```bash
sudo usermod -aG libvirt $USER
```
- `-aG`: Appends (`-a`) the user to the supplementary group (`-G`) `libvirt` without removing existing group memberships.
- *Note:* Log out and back in (or run `newgrp libvirt`) for the change to take effect.
- *Verification:* `groups` includes `libvirt`, and `virsh list --all` runs without permission errors.

---

## 2. Install Terraform on Fedora

Since most documentation covers Ubuntu/Debian (`apt`), add the official HashiCorp RPM repository via `dnf` on Fedora:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=[https://rpm.releases.hashicorp.com/fedora/hashicorp.repo](https://rpm.releases.hashicorp.com/fedora/hashicorp.repo)
sudo dnf install -y terraform
```
- `dnf-plugins-core`: Provides the `config-manager` plugin.
- `config-manager addrepo --from-repofile=...`: Downloads the official HashiCorp `.repo` file into `/etc/yum.repos.d/`. *(On older `dnf4` systems, use `sudo dnf config-manager --add-repo <URL>`.)*
- `-y`: Automatically confirms package installation and GPG key import.
- *Verification:* `terraform -version` prints the installed Terraform version.

---

## 3. Create the Terraform Project

### 3.1 Create Project Directory
```bash
mkdir -p ~/code/jas-solutions/k3s-local-terraform
cd ~/code/jas-solutions/k3s-local-terraform
```
- `-p`: Creates any missing parent directories without throwing an error.

### 3.2 `providers.tf`
```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.8.0"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

### 3.3 `cloud-init-server.yaml`
*(Replace `<YOUR_PUBLIC_SSH_KEY>` with the contents of your `~/.ssh/id_ed25519.pub`.)*
```yaml
#cloud-config
hostname: k3s-server
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    ssh_authorized_keys:
      - <YOUR_PUBLIC_SSH_KEY>
package_update: true
packages:
  - curl
  - qemu-guest-agent
runcmd:
  - systemctl enable --now qemu-guest-agent
  - curl -sfL [https://get.k3s.io](https://get.k3s.io) | INSTALL_K3S_EXEC="server --token=lokales-lab-token-123 --node-taint CriticalAddonsOnly=true:NoExecute" sh -
```
- *Note:* The `--node-taint` keeps regular application workloads off the control-plane node (`k3s-server`) so they run on the worker agents.

### 3.4 `cloud-init-agent.yaml`
```yaml
#cloud-config
hostname: k3s-agent-${agent_index}
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    ssh_authorized_keys:
      - <YOUR_PUBLIC_SSH_KEY>
package_update: true
packages:
  - curl
  - qemu-guest-agent
runcmd:
  - systemctl enable --now qemu-guest-agent
  - curl -sfL [https://get.k3s.io](https://get.k3s.io) | K3S_URL="https://${server_ip}:6443" K3S_TOKEN="lokales-lab-token-123" sh -
```

### 3.5 `main.tf`
All volumes and cloud-init ISOs are intentionally kept in the `default` pool (`/var/lib/libvirt/images`) to avoid SELinux permission-denied issues on Fedora.

```hcl
variable "agent_count" {
  type    = number
  default = 2
}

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
  source = "[https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img](https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img)"
}

resource "libvirt_volume" "k3s_server_disk" {
  name           = "k3s-server.qcow2"
  pool           = "default"
  base_volume_id = libvirt_volume.ubuntu_base.id
  size           = 21474836480 # 20 GB
}

resource "libvirt_volume" "k3s_agent_disk" {
  count          = var.agent_count
  name           = "k3s-agent-${count.index + 1}.qcow2"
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
  count = var.agent_count
  name  = "k3s-agent-cloudinit-${count.index + 1}.iso"
  pool  = "default"
  user_data = templatefile("${path.module}/cloud-init-agent.yaml", {
    agent_index = count.index + 1
    server_ip   = libvirt_domain.k3s_server.network_interface[0].addresses[0]
  })
}

resource "libvirt_domain" "k3s_agent" {
  count     = var.agent_count
  name      = "k3s-agent-${count.index + 1}"
  memory    = 4096
  vcpu      = 2
  cloudinit = libvirt_cloudinit_disk.agent_init[count.index].id

  disk {
    volume_id = libvirt_volume.k3s_agent_disk[count.index].id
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
  value = [for agent in libvirt_domain.k3s_agent : agent.network_interface[0].addresses[0]]
}
```

---

## 4. Provision, Verify & Clean Up

### 4.1 Initialize, Validate, and Apply
```bash
terraform init
terraform validate
terraform apply
```
- `terraform init`: Downloads the `dmacvicar/libvirt` provider plugin.
- `terraform validate`: Checks syntax and resource references before deployment.
- `terraform apply`: Creates the NAT network, base image volume, 3 copy-on-write node disks, 3 cloud-init ISOs, and boots all 3 VMs (11 resources total).

### 4.2 Monitor Volumes (Optional)
```bash
watch -n 2 virsh vol-list default --details
```
- `-n 2`: Refreshes the output every 2 seconds.
- `--details`: Shows full path, capacity, and allocation for each volume in the `default` pool.

### 4.3 Verify Nodes via SSH
After ~1–2 minutes (once cloud-init finishes installing K3s):
```bash
ssh ubuntu@$(terraform output -raw k3s_server_ip) "sudo kubectl get nodes"
```
- `-raw`: Outputs the IP address without surrounding quotes so `ssh` can use it directly.
- *Expected result:* `k3s-server`, `k3s-agent-1`, and `k3s-agent-2` are all in `Ready` state.

### 4.4 Fetch `kubeconfig` to Local Machine (Next Step)
```bash
scp ubuntu@$(terraform output -raw k3s_server_ip):/etc/rancher/k3s/k3s.yaml ~/.kube/k3s-local.yaml
sed -i "s/127.0.0.1/$(terraform output -raw k3s_server_ip)/g" ~/.kube/k3s-local.yaml
export KUBECONFIG=~/.kube/k3s-local.yaml
kubectl get nodes
```
- `scp`: Securely copies the cluster config file from `k3s-server` to your Fedora host.
- `sed -i`: Edits the file in place (`-i`), replacing `127.0.0.1` with the actual server IP (`g` = global replacement on the line).
- `export KUBECONFIG=...`: Points `kubectl` to the local lab cluster config for the current shell session.

### 4.5 Destroy the Cluster
```bash
terraform destroy
```
- Cleanly removes all Terraform-managed VMs, node disks, cloud-init ISOs, and the virtual network.

---

## 5. Next Steps Checklist
- [x] Provision 3-node cluster with Terraform (`11 added, 0 changed, 0 destroyed`)
- [ ] Verify K3s service & node readiness via SSH
- [ ] Copy `kubeconfig` locally and run `kubectl get nodes`
- [ ] Deploy sample workloads with `replicas: 2` and `podAntiAffinity`
- [ ] Test `kubectl drain` / Day-2 operations
- [ ] Bootstrap GitOps with ArgoCD & Kustomize