# KIND vs kubeadm vs Minikube vs K3s এবং Metadata, Label ও Selector — ক্লাস নোট (লেসন ৪)

এই গাইডে লেসন ৪-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **KIND**, **kubeadm**, **Minikube** এবং **K3s**-এর মধ্যে পার্থক্য (কখন কোনটি ব্যবহার করবেন ও K3s-এর বিশেষ সুবিধাসমূহ) এবং **Metadata, Label ও Selector** কীভাবে একসাথে কাজ করে তা ASCII ডায়াগ্রামসহ সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `1. Kind vs kubadam vs minikube.md` — KIND, kubeadm ও Minikube-এর তুলনা, ব্যবহারের ক্ষেত্র এবং মনে রাখার শর্টকাট।
* `2. Metadata, label, selector.md` — Deployment ও Service-এর ভেতরে `metadata`, `labels`, `selector` এবং `app`-এর সম্পর্ক।

---

## ২. KIND vs kubeadm vs Minikube vs K3s — তুলনামূলক আলোচনা

Kubernetes ক্লাস্টার তৈরি করার জন্য এই ৪টি টুলের উদ্দেশ্য ও ব্যবহারের ক্ষেত্র আলাদা:

| বৈশিষ্ট্য | KIND (Kubernetes IN Docker) | kubeadm | Minikube | K3s (Lightweight K8s) |
| :--- | :--- | :--- | :--- | :--- |
| **কীভাবে চলে?** | Docker কন্টেইনারকে Node বানিয়ে চলে | আসল সার্ভার বা VM-এ সম্পূর্ণ K8s ইনস্টল করে | ল্যাপটপ/PC-তে VM বা Docker-এ সিঙ্গেল-নোড চালায় | সিঙ্গেল লাইটওয়েট বাইনারি হিসেবে আসল লিনাক্স সার্ভারে চলে |
| **নোড সংখ্যা** | Multi-node (ভার্চুয়াল/ফেক নোড) | Multi-node (রিয়েল ক্লাস্টার) | সাধারণত ১টি নোড (Master + Worker) | ১টি বা Multi-node (রিয়েল ক্লাস্টার) |
| **ওজন / রিসোর্স** | খুবই হালকা, VM লাগে না | ভারী (Production-grade রিসোর্স লাগে) | মাঝারি (VM বা Docker ড্রাইভার লাগে) | অনেক হালকা (~512MB–1GB RAM-এও চলে) |
| **Production-এ ব্যবহার?** | না | হ্যাঁ (Production ও On-Premise) | না | হ্যাঁ (Edge, IoT, VPS ও Production) |
| **মূল ব্যবহার** | CI/CD পাইপলাইন ও দ্রুত টেস্টিং | রিয়েল প্রোডাকশন ক্লাস্টার তৈরি | শেখা ও লোকাল ডেভেলপমেন্ট | প্র্যাকটিস, VPS ও হালকা প্রোডাকশন |

---

### ২.১ সংক্ষিপ্ত পরিচিতি (কোনটি কখন ব্যবহার করবেন?)

1. **KIND (Kubernetes IN Docker):**  
   * Docker-এর ভেতরেই Master ও Worker নোড সিমুলেট করে।
   * কোনো VM লাগে না, কয়েক সেকেন্ডে ক্লাস্টার তৈরি ও ডিলিট করা যায়।
   * **কখন ব্যবহার করবেন:** CI/CD অটোমেটেড টেস্টিং এবং দ্রুত লোকাল টেস্টের জন্য।

2. **kubeadm (Kubernetes Admin Tool):**  
   * `kubeadm init` দিয়ে Control Plane এবং `kubeadm join` দিয়ে Worker Node যুক্ত করে রিয়েল ক্লাস্টার তৈরি করা হয়।
   * **কখন ব্যবহার করবেন:** যখন আপনার কাছে একাধিক সার্ভার/VM আছে এবং পূর্ণাঙ্গ Production-grade ক্লাস্টার দরকার।

3. **Minikube:**  
   * আপনার ল্যাপটপে শেখার জন্য একটি Mini Kubernetes এনভায়রনমেন্ট দেয় (একই নোডে Master ও Worker)।
   * **কখন ব্যবহার করবেন:** একদম নতুন অবস্থায় Kubernetes শেখা ও লোকাল ফিচার টেস্ট করার জন্য।

4. **K3s (Lightweight Kubernetes):**  
   * Rancher-এর তৈরি CNCF-সার্টিফায়েড হালকা Kubernetes, যা পুরোনো ও ভারী ডিপেনডেন্সি বাদ দিয়ে মাত্র একটি বাইনারিতে প্যাক করা।
   * **কখন ব্যবহার করবেন:** কম রিসোর্সের VPS/ল্যাপটপে রিয়েল Kubernetes চালাতে, অথবা Production / Edge সার্ভারে সহজ সেটআপ চাইলে।

---

## ৩. K3s-এর বিশেষ পার্থক্যসমূহ (Minikube ও kubeadm থেকে আলাদা কী?)

আপনি যেহেতু K3s ব্যবহার করছেন, নিচের পার্থক্যগুলো জানা জরুরি:

* **১. `minikube tunnel` ছাড়াই `LoadBalancer` কাজ করে:**  
  Minikube-এ `type: LoadBalancer` সার্ভিস চালালে আলাদা করে `minikube tunnel` চালু রাখতে হয়। কিন্তু K3s-এ বিল্ট-ইন **ServiceLB (Klipper)** থাকায় `LoadBalancer` সরাসরি হোস্ট IP-তে কাজ করে।
* **২. Docker ছাড়াই `containerd` ব্যবহার করে:**  
  KIND বা Minikube (Docker driver) চালাতে Docker ইঞ্জিন লাগে। K3s সরাসরি বিল্ট-ইন **`containerd`** রানটাইম ব্যবহার করে, ফলে RAM ও CPU অনেক কম খরচ হয়।
* **৩. বিল্ট-ইন Ingress (Traefik) ও Storage:**  
  K3s ইনস্টল করলেই সাথে **Traefik Ingress Controller** এবং **Local Path Provisioner** (স্টোরেজের জন্য) অটোমেটিক থাকে; Minikube-এ এগুলো আলাদা `minikube addons enable` দিয়ে চালু করতে হয়।
* **৪. সহজ Multi-Node ও ডাটাবেস:**  
  `kubeadm`-এ জটিল সেটআপ ও ভারী `etcd` লাগে; K3s-এ সিঙ্গেল-নোডে হালকা **SQLite** (এবং Multi-node HA-তে embedded `etcd`) ব্যবহার করা যায় এবং মাত্র একটি টোকেন কমান্ডেই Worker Node যুক্ত করা যায়।
* **৫. Kubeconfig ফাইলের অবস্থান:**  
  K3s তার কনফিগারেশন `/etc/rancher/k3s/k3s.yaml`-এ রাখে (যা `~/.kube/config`-এ কপি করলে `sudo` ছাড়াই `kubectl` চালানো যায়)।

### ৩.১ মনে রাখার সহজ শর্টকাট (Memory Tricks)
```text
KIND     = Kubernetes IN Docker (টেস্টিং ও CI/CD)
kubeadm  = Kubernetes Admin Tool (ভারী, রিয়েল প্রোডাকশন ক্লাস্টার)
Minikube = Mini Kubernetes (ল্যাপটপে শেখার জন্য)
K3s      = Lightweight Real Kubernetes (কম রিসোর্সে প্রোডাকশন + প্র্যাকটিস)
```

---

## ৪. Metadata, Label ও Selector-এর সম্পর্ক

Deployment এবং Service কীভাবে `metadata`, `labels`, ও `selector` দিয়ে একে অপরের সাথে সংযুক্ত থাকে, নিচের ডায়াগ্রামটি দেখুন:

```text
+-----------------------------------------------------+
|                DEPLOYMENT                           |
+-----------------------------------------------------+
| metadata:                                           |
|   name: nginx-deployment   <-- Deployment-এর নাম    |
|   labels:                                           |
|     app: nginx             <-- Deployment-এর ট্যাগ  |
|                                                     |
| spec:                                               |
|   replicas: 2                                       |
|   selector:                                         |
|     matchLabels:                                    |
|       app: nginx           <-- কোন Pod-গুলোকে গুনবে |
|                                                     |
|   template:                                         |
|     metadata:                                       |
|       labels:                                       |
|         app: nginx         <-- নতুন Pod-এ এই ট্যাগ  |
+-----------------------------------------------------+
                         │
            তৈরি করে (label: app=nginx)
                         ▼
               +-------------------+
               |      Pod(s)       |
               |  label: app=nginx |
               +-------------------+
                         ▲
         খুঁজে নেয় (selector: app=nginx)
                         │
+-----------------------------------------------------+
|                   SERVICE                           |
+-----------------------------------------------------+
| metadata:                                           |
|   name: nginx-service      <-- Service-এর নাম       |
| spec:                                               |
|   type: LoadBalancer                                |
|   selector:                                         |
|     app: nginx             <-- এই label-যুক্ত Pod-এ |
|   ports:                       ট্রাফিক পাঠাবে       |
|     - port: 80                                      |
|       targetPort: 80                                |
+-----------------------------------------------------+
```

### ৪.১ এক লাইনে মনে রাখার নিয়ম
* **`metadata`** = রিসোর্সের **পরিচয়পত্র** (`name` + `labels` + `namespace`)।
* **`label`** = রিসোর্সের গায়ে লাগানো **ট্যাগ** (`app: nginx`-এর মতো Key-Value)।
* **`selector`** = **ফিল্টার**, যা দিয়ে Deployment বা Service নির্দিষ্ট `label`-ওয়ালা Pod খুঁজে বের করে।
* **`app`** = লেবেলের জন্য ব্যবহৃত একটি প্রচলিত `key` নাম (এটি ফিক্সড কোনো নিয়ম নয়, যেকোনো নাম দেওয়া যায়—শুধু `selector`-এর সাথে মিল থাকলেই হলো)।
