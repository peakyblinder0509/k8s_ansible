# Task 2 – Kubernetes Cluster Setup via Ansible (Locate360)

Fully automated cluster bring-up: Docker, Containerd, kubeadm/kubelet/kubectl,
master init, worker join, and NGINX Ingress — all in one `ansible-playbook` run.
No manual SSH into any node is required at any point.

## Prerequisites (on your Ansible control machine, e.g. your ThinkPad or a jump EC2)

```bash
sudo apt install -y ansible
ansible-galaxy collection install ansible.posix community.general
```

- SSH key-based access (no password) from the control machine to every node.
- Target nodes: Ubuntu 22.04 EC2 instances, security groups allowing:
  - 6443 (API server) between control machine/master and workers
  - 10250, 10251, 10252 (kubelet/scheduler/controller-manager) between nodes
  - 179 (Calico BGP), 30000-32767 (NodePort range for ingress)

## 1. Update inventory

Edit `inventory/hosts.ini` with your actual master/worker private IPs and the
correct `.pem` key path.

## 2. Run the playbook

```bash
cd k8s-ansible
ansible-playbook site.yml
```

This runs, in order, with zero manual intervention:

1. **docker** role – installs Docker Engine on every node (for image builds via Jenkins/Harbor)
2. **containerd** role – installs and configures containerd as the kubelet CRI (SystemdCgroup=true, swap off, sysctl/br_netfilter set)
3. **kubernetes** role – installs kubeadm, kubelet, kubectl (version-pinned + held) on every node
4. **master** role – runs `kubeadm init`, sets up kubeconfig, installs Calico CNI, and dynamically generates a fresh join token
5. **worker** role – each worker automatically runs `kubeadm join` using the token pulled from the master's Ansible facts (`hostvars`) — no copy-pasting join commands over SSH
6. **ingress** role – waits for nodes to be Ready, installs NGINX Ingress Controller, patches its Service to NodePort
7. **Final check** – prints `kubectl get nodes` and `kubectl get pods -A` output

## 3. Verify

```bash
ssh ubuntu@<master-ip> kubectl get nodes -o wide
ssh ubuntu@<master-ip> kubectl get pods -n ingress-nginx
```

(Verification SSH is optional/manual — cluster setup itself needs none.)

## Notes for your Locate360 / Harbor setup

- `group_vars/all.yml` has `configure_harbor_registry: true` — this pre-configures
  both Docker's `daemon.json` and containerd's registry config to trust your
  Harbor host as insecure (adjust `harbor_registry_host` and switch to proper
  TLS certs for production instead of `insecure_skip_verify`).
- Re-running `site.yml` is idempotent: `kubeadm init`/`join` are skipped if the
  node is already configured (checked via `/etc/kubernetes/admin.conf` and
  `kubelet.conf` stat checks).
- To add more workers later, just add them to `inventory/hosts.ini` under
  `[workers]` and re-run `ansible-playbook site.yml --limit workers,master` —
  the master will mint a fresh join token automatically.

## Troubleshooting

| Symptom | Check |
|---|---|
| `kubeadm join` fails with cert error | Token expired (24h) — just re-run `site.yml`, a fresh token is generated each run |
| Nodes stuck `NotReady` | Calico pods not Running — `kubectl get pods -n kube-system`, check `br_netfilter`/`overlay` modules loaded |
| Ingress pod `Pending` | Check `kubectl describe pod -n ingress-nginx` — usually taints on master (control-plane taint) blocking scheduling if you have single-node/worker capacity issues |
| Harbor push still unauthorized on nodes | Confirm `insecure-registries` in `/etc/docker/daemon.json` and containerd registry TLS block match your actual Harbor hostname:port |
