# Kubernetes Cluster Setup Using kubeadm (AWS EC2) — ক্লাস নোট (লেসন ৭)

এই গাইডে লেসন ৭-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **AWS EC2 (Ubuntu)**-তে **kubeadm** ব্যবহার করে ১টি Master Node ও ২টি Worker Node-এর ডিস্ট্রিবিউটেড Kubernetes ক্লাস্টার তৈরি, **Hostname কেন পরিবর্তন করা হয়**, **Container Runtime (`containerd`)**, **Calico CNI**, **Token ম্যানেজমেন্ট**, **Worker-কে Master-এ রূপান্তর** এবং **Troubleshooting** সহজ বাংলায় ধাপে ধাপে সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `kubeadam-My Note.txt` — ক্লাসের মূল নোট (EC2 পোর্ট, Hostname, Swap, `containerd`, `kubeadm init`, Calico ও Worker Join)।
* `2.Complete Note - Kubeadam.md` — পূর্ণাঙ্গ kubeadm ক্লাস্টার গাইড (Security Group, `/etc/hosts`, Dashboard ও Reset কমান্ডসহ)।
* `Class kubadam Installation Guide/2025-08-31T18-15-32.644Z-31stAugust_KubeADM_Installation/` — ক্লাসের লাইভ ইন্সটলেশন স্ক্রিপ্ট (`create-ec2-instances-no-data.sh`, `all-node-with-user-data.sh`) ও কমান্ড লগ।
* `QNA/1. what is the host name ? .md` — Hostname কী এবং Kubernetes-এ কেন পরিবর্তন করা জরুরি তার ব্যাখ্যা।
* `QNA/2. Kubernetes token Details.md` — Join Token রিজেনারেট এবং Worker Node-কে Control Plane (Master)-এ আপগ্রেড করার গাইড।

---

## ২. AWS EC2 রিকোয়ারমেন্ট ও Security Group (Ports)

### ২.১ ইনস্ট্যান্স স্পেসিফিকেশন (Ubuntu 22.04 LTS)
* **Master Node (১টি):** `t2.medium` (ন্যূনতম ২ vCPU, ৪ GB RAM, ২০ GB ডিস্ক)।
* **Worker Node (২টি):** `t2.micro` বা `t2.small` (২০ GB ডিস্ক)।
* সবগুলো ইনস্ট্যান্স একই **VPC ও Subnet**-এ থাকতে হবে।

### ২.২ Security Group-এ যে পোর্টগুলো Allow করতে হবে
| পোর্ট | ব্যবহার (Protocol: TCP) | কোন নোডে |
| :--- | :--- | :--- |
| **`22`** | SSH লগইন | সব নোড |
| **`6443`** | Kubernetes API Server (`kubectl`) | Master নোড |
| **`2379–2380`** | `etcd` সার্ভার-ক্লায়েন্ট কমিউনিকেশন | Master নোড |
| **`10250`** | Kubelet API | সব নোড |
| **`30000–32767`** | `NodePort` সার্ভিস অ্যাক্সেস | Worker নোড |

---

## ৩. ধাপে ধাপে kubeadm সেটআপ (সব নোডে: Master + Workers)

### ৩.১ Hostname পরিবর্তন ও `/etc/hosts` সেটআপ
AWS EC2-তে ডিফল্ট Hostname থাকে `ip-172-31-45-89`-এর মতো, যা দেখে কোনটি Master আর কোনটি Worker তা বোঝা কঠিন। তাই প্রতিটি নোডে অর্থবহ নাম সেট করুন:

```bash
# Master নোডে:
sudo hostnamectl set-hostname master-node
bash

# Worker নোডগুলোতে:
sudo hostnamectl set-hostname worker-node1
sudo hostnamectl set-hostname worker-node2
```
সবগুলো নোডের `/etc/hosts` ফাইলে প্রাইভেট IP ও নাম যুক্ত করুন:
```bash
cat <<EOF | sudo tee -a /etc/hosts
10.0.1.10 master-node
10.0.1.11 worker-node1
10.0.1.12 worker-node2
EOF
```

---

### ৩.২ Swap বন্ধ করা ও Kernel Networking কনফিগারেশন
**Swap (Virtual RAM)** চালু থাকলে Kubernetes-এর মেমোরি শিডিউলিং ও পারফরম্যান্স অনিশ্চিত হয়ে পড়ে, তাই Swap স্থায়ীভাবে বন্ধ করতে হয়:

```bash
# Swap বন্ধ করা (তাৎক্ষণিক ও স্থায়ীভাবে)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Kernel মডিউল লোড ও স্থায়ী করা
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# নেটওয়ার্কিং sysctl নিয়ম সেট করা (iptables ও ip_forward)
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

---

### ৩.৩ Container Runtime (`containerd`) ইনস্টল ও কনফিগার
Kubernetes কন্টেইনার চালানোর জন্য **Container Runtime (CRT)** হিসেবে `containerd` ব্যবহার করে:

```bash
sudo apt update
sudo apt install -y containerd

# ডিফল্ট কনফিগারেশন তৈরি
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Kubernetes-এর জন্য SystemdCgroup চালু করা (খুবই জরুরি)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd --no-pager -l
```

---

### ৩.৪ `kubelet`, `kubeadm` ও `kubectl` ইনস্টল (সব নোডে)
```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p /etc/apt/keyrings

# Kubernetes APT রিপোজিটরি (v1.30) যুক্ত করা
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl

# যাতে ভুলবশত অটো-আপগ্রেড না হয় সেজন্য hold করা
sudo apt-mark hold kubelet kubeadm kubectl
```

---

## ৪. Master Node ইনিশিয়ালাইজ ও Calico CNI ইনস্টল (শুধু Master-এ)

### ৪.১ `kubeadm init` চালানো
```bash
sudo kubeadm init \
  --apiserver-advertise-address=<MASTER_PRIVATE_IP> \
  --pod-network-cidr=192.168.0.0/16 \
  --ignore-preflight-errors=NumCPU,Mem
```
*(এটি সফল হলে আউটপুটে `kubeadm join ...` কমান্ডটি দেবে—সেটি অবশ্যই সেভ করে রাখবেন।)*

### ৪.২ সাধারণ ইউজারের জন্য `kubectl` সেটআপ
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### ৪.৩ Calico Network Add-on ইনস্টল
Pod-গুলোর নিজেদের মধ্যে যোগাযোগের জন্য CNI প্লাগইন (Calico) ইনস্টল করুন:
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml

# নোড Ready হয়েছে কিনা দেখা
kubectl get nodes
```

---

## ৫. Worker Node যুক্ত করা ও Token ম্যানেজমেন্ট

### ৫.১ Worker Node-এ Join কমান্ড চালানো
Master থেকে পাওয়া join কমান্ডটি প্রতিটি Worker নোডে `sudo` দিয়ে চালান:
```bash
sudo kubeadm join <MASTER_PRIVATE_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

### ৫.২ Token হারিয়ে গেলে বা মেয়াদ (২৪ ঘণ্টা) শেষ হলে
Master নোডে নিচের কমান্ড চালিয়ে নতুন Join Command তৈরি করুন:
```bash
# বিদ্যমান টোকেন দেখা
kubeadm token list

# নতুন টোকেনসহ পুরো join কমান্ড প্রিন্ট করা
kubeadm token create --print-join-command

# নির্দিষ্ট মেয়াদের টোকেন তৈরি (যেমন: ২ ঘণ্টা বা ১ সপ্তাহ)
kubeadm token create --ttl 2h --print-join-command
kubeadm token create --ttl 168h --print-join-command
```

### ৫.৩ Worker Node-কে Master (Control Plane)-এ রূপান্তর
কোনো Worker নোডকে অতিরিক্ত Master বানাতে চাইলে:
```bash
# ১. বিদ্যমান Master থেকে ওই Worker নোডটি Drain করা
kubectl drain worker-node1 --ignore-daemonsets --delete-emptydir-data

# ২. Master থেকে Certificate Key ও Control-Plane Join Command নেওয়া
kubeadm init phase upload-certs --upload-certs
kubeadm token create --print-join-command --certificate-key <CERT_KEY>

# ৩. Worker নোডে গিয়ে --control-plane ফ্ল্যাগসহ Join কমান্ড চালানো
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --control-plane --certificate-key <CERT_KEY>
```

---

## ৬. টেস্ট অ্যাপ্লিকেশন ডিপ্লয় ও যাচাই (Verification)

```bash
# সব নোড Ready আছে কিনা দেখা
kubectl get nodes -o wide

# টেস্ট Nginx Deployment ও NodePort Service তৈরি
kubectl create deployment nginx --image=nginx --replicas=3
kubectl expose deployment nginx --port=80 --type=NodePort

# Service-এর NodePort দেখা
kubectl get svc nginx
```
ব্রাউজারে ভিজিট করুন: `http://<WORKER_PUBLIC_IP>:<NODEPORT>`

---

## ৭. Troubleshooting ও Node Reset

কোনো নোডে সেটআপ ভুল হলে পুরোপুরি রিসেট করে নতুন করে শুরু করার কমান্ড:

```bash
# নোড রিসেট করা
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d /etc/kubernetes/ $HOME/.kube
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X

# সার্ভিস ও লগ চেক করা
sudo systemctl status kubelet containerd
sudo journalctl -u kubelet -f
kubectl get events --sort-by='.metadata.creationTimestamp'
```
