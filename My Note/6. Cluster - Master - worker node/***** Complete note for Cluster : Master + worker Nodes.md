# Production Cluster (K3s ও kubeadm: Master + Worker Node) — ক্লাস নোট (লেসন ৬)

এই গাইডে লেসন ৬-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **প্রোডাকশন-রেডি Kubernetes ক্লাস্টার** (১টি Master + ২টি Worker Node) কীভাবে **K3s** এবং **kubeadm** দিয়ে তৈরি করতে হয়, **NGINX Load Balancer**, **MetalLB বনাম NodePort**, **Laravel + HPA (Auto Scaling)**, **ফায়ারওয়াল**, **ব্যাকআপ (etcd snapshot)** এবং **Worker Node ম্যানেজমেন্ট** সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `1. KUBERNETES CLUSTER USING KUBEADM.md` — `kubeadm` দিয়ে প্রোডাকশন ও HA (Multi-Master) ক্লাস্টার সেটআপ, টোকেন রিজেনারেট, Worker-কে Master-এ প্রোমোট, ফায়ারওয়াল, TLS ও আপগ্রেড গাইড।
* `2. Cluster k3s for productino.md` — ৩টি VPS নোডে K3s + External NGINX LB + **MetalLB** + NGINX Ingress + Laravel & Horizon ডিপ্লয়মেন্ট।
* `2.1. K3s cluster with Nginx.md` — **MetalLB ছাড়াই** External NGINX LB → Worker `NodePort` (`30080`) + Laravel ও **HPA (Auto Scaling)** সেটআপ।
* `test.txt` — হাই-ট্রাফিক ফ্লো নোট (`Traffic → NGINX LB → K3s Cluster → Deployment/Service/Ingress/HPA/ConfigMap/Secret`)।

---

## ২. প্রোডাকশন আর্কিটেকচার (K3s — ৩টি VPS নোড)

```text
                       ┌──────────────────┐
                       │  Internet / User │
                       └────────┬─────────┘
                                │ HTTP / HTTPS (80 / 443)
                                ▼
                       ┌──────────────────┐
                       │   NGINX LB VPS   │  (Traffic → Worker NodePort 30080/30443)
                       └────────┬─────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
┌───────────────────┐                           ┌───────────────────┐
│     Worker-1      │                           │     Worker-2      │
│    (K3s Agent)    │                           │    (K3s Agent)    │
│  Laravel Pods/HPA │                           │  Laravel Pods/HPA │
└─────────▲─────────┘                           └─────────▲─────────┘
          │                                               │
          └───────────────────────┬───────────────────────┘
                                  │ Control Plane (6443)
                        ┌─────────┴─────────┐
                        │  Ctrl-1 (Master)  │
                        │    K3s Server     │
                        │  API + etcd/SQLite│
                        └───────────────────┘
```

---

## ৩. ধাপে ধাপে K3s প্রোডাকশন ক্লাস্টার সেটআপ

### ৩.১ সব VPS নোড প্রস্তুত করা (Ctrl-1, Worker-1, Worker-2)
```bash
# ১. Swap বন্ধ করা (Kubernetes-এর জন্য বাধ্যতামূলক)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# ২. প্যাকেজ আপডেট ও Time Sync (chrony) চালু করা
sudo apt update && sudo apt install -y curl apt-transport-https ca-certificates chrony
sudo systemctl enable --now chronyd || sudo systemctl enable --now chrony

# ৩. Kernel নেটওয়ার্ক সেটিংস
cat <<EOF | sudo tee /etc/sysctl.d/99-k3s.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl --system

# ৪. হোস্টনেম সেট করা (প্রতিটি সার্ভারে আলাদা)
sudo hostnamectl set-hostname ctrl-1     # Master-এ
sudo hostnamectl set-hostname worker-1   # Worker-1-এ
sudo hostnamectl set-hostname worker-2   # Worker-2-এ
```

---

### ৩.২ K3s Master Node (`Ctrl-1`) ইনস্টল করা
আপনি যদি এক্সটার্নাল NGINX LB বা MetalLB ব্যবহার করতে চান, তাহলে K3s-এর বিল্ট-ইন `servicelb` বন্ধ রেখে ইনস্টল করুন:
```bash
curl -sfL https://get.k3s.io | sh -s - server --disable servicelb
```
*(নোট: `--disable servicelb` না দিলে K3s-এর ডিফল্ট ServiceLB চালু থাকবে, যা ছোট বা সিঙ্গেল-নোড সেটআপে সরাসরি কাজ করে।)*

**Node Token বের করা ও `kubeconfig` সেটআপ:**
```bash
# Worker নোড যুক্ত করার জন্য Token দেখা
sudo cat /var/lib/rancher/k3s/server/node-token

# sudo ছাড়া kubectl চালানোর জন্য kubeconfig কপি করা
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config

# স্ট্যাটাস যাচাই
kubectl get nodes
kubectl get pods -n kube-system
```

---

### ৩.৩ K3s Worker Nodes (`Worker-1`, `Worker-2`) যুক্ত করা
Master থেকে পাওয়া `<MASTER_IP>` এবং `<NODE_TOKEN>` বসিয়ে প্রতিটি Worker নোডে চালান:
```bash
export K3S_URL="https://<MASTER_IP>:6443"
export K3S_TOKEN="<MASTER_NODE_TOKEN>"

curl -sfL https://get.k3s.io | K3S_URL=${K3S_URL} K3S_TOKEN=${K3S_TOKEN} sh -
```
Master-এ ফিরে এসে যাচাই করুন:
```bash
kubectl get nodes -o wide
```

---

## ৪. লোড ব্যালেন্সিং-এর ২টি প্রোডাকশন পদ্ধতি (K3s)

### পদ্ধতি A: External NGINX LB → NodePort (MetalLB ছাড়া — সবচেয়ে সহজ)
আলাদা একটি VPS-এ NGINX বসিয়ে সরাসরি Worker নোডগুলোর NodePort (`30080`/`30443`)-এ ট্রাফিক পাঠানো:

```bash
sudo apt install -y nginx
```
`/etc/nginx/conf.d/k3s_lb.conf` ফাইলে যোগ করুন:
```nginx
stream {
    upstream k3s_nodes {
        server <WORKER-1_IP>:30080;
        server <WORKER-2_IP>:30080;
    }

    server {
        listen 80;
        proxy_pass k3s_nodes;
    }

    server {
        listen 443;
        proxy_pass k3s_nodes;
    }
}
```
```bash
sudo systemctl enable --now nginx
```
*(Kubernetes API-ও `6443` পোর্টে এভাবে `stream` ব্লক দিয়ে প্রক্সি করা যায়।)*

---

### পদ্ধতি B: MetalLB + NGINX Ingress Controller (IP Pool ব্যবহার করে)
যদি ক্লাস্টারের ভেতরে `type: LoadBalancer` সার্ভিসকে প্রাইভেট/পাবলিক IP Pool থেকে আইপি দিতে চান:
```bash
# MetalLB ইনস্টল
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.10/manifests/namespace.yaml
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.10/manifests/metallb.yaml

# NGINX Ingress Controller ইনস্টল
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
kubectl -n ingress-nginx get svc
```

---

## ৫. Laravel App + HPA (Auto Scaling) ডিপ্লয়মেন্ট

লোড বাড়লে অটোমেটিক Pod বাড়ানোর জন্য `resources.requests/limits` এবং `HorizontalPodAutoscaler (HPA)` ব্যবহার করা হয়:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: laravel-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: laravel
  template:
    metadata:
      labels:
        app: laravel
    spec:
      containers:
      - name: laravel
        image: your_dockerhub/laravel_app:latest
        ports:
        - containerPort: 8000
        resources:
          requests:
            cpu: "100m"
            memory: "200Mi"
          limits:
            cpu: "500m"
            memory: "500Mi"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: laravel-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: laravel-app
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
```bash
# ডিপ্লয় ও HPA মনিটর করা
kubectl apply -f laravel-deploy.yaml
kubectl get hpa
kubectl describe hpa laravel-hpa
```

---

## ৬. kubeadm ক্লাস্টারের মূল কমান্ড ও তুলনা (Reference)

যদি K3s-এর বদলে **kubeadm** দিয়ে ক্লাস্টার করেন, তাহলে নিচের কমান্ডগুলো কাজে লাগবে:

* **Master Init:** `sudo kubeadm init --pod-network-cidr=192.168.0.0/16` (এরপর Calico CNI ইনস্টল করতে হয়)।
* **টোকেন হারিয়ে গেলে নতুন Join Command বের করা:**
  ```bash
  kubeadm token list
  kubeadm token create --print-join-command
  ```
* **Worker-কে Master-এ প্রোমোট করা (Control Plane):**
  ```bash
  sudo kubeadm join <MASTER-IP>:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH> --control-plane
  ```
* **TLS সার্টিফিকেট রিনিউ:** `kubeadm certs renew all` (`/etc/kubernetes/pki/`)।

---

## ৭. প্রোডাকশন ফায়ারওয়াল, ব্যাকআপ ও Runbook

### ৭.১ প্রয়োজনীয় ফায়ারওয়াল পোর্ট (UFW)
* **Master Node:** `6443/tcp` (API), `2379:2380/tcp` (etcd), `10250/tcp` (kubelet), `10251/tcp`, `10252/tcp`, `10257/tcp`, `10259/tcp`।
* **Worker Node:** `10250/tcp` (kubelet), `30000:32767/tcp` (NodePort Services)।

### ৭.২ K3s ব্যাকআপ (etcd Snapshot)
```bash
sudo k3s etcd-snapshot save --name snapshot-$(date +%F)
```

### ৭.৩ একটি Worker Node নিরাপদে রিমুভ করা (K3s)
```bash
# ১. Master থেকে নোডটি Drain ও Delete করা
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl delete node worker-1

# ২. ওই Worker নোডে লগইন করে K3s Agent রিমুভ করা
sudo systemctl stop k3s-agent
sudo /usr/local/bin/k3s-killall.sh
sudo rm -rf /etc/rancher /var/lib/rancher
```
