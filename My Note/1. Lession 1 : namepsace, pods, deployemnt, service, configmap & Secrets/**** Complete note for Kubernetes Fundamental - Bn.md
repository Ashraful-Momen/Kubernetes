# Kubernetes (Architecture & Namespace) — ক্লাস নোট (লেসন ১)

এই গাইডে লেসন ১-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **Kubernetes-এর মূল আর্কিটেকচার** (Control Plane, Worker Node, Pod, Service) এবং **Namespace**-এর ধারণা ও প্রতিদিনের কাজের জন্য সম্পূর্ণ কমান্ড চিটশিট সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `readme.md` — Kubernetes সিস্টেম আর্কিটেকচার (ASCII ডায়াগ্রামসহ Control Plane, Worker Node এবং Service-এর সংক্ষিপ্ত ব্যাখ্যা)।
* `1. Namespace/0. class note.md` — ক্লাস নোট (`minikube start`, `kubectl get nodes`, Namespace-এর ধারণা ও `ostad` namespace তৈরি)।
* `1. Namespace/1. namesapce command cheatsheet.md` — Namespace ম্যানেজ করার জন্য সম্পূর্ণ কমান্ড চিটশিট।

---

## ২. Kubernetes সিস্টেম আর্কিটেকচার

```
                 ┌──────────────────────────────────────┐
                 │          CONTROL PLANE               │
                 │  (Brain / Management Layer)          │
                 │--------------------------------------│
                 │  • API Server (kube-apiserver)  ◄── kubectl / CI/CD
                 │  • Scheduler                    ──► কোন Node-এ Pod চলবে তা ঠিক করে
                 │  • Controller Manager           ──► Replicas ও Auto-healing দেখে
                 │  • etcd (Key-Value Store)       ──► ক্লাস্টারের সব ডেটা সংরক্ষণ করে
                 └──────────────────┬───────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│   WORKER NODE 1  │       │   WORKER NODE 2  │       │   WORKER NODE 3  │
│──────────────────│       │──────────────────│       │──────────────────│
│ kubelet          │       │ kubelet          │       │ kubelet          │
│ kube-proxy       │       │ kube-proxy       │       │ kube-proxy       │
│  [Pod 1] [Pod 2] │       │  [Pod 3] [Pod 4] │       │  [Pod 5] [Pod 6] │
└──────────────────┘       └──────────────────┘       └──────────────────┘
```

### ২.১ Control Plane (মস্তিষ্ক / Brain)
সম্পূর্ণ ক্লাস্টারকে পরিচালনা ও নিয়ন্ত্রণ করে:

| কম্পোনেন্ট | কাজ |
| :--- | :--- |
| **API Server** | `kubectl` এবং ক্লাস্টারের ভেতরের সব যোগাযোগের মূল প্রবেশদ্বার (Entry Point)। |
| **etcd** | ক্লাস্টারের সম্পূর্ণ স্টেট ও ডেটা (Pod, Node, ConfigMap, Secret) সংরক্ষণ করে। |
| **Scheduler** | নতুন কোনো Pod তৈরি হলে সেটি কোন Worker Node-এ চলবে তা ঠিক করে। |
| **Controller Manager** | রিসোর্সগুলোর অবস্থা পর্যবেক্ষণ করে এবং কাঙ্ক্ষিত অবস্থা (যেমন auto-heal, scaling) বজায় রাখে। |

### ২.২ Worker Nodes (কর্মী / Muscles)
এখানেই মূল অ্যাপ্লিকেশনগুলো (Pods) রান হয়:

| কম্পোনেন্ট | কাজ |
| :--- | :--- |
| **kubelet** | প্রতিটি Node-এ থাকা এজেন্ট, যা API Server-এর নির্দেশে কন্টেইনার চালু ও মনিটর করে। |
| **kube-proxy** | Node-এর নেটওয়ার্কিং এবং সার্ভিস লোড-ব্যালেন্সিংয়ের কাজ করে। |
| **Pods** | Kubernetes-এর সবচেয়ে ছোট ডিপ্লয়েবল ইউনিট—এর ভেতরে এক বা একাধিক কন্টেইনার থাকে। |

### ২.৩ Services ও Ingress (এক নজরে)
* **ClusterIP** → শুধু ক্লাস্টারের ভেতরের যোগাযোগের জন্য (ডিফল্ট, বাইরে থেকে এক্সেস করা যায় না)।
* **NodePort** → `<NodeIP>:<Port>` ব্যবহার করে নোড লেভেলে এক্সেস করা যায়।
* **LoadBalancer** → ক্লাস্টারের বাইরে এক্সটার্নাল আইপি দিয়ে পাবলিকলি সার্ভিস এক্সপোজ করে।
* **Ingress** → অ্যাডভান্সড HTTP/HTTPS রাউটিং (অনেকটা রিভার্স প্রক্সির মতো কাজ করে)।

> **এক লাইনে সারসংক্ষেপ:**  
> **Control Plane** অবস্থা ম্যানেজ করে → **Worker Nodes** ওয়ার্কলোড চালায় → **Pods** কন্টেইনার ধরে রাখে → **Services** সবকিছুকে কানেক্ট করে।

---

## ৩. ক্লাস্টার শুরু ও Node যাচাই

```bash
# Minikube শুরু করা (K3s ব্যবহার করলে এটি লাগবে না)
minikube start

# ক্লাস্টারের সব Master (Control Plane) ও Worker Node দেখা
kubectl get nodes
```

---

## ৪. Namespace কী এবং কেন ব্যবহার করা হয়?

একটি বড় ক্লাস্টারে একাধিক প্রজেক্ট বা এনভায়রনমেন্ট (`dev`, `staging`, `prod`) আলাদা রাখার জন্য **Namespace** ব্যবহার করা হয়। এটি অনেকটা আলাদা ফোল্ডারের মতো কাজ করে।

* **Docker Stack-এর সাথে তুলনা:** যেমন `docker-stack.yml`-এ একটি `laravel-service`-এর ভেতরে `nginx`, `mysql`, `node`, `phpmyadmin` ইত্যাদি একসাথে থাকে—ঠিক তেমনি Kubernetes-এ একটি Namespace-এর ভেতরে একটি প্রজেক্টের সব রিসোর্স (`Pod`, `Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`) সাজানো থাকে।

### ৪.১ Namespace-এর ভেতরের মূল রিসোর্সসমূহ (এক নজরে)
* **Pod:** কন্টেইনার চালানোর সবচেয়ে ছোট ইউনিট।
* **Deployment:** Pod-এর একাধিক কপি (Replicas) ও অটো-রিকভারি ম্যানেজ করে।
* **Service:** Pod-গুলোতে স্থায়ী নেটওয়ার্ক এক্সেস ও ট্রাফিক পাঠায়।
* **ConfigMap:** অ্যাপ্লিকেশনের সাধারণ কনফিগারেশন ডেটা (যেমন URL, Port, Env) সংরক্ষণ করে।
* **Secret:** সংবেদনশীল তথ্য (যেমন Password, API Key, Token) এনকোডেড অবস্থায় রাখে।

---

## ৫. Namespace কমান্ড চিটশিট

### ৫.১ বেসিক Namespace কমান্ড
```bash
# সব Namespace-এর তালিকা দেখা
kubectl get namespaces
# অথবা সংক্ষেপে:
kubectl get ns

# নতুন Namespace তৈরি করা (যেমন: ostad)
kubectl create namespace ostad
# অথবা সংক্ষেপে:
kubectl create ns ostad

# Namespace-এর বিস্তারিত তথ্য দেখা
kubectl describe namespace ostad

# Namespace ডিলিট করা (ভেতরের সব রিসোর্সসহ ডিলিট হয়ে যাবে)
kubectl delete namespace ostad
```

### ৫.২ নির্দিষ্ট Namespace-এ কাজ করা
```bash
# একটি কমান্ডের জন্য Namespace ব্যবহার করা
kubectl get pods -n <namespace>
kubectl get svc -n <namespace>       # svc = Service
kubectl get deploy -n <namespace>    # deploy = Deployment

# একটি Namespace-কে ডিফল্ট হিসেবে সেট করা (বারবার -n লিখতে হবে না)
kubectl config set-context --current --namespace=<namespace>

# বর্তমানে কোন Namespace ডিফল্ট আছে তা দেখা
kubectl config view --minify | grep namespace:
```

### ৫.৩ Namespace-এ রিসোর্স তৈরি ও Apply করা
```bash
# YAML ফাইল নির্দিষ্ট Namespace-এ apply করা
kubectl apply -f <file.yaml> -n <namespace>

# কমান্ড দিয়ে সরাসরি Deployment তৈরি করা
kubectl create deployment myapp --image=nginx -n <namespace>
```

**YAML ফাইলের ভেতরে Namespace উল্লেখ করার নিয়ম:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  namespace: dev
```

### ৫.৪ সব Namespace-এর রিসোর্স একসাথে দেখা (`-A`)
```bash
# সব Namespace-এর Pod দেখা
kubectl get pods --all-namespaces
# অথবা সংক্ষেপে:
kubectl get pods -A

# সব Namespace-এর শুধুমাত্র Running অবস্থায় থাকা Pod দেখা
kubectl get pods -A --field-selector=status.phase=Running

# সব Namespace-এর Service, Deployment ও Events দেখা
kubectl get svc -A
kubectl get deploy -A
kubectl get events -A
```

### ৫.৫ ফিল্টারিং ও ক্লিনআপ (Cleanup)
```bash
# একটি Namespace-এর সব ধরনের রিসোর্স একসাথে দেখা
kubectl get all -n <namespace>

# একটি Namespace-এর সব রিসোর্স একসাথে ডিলিট করা
kubectl delete all --all -n <namespace>
```

### ৫.৬ দ্রুত Namespace পরিবর্তন (`kubens` — ঐচ্ছিক টুল)
```bash
# ইনস্টল করা
sudo snap install kubectx --classic

# সব Namespace দেখা ও সুইচ করা
kubens
kubens <namespace>
```

### ৫.৭ অতিরিক্ত দরকারি কমান্ড
```bash
# নির্দিষ্ট কোনো Pod কোন Namespace-এ আছে তা খুঁজে বের করা
kubectl get pod <pod-name> -A

# Namespace-এর Resource Quota ও Limit Range দেখা
kubectl get resourcequota -n <namespace>
kubectl get limitrange -n <namespace>
```
