# Start and test running k3s cluster

## Initiate k3s cluster

### 1. Start network and VMs (if stopped)

```bash
sudo virsh net-start k3s-network && sudo virsh net-autostart k3s-network
sudo virsh start k3s-server && sudo virsh start k3s-agent-1 && sudo virsh start k3s-agent-2
```

### 2. Get node IPs of our cluster network
`sudo virsh net-dhcp-leases k3s-network`

Example output:

```bash
 Expiry Time           MAC-Adresse         Protocol   IP address       Hostname      Client ID or DUID
-----------------------------------------------------------------------------------------------------------------------------------------------
 2026-12-22 17:10:27   52:54:00:0e:90:54   ipv4       10.17.3.201/24   k3s-agent-1   ff:b5:5e:67:ff:00:02:00:00:ab:11:bc:0d:52:2a:35:86:2e:5a
 2026-12-22 17:10:27   52:54:00:e6:14:99   ipv4       10.17.3.124/24   k3s-server    ff:b5:5e:67:ff:00:02:00:00:ab:11:4e:cb:04:93:b3:2f:f8:7b
 2026-12-22 17:10:28   52:54:00:f2:e9:6c   ipv4       10.17.3.245/24   k3s-agent-2   ff:b5:5e:67:ff:00:02:00:00:ab:11:9d:45:9e:43:f8:22:59:9b
``` 

Verify that all nodes are running:
```bash
sudo virsh list --all
```

### 3. Get `kube-config` (`~/.kube/k3s-local.yaml`)
Connect to the cluster via SSH to k3s-server, replace 127.0.0.1 with the server's actual IP, and restrict file permissions:

```bash
mkdir -p ~/.kube && \
ssh ubuntu@10.17.3.124 'sudo cat /etc/rancher/k3s/k3s.yaml' | \
sed 's/127\.0\.0\.1/10.17.3.124/g' > ”~/.kube/k3s-local.yaml && \
chmod 600 ~/.kube/k3s-local.yaml
```

Connect to `k3s-server` node via `ssh` the user `ubuntu` defined inside `client-init-server.yaml`.

RegEx `'s/127\.0\.0\.1/10.17.3.124/g'` mask dots with backslash to replace `127.0.0.1` with `10.17.3.124` in  `cat` output of `k3s.yaml`  since `kubectl` runs on the local host machine and needs to know the IP of the `k3s-server` node. 

- `\` escape the dots so RegEx matches literal dots instead of arbitrary characters.
- `s` stands for "substitute".
- `/` separates searching expressions from replacement.
- `g` stands for global to replace all findings.

After that it saves the the modified `cat` output in `~/.kube/k3s-local.yaml` on the local host machine and gives it read and write permissions with `chmod 600` only for the user you are logged in as.

## Verify cluster
Export the kubeconfig for the current shell session and check node status: 

```bash
export KUBECONFIG=~/.kube/k3s-local.yaml
kubectl get nodes -o wide
```
- `-o wide`: Extends the output table with additional columns (`INTERNAL-IP`, `EXTERNAL-IP`, `OS-IMAGE`, `KERNEL-VERSION`, `CONTAINER-RUNTIME`)

All three nodes (`k3s-server`, `k3s-agent-1`, `k3s-agent-2`) should report status `Ready`.

If it makes sense to save an `alias` in `~/.bashrc`:
```bash
alias k3s-local="export KUBECONFIG=~/.kube/k3s-local.yaml"
```