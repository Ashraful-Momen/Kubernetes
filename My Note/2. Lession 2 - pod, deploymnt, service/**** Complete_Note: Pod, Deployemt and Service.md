# Kubernetes (Pod, Deployment & Service) — ক্লাস নোট

এই গাইডে লেসন ২-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **Pod**, **Deployment**, **ReplicaSet** এবং **Service** তৈরির প্রতিটি ধাপ, YAML ফাইলের লাইন-বাই-লাইন ব্যাখ্যা, **Minikube** বনাম **K3s**-এ রান করার নিয়ম এবং ব্রাউজারে এক্সেস করার পদ্ধতি সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Prerequisites & Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `create_pods.yml` — একটি একক Nginx Pod (`nginx-pod`) তৈরির কনফিগারেশন।
* `create_deployment.yml` — ৩টি রেপ্লিকাসহ Nginx Deployment (`nginx-deployment`) তৈরির কনফিগারেশন।
* `create_service.yml` — Deployment-এর Pod-গুলোতে ট্রাফিক পাঠানোর জন্য `LoadBalancer` Service (`nginx-service`, `namespace: ostad`, `port: 8088`)।
* `code_pratise - k3s/create_pods.yml` — K3s-এ প্র্যাকটিসের জন্য Pod কনফিগারেশন।

> **নোট:** যেকোনো রিসোর্স আলাদা namespace-এ (যেমন `ostad` বা `1000fix`) চালাতে চাইলে আগে namespace-টি তৈরি করে নিতে হবে:
>
> ```bash
> kubectl create namespace ostad
> # অথবা K3s প্র্যাকটিসের জন্য:
> kubectl create namespace 1000fix
> ```

---

## ২. ক্লাস্টার শুরু করা (Minikube / K3s)

### ২.১ Minikube ব্যবহার করলে

```bash
minikube start
kubectl config current-context
```

### ২.২ K3s ব্যবহার করলে

K3s সার্ভার ইনস্টল ও কনফিগার করা থাকলে সরাসরি `kubectl` কমান্ড কাজ করে—আলাদা করে `minikube start` বা `minikube tunnel` চালানোর প্রয়োজন হয় না।

---

## ৩. Pod তৈরি করা (`create_pods.yml`)

একটি কন্টেইনার চালানোর সবচেয়ে ছোট ইউনিট হলো **Pod**।

### ৩.১ YAML কনফিগারেশন (`create_pods.yml`)

```yaml
apiVersion: v1            # Pod রিসোর্সের জন্য Kubernetes API ভার্সন
kind: Pod                 # রিসোর্সের ধরন (Pod)
metadata:                 # রিসোর্স সম্পর্কে সাধারণ তথ্য
  name: nginx-pod         # Pod-এর নাম (একই namespace-এ ইউনিক হতে হবে)
  labels:                 # Pod-কে চেনার জন্য ট্যাগ (Key-Value)
    app: nginx            # Service এই label ব্যবহার করে Pod-এ ট্রাফিক পাঠাবে
spec:                     # Pod-এর ভেতরের মূল স্পেসিফিকেশন
  containers:
  - name: nginx-container # Pod-এর ভেতরের কন্টেইনারের নাম
    image: nginx:latest   # Docker Hub বা লোকাল থেকে nginx ইমেজ টানবে
    ports:
    - containerPort: 80   # কন্টেইনারটি ভেতরে পোর্ট 80-তে চলবে
```

> **নোট:** `app` কোনো ফিক্সড কীওয়ার্ড নয়, এটি শুধু একটি প্রচলিত নাম (convention)। আপনি চাইলে `project: myweb`-ও লিখতে পারেন—শুধু `Service`-এর `selector`-এর সাথে মিল থাকলেই হবে।

### ৩.২ Pod রান ও যাচাই (Verification)

```bash
# default namespace-এ Pod তৈরি করা
kubectl apply -f create_pods.yml

# নির্দিষ্ট namespace ('ostad' বা '1000fix')-এ Pod তৈরি করা
kubectl apply -f create_pods.yml -n ostad

# Pod-এর অবস্থা দেখা
kubectl get pods
kubectl get pods -n ostad
```

### ৩.৩ ব্রাউজারে Pod দেখা (`port-forward`)

লোকাল ব্রাউজারে Pod টেস্ট করার জন্য:

```bash
# default namespace-এর জন্য
kubectl port-forward pod/nginx-pod 8080:80

# নির্দিষ্ট namespace-এ থাকলে (-n অবশ্যই দিতে হবে)
kubectl port-forward pod/nginx-pod 8080:80 -n ostad
```

ব্রাউজারে ভিজিট করুন: `http://localhost:8080/`

> **টিপস:** যদি `address already in use` দেখায় (অর্থাৎ `8080` পোর্ট অন্য কোনো প্রোগ্রাম ব্যবহার করছে), তাহলে পোর্ট পরিবর্তন করে `8081:80` ব্যবহার করুন এবং `http://localhost:8081/` ভিজিট করুন।

---

## ৪. Deployment তৈরি করা (`create_deployment.yml`)

শুধু Pod তৈরি করলে কোনো কারণে Pod ক্র্যাশ করলে তা আর অটোমেটিক তৈরি হয় না এবং ম্যানুয়ালি `port-forward` করাও ঝামেলার। তাই একাধিক কপি (**replicas**) ও অটো-রিকভারির জন্য **Deployment** ব্যবহার করা হয়।

### ৪.১ YAML কনফিগারেশন (`create_deployment.yml`)

```yaml
apiVersion: apps/v1                  # Deployment ও ReplicaSet-এর জন্য স্থায়ী API ভার্সন
kind: Deployment                     # রিসোর্সের ধরন = Deployment

metadata:
  name: nginx-deployment             # Deployment-এর নাম
  labels:
    app: nginx                       # Deployment-টিকে শনাক্ত করার label

spec:
  replicas: 3                        # সবসময় ৩টি Pod কপি চালু রাখবে

  selector:                          # ক্লাস্টারের কোন Pod-গুলোকে এই Deployment পাহারা দেবে
    matchLabels:
      app: nginx                     # নিচের template.metadata.labels-এর সাথে হুবহু মিলতে হবে

  template:                          # নতুন Pod তৈরির ছাঁচ (Blueprint)
    metadata:
      labels:
        app: nginx                   # নতুন তৈরি হওয়া প্রতিটি Pod-এ এই label যোগ হবে
    spec:
      containers:
        - name: nginx-container      # কন্টেইনারের নাম
          image: nginx:latest        # Docker ইমেজ
          ports:
            - containerPort: 80      # কন্টেইনার পোর্ট 80
```

### ৪.২ Deployment সম্পর্কে গুরুত্বপূর্ণ কনসেপ্ট (FAQ)

* **`create_pods.yml` কি আগে বানাতে হয়?****না।** Deployment নিজেই তার ভেতরের `spec.template` থেকে নতুন Pod তৈরি করে। আলাদা `create_pods.yml` ছাড়াই সরাসরি `create_deployment.yml` চালানো যায়।
* **`selector` এবং `template` দুটোই কেন লাগে?**
  * `template` = নতুন Pod **তৈরি করার ছাঁচ**।
  * `selector` = ক্লাস্টারের `app: nginx` লেবেলওয়ালা Pod-গুলোকে **খুঁজে বের করে গুনে রাখার ফিল্টার** (যাতে ৩টার কম হলে Deployment `template` দেখে নতুন Pod বানাতে পারে)।
* **`spec:`-এর ভেতরে `replicas`, `selector`, `template` কি আগে-পরে লেখা যায়?**
  **হ্যাঁ।** YAML-এ এগুলো Key-Value প্রপার্টি, তাই অর্ডার ফিক্সড নয়। শুধু সবার **indentation (স্পেস)** একই লেভেলে রাখতে হবে।
* **`Deployment` এবং `Service`-এর `selector` কি একইভাবে লেখা যায়?**
  **না।** দুটোর YAML স্কিমা আলাদা:
  * **`Deployment` (`apps/v1`)**-এ `selector`-এর ভেতরে **`matchLabels:`** (বা `matchExpressions:`) লিখতেই হবে—সরাসরি `app: nginx` লিখলে এরর দেবে।
  * **`Service` (`v1`)**-এ সরাসরি **`app: nginx`** লিখতে হবে—এখানে `matchLabels:` লেখা যাবে না।

### ৪.৩ Deployment রান ও যাচাই (Verification)

```bash
# 'ostad' namespace-এ Deployment তৈরি করা
kubectl apply -f create_deployment.yml -n ostad

# Deployment, Pod এবং ReplicaSet (rs) চেক করা
kubectl get deployment -n ostad
kubectl get pods -n ostad
kubectl get rs -n ostad

# Deployment-এ port-forward করা (টেস্টিংয়ের জন্য)
kubectl port-forward deployment/nginx-deployment 8080:80 -n ostad
```

---

## ৫. Service তৈরি করা (`create_service.yml`)

ম্যানুয়ালি `port-forward` না চালিয়ে স্থায়ীভাবে ও লোড-ব্যালেন্সিংসহ Deployment-এর Pod-গুলোতে ট্রাফিক পাঠাতে **Service** ব্যবহার করা হয়।

### ৫.১ YAML কনফিগারেশন (`create_service.yml`)

```yaml
apiVersion: v1                   # Service রিসোর্সের API ভার্সন
kind: Service                    # রিসোর্সের ধরন = Service
metadata:
  name: nginx-service            # Service-এর নাম
  namespace: ostad               # হার্ডকোড করা namespace (তৈরি করা না থাকলে এরর দেবে)
  labels:
    app: nginx                   # Service-এর নিজের label

spec:
  type: LoadBalancer             # বাইরে থেকে এক্সেস করার জন্য LoadBalancer টাইপ
  selector:                      # কোন Pod-গুলোতে ট্রাফিক পাঠাবে
    app: nginx                   # Pod / Deployment template-এর label-এর সাথে মিলতে হবে
  ports:
    - protocol: TCP              # প্রোটোকল (TCP/UDP)
      port: 8088                 # Service-এর পোর্ট (ক্লাস নোটে 8080, ফাইলে 8088 ব্যবহার করা হয়েছে)
      targetPort: 80             # Pod/কন্টেইনারের ভেতরের পোর্ট যেখানে ট্রাফিক যাবে
```

### ৫.২ Service-এর ৩টি ধরন (Service Types)

* **`ClusterIP`** *(ডিফল্ট)*: শুধু ক্লাস্টারের ভেতরের রিসোর্সগুলোর জন্য; বাইরে থেকে এক্সেস করা যায় না।
* **`NodePort`**: `<NodeIP>:<nodePort>` দিয়ে লোকাল বা নোডের আইপি থেকে এক্সেস করা যায়।
* **`LoadBalancer`**: ক্লাস্টারের বাইরে এক্সটার্নাল আইপি দিয়ে পাবলিকলি এক্সেস করার জন্য।

#### ASCII ডায়াগ্রামসহ বিস্তারিত ব্যাখ্যা:

1. **`ClusterIP`** *(ঘরের ভেতরের ইন্টারকম — শুধু ভেতরের Pod-গুলোর জন্য)*:
   ```text
   [ Internet / Browser ] ──X (অ্যাক্সেস করা যাবে না)

   ┌───────────────── Kubernetes Cluster ─────────────────────┐
   │                                                          │
   │  [ Backend Pod ] ──► [ ClusterIP Service ] ──► [ DB Pod ]│
   │                       (10.96.0.15:5432)                  │
   └──────────────────────────────────────────────────────────┘
   ```
   * **কখন ব্যবহার করবেন:** Database (`MySQL`, `PostgreSQL`, `Redis`), `RabbitMQ` বা `Ollama`-র মতো সার্ভিস, যেগুলো শুধু ব্যাকএন্ড অ্যাপ ব্যবহার করবে।

2. **`NodePort`** *(বাড়ির গেটের নির্দিষ্ট জানালা/পোর্ট — `30000–32767`)*:
   ```text
   [ User / Browser ]
           │
           │  http://<Node-IP>:30080
           ▼
   ┌───────────────── Kubernetes Cluster ─────────────────┐
   │  [ Node (Server) :30080 ]                            │
   │           │                                          │
   │           ▼                                          │
   │  [ NodePort Service (:80) ] ──► [ Nginx Pods (:80) ] │
   └──────────────────────────────────────────────────────┘
   ```
   * **কখন ব্যবহার করবেন:** লোকাল টেস্টিংয়ের জন্য, অথবা সামনে External NGINX Load Balancer বসিয়ে ট্রাফিক `30080` পোর্টে পাঠাতে।

3. **`LoadBalancer`** *(মেইন গেট — বাইরের সবার জন্য পাবলিক IP)*:
   ```text
   [ User / Browser ]
           │
           │  http://<EXTERNAL-IP>:80 (বা ডোমেইন)
           ▼
   ┌───────────────── Kubernetes Cluster ─────────────────┐
   │  [ LoadBalancer (External IP: 203.0.113.50) ]        │
   │           │                                          │
   │           ▼                                          │
   │  [ Service (:80) ] ──► [ Pod-1 ] [ Pod-2 ] [ Pod-3 ] │
   └──────────────────────────────────────────────────────┘
   ```
   * **কখন ব্যবহার করবেন:** সরাসরি ইন্টারনেট থেকে অ্যাপ বা ওয়েবসাইট লাইভ করার জন্য *(K3s-এ বিল্ট-ইন ServiceLB থাকায় সরাসরি কাজ করে; Minikube-এ `minikube tunnel` লাগে)*।

### ৫.৩ Service Networking-এর গভীর কনসেপ্ট (৩টি লেয়ার ও পোর্ট ম্যাপিং)

প্রথমে আমরা নিচের কমান্ডটি রান করে Deployment এবং Service একসাথে তৈরি করেছি:

```bash
kubectl apply -f create_deployment.yml -f create_service.yml -n 1000fix
kubectl get all -n 1000fix
```

এরপর Kubernetes আমাদের Service-কে নিচের মতো IP এবং পোর্টগুলো অ্যাসাইন করে দেয়:

```text
NAME                    TYPE           CLUSTER-IP    EXTERNAL-IP    PORT(S)          AGE
service/nginx-service   LoadBalancer   10.43.14.19   172.17.15.24   8081:32539/TCP   6m
```

এই ল্যাবের আসল IP এবং পোর্ট (`172.17.15.24`, `10.43.14.19`, `8081`, `32539`) দিয়ে **ClusterIP**, **NodePort** এবং **LoadBalancer** কীভাবে একসাথে লেয়ার হিসেবে কাজ করে:

#### তিনটি লেয়ার কীভাবে কাজ করে?
1. **স্তর ১ — `ClusterIP` (`10.43.14.19:8081`):** এটি ফাউন্ডেশন। Pod রিস্টার্ট হলে Pod IP বদলে যায়, কিন্তু `ClusterIP` স্থায়ী থাকে। তবে এটি ক্লাস্টারের বাইরে থেকে অ্যাক্সেস করা যায় না।
2. **স্তর ২ — `NodePort` (`32539`):** `ClusterIP`-এর ওপর `30000–32767` রেঞ্জের একটি পোর্ট আপনার Ubuntu নোডের সব ইন্টারফেসে (`localhost` সহ) খুলে দেওয়া হয়।
3. **স্তর ৩ — `LoadBalancer` (`172.17.15.24:8081`):** `NodePort`-এর ওপর একটি `EXTERNAL-IP` (`172.17.15.24`) বসিয়ে দেয়, যাতে স্ট্যান্ডার্ড পোর্টে (`8081`) রিকোয়েস্ট এলে তা `32539` → `10.43.14.19` → Pod `:80`-এ পৌঁছায়।

#### পোর্ট ম্যাপিং (এক নজরে)
| পোর্টের নাম | মান (ল্যাবে) | কোথায় কাজ করে? | কাজ কী? |
| :--- | :--- | :--- | :--- |
| **`port` (Service Port)** | `8081` | `10.43.14.19:8081` ও `172.17.15.24:8081` | সার্ভিস বা External IP-তে যে পোর্টে ইউজার হিট করবে |
| **`nodePort`** | `32539` | `localhost:32539` ও `172.17.15.24:32539` | সরাসরি হোস্ট মেশিন (Ubuntu) থেকে সার্ভিসে ঢোকার পোর্ট |
| **`targetPort`** | `80` | Pod-এর ভেতরে (`10.42.x.x:80`) | কন্টেইনারের ভেতরে আসল অ্যাপ (Nginx) যে পোর্টে চলছে |

#### `http://localhost:32539` কেন কাজ করে, `localhost:8081` কেন করে না?
* `8081:32539/TCP`-তে **`32539`** হলো `NodePort`, যা সরাসরি আপনার Ubuntu-র `localhost` (`127.0.0.1`)-এ ওপেন থাকে—তাই `http://localhost:32539` কাজ করে।
* **`8081`** হলো Service Port, যা শুধু `ClusterIP` (`10.43.14.19:8081`) এবং `External IP` (`172.17.15.24:8081`)-তে কাজ করে, `localhost`-এ নয়।
* **তাহলে `port-forward` কি করতেই হবে?** **না!** `LoadBalancer` বা `NodePort` বানালে আর `port-forward` লাগে না—সরাসরি `http://172.17.15.24:8081` বা `http://localhost:32539` কাজ করে। `port-forward` শুধু তখনই লাগে যখন সার্ভিসটি `ClusterIP` হয় অথবা আপনি নিজের পছন্দমতো লোকাল পোর্টে (`localhost:8081`) টানেল করতে চান।

#### `kubectl apply -f create_deployment.yml -f create_service.yml -n 1000fix` চালালে ভেতরে (Internally) কী ঘটে ও IP কীভাবে অ্যাসাইন হয়?

কমান্ডটি রান করার সাথে সাথে Kubernetes ধাপে ধাপে নিচের কাজগুলো করে:

1. **API Server ও ডেটাবেস:** `kubectl` উভয় YAML ফাইলকে `kube-apiserver`-এ পাঠায়; API Server যাচাই করে ক্লাস্টারের ডেটাবেসে (`etcd` বা K3s-এ SQLite) সংরক্ষণ করে।
2. **Pod তৈরি ও Pod IP অ্যাসাইনমেন্ট (`10.42.x.x`):**
   * **Deployment Controller** একটি `ReplicaSet` বানায়, এবং `ReplicaSet` ৩টি Pod তৈরি করে।
   * **Scheduler** প্রতিটি Pod-কে Node-এ পাঠায়, আর **kubelet** (`containerd` দিয়ে) Nginx কন্টেইনার চালু করে।
   * **CNI নেটওয়ার্ক প্লাগইন** (K3s-এ Flannel বা Cilium) ক্লাস্টারের Pod CIDR (`10.42.0.0/16`) থেকে প্রতিটি Pod-কে আলাদা IP (`10.42.0.11`, `.12`, `.13`) দেয়।
3. **`ClusterIP` অ্যাসাইনমেন্ট (`10.43.14.19`):**
   * `kube-apiserver` ক্লাস্টারের Service CIDR (`10.43.0.0/16`) থেকে একটি স্থায়ী ভার্চুয়াল `ClusterIP` (`10.43.14.19`) বরাদ্দ করে।
   * **EndpointSlice Controller** `app: nginx` লেবেলওয়ালা ৩টি Pod-এর IP খুঁজে বের করে Service-এর `Endpoints`-এ যুক্ত করে, এবং `kube-proxy` (বা Cilium eBPF) নোডে লোড-ব্যালেন্সিং রুল সেট করে।
4. **`NodePort` অ্যাসাইনমেন্ট (`32539`):**
   * `type: LoadBalancer` হওয়ায় `kube-apiserver` `30000–32767` রেঞ্জ থেকে একটি ফাঁকা `NodePort` (`32539`) বরাদ্দ করে এবং `kube-proxy` নোডের সব ইন্টারফেসে (`localhost` সহ) পোর্টটি খুলে দেয়।
5. **`LoadBalancer` External IP অ্যাসাইনমেন্ট (`172.17.15.24`):**
   * **K3s-এ:** বিল্ট-ইন **ServiceLB (`svclb`)** কন্ট্রোলার একটি `svclb-nginx-service-...` Pod চালু করে, যা আপনার হোস্ট নোডের আসল নেটওয়ার্ক IP (`172.17.15.24`)-কেই `EXTERNAL-IP` হিসেবে অ্যাসাইন করে এবং পোর্ট `8081`-এ আসা ট্রাফিককে ভেতরের `NodePort` / `ClusterIP`-তে পাঠায়।
   * **ক্লাউডে (AWS/GCP):** ক্লাউড কন্ট্রোলার ম্যানেজার স্বয়ংক্রিয়ভাবে একটি পাবলিক ক্লাউড Load Balancer তৈরি করে তার IP-টি `EXTERNAL-IP`-তে বসিয়ে দেয়।

#### সম্পূর্ণ ট্রাফিক ফ্লো (ASCII ডায়াগ্রাম)

```text
                       [ বাইরের ইউজার / আপনার ব্রাউজার ]
                                      │
          ┌───────────────────────────┴───────────────────────────┐
          │ (পদ্ধতি A: LoadBalancer IP দিয়ে)                        │ (পদ্ধতি B: NodePort দিয়ে)
          ▼                                                       ▼
  http://172.17.15.24:8081                            http://localhost:32539
  (External IP + Service Port)                        (Node IP + NodePort)
          │                                                       │
┌─────────┼───────────────────────────────────────────────────────┼─────────┐
│         ▼                 K3s CLUSTER (Ubuntu Node)             ▼         │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  3. LoadBalancer Layer (K3s ServiceLB / svclb)                      │  │
│  │     • ক্লাউডে AWS/GCP LB দেয়, আর K3s-এ পিসির IP (172.17.15.24) দেয়   │  │
│  │     • পোর্ট 8081-এর রিকোয়েস্ট ধরে ভেতরের NodePort (32539)-এ পাঠায়      │  │
│  └──────────────────────────────────┬──────────────────────────────────┘  │
│                                     │                                     │
│                                     ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  2. NodePort Layer (Port: 32539 | Range: 30000 - 32767)             │  │
│  │     • প্রতিটি Worker/Master নোডের সব ইন্টারফেসে এই পোর্ট ওপেন থাকে    │  │
│  │     • ট্রাফিক ধরে ভেতরের ClusterIP সার্ভিসে ফরওয়ার্ড করে             │  │
│  └──────────────────────────────────┬──────────────────────────────────┘  │
│                                     │                                     │
│                                     ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  1. ClusterIP Layer (Service: nginx-service | IP: 10.43.14.19:8081) │  │
│  │     • এটি ক্লাস্টারের ভেতরের স্থায়ী ভার্চুয়াল IP (বাইরে থেকে অদৃশ্য)   │  │
│  │     • ভেতরের ৩টি Pod-এ লোড-ব্যালেন্সিং করে                           │  │
│  └──────────┬───────────────────────┬───────────────────────┬──────────┘  │
│             │ (targetPort: 80)      │ (targetPort: 80)      │             │
│             ▼                       ▼                       ▼             │
│     ┌───────────────┐       ┌───────────────┐       ┌───────────────┐     │
│     │     Pod 1     │       │     Pod 2     │       │     Pod 3     │     │
│     │ (10.42.0.11)  │       │ (10.42.0.12)  │       │ (10.42.0.13)  │     │
│     │  Nginx : 80   │       │  Nginx : 80   │       │  Nginx : 80   │     │
│     └───────────────┘       └───────────────┘       └───────────────┘     │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## ৬. Service চালু ও ব্রাউজারে এক্সেস করা

### ৬.১ Minikube-এ `LoadBalancer` চালালে (`minikube tunnel`)

Minikube-এ `type: LoadBalancer`-কে এক্সটার্নাল আইপি দিতে আলাদা টার্মিনালে `minikube tunnel` চালু রাখতে হয় (**`sudo` ছাড়া** চালাবেন):

```bash
minikube tunnel
```

এরপর নতুন টার্মিনালে সার্ভিস apply ও ভেরিফাই করুন:

```bash
# Service তৈরি করা
kubectl apply -f create_service.yml -n ostad

# Service-এর IP ও Port দেখা
kubectl get svc nginx-service -n ostad -o wide

# সরাসরি ব্রাউজারে ওপেন করা
minikube service nginx-service -n ostad
```

### ৬.২ K3s-এ `LoadBalancer` চালালে

K3s-এ বিল্ট-ইন **ServiceLB** থাকায় `minikube tunnel` লাগে না। সরাসরি `kubectl apply -f create_service.yml` দিলেই `EXTERNAL-IP` পাওয়া যায়।
*(খেয়াল রাখবেন, `create_service.yml`-এ `namespace: ostad` হার্ডকোড করা আছে—অন্য namespace-এ চালাতে চাইলে ফাইল থেকে ওই লাইনটি পরিবর্তন বা ডিলিট করে `-n <namespace>` দিয়ে চালাতে হবে।)*

---

## ৭. রিসোর্স চেক ও ডিলিট (Cleanup)

```bash
# একটি namespace-এর সব রিসোর্স (Pod, Deployment, ReplicaSet, Service) একসাথে দেখা
kubectl get all -n ostad

# Service ডিলিট করা
kubectl delete svc nginx-service -n ostad

# Deployment ও Pod ডিলিট করা
kubectl delete -f create_deployment.yml -n ostad
kubectl delete -f create_pods.yml -n ostad
```


---

## ৮. Pod Management All Commands (CRUD)

```bash
# ==========================================
# ১. Pod তৈরি করা (Create)
# ==========================================
# default namespace-এ YAML ফাইল থেকে Pod তৈরি করা
kubectl apply -f create_pods.yml

# নির্দিষ্ট namespace ('ostad' বা '1000fix')-এ Pod তৈরি করা
kubectl apply -f create_pods.yml -n ostad

# YAML ফাইল ছাড়াই সরাসরি কমান্ড দিয়ে দ্রুত একটি Pod তৈরি করা
kubectl run nginx-pod --image=nginx:latest -n ostad


# ==========================================
# ২. Pod-এর অবস্থা ও বিস্তারিত দেখা (Read / Inspect)
# ==========================================
# Pod-এর সাধারণ তালিকা দেখা
kubectl get pods
kubectl get pods -n ostad

# Pod-এর IP এবং কোন Node-এ চলছে তা বিস্তারিত দেখা
kubectl get pods -n ostad -o wide

# সব namespace-এর Pod একসাথে দেখা
kubectl get pods -A

# Pod-এর ভেতরের বিস্তারিত কনফিগারেশন ও এরর (Events) দেখা
kubectl describe pod nginx-pod -n ostad

# Pod-এর লাইভ লগ (Logs) দেখা
kubectl logs nginx-pod -n ostad


# ==========================================
# ৩. Pod আপডেট করা (Update)
# ==========================================
# YAML ফাইলে কোনো পরিবর্তন করার পর পুনরায় অ্যাপ্লাই করে আপডেট করা
kubectl apply -f create_pods.yml -n ostad

# সরাসরি টার্মিনাল থেকে live Pod-এর কনফিগারেশন এডিট করা
kubectl edit pod nginx-pod -n ostad

# চলমান Pod-এর কন্টেইনার ইমেজ আপডেট করা
kubectl set image pod/nginx-pod nginx-container=nginx:1.27 -n ostad

# পরিবর্তন না নিলে আগের Pod ডিলিট করে নতুনভাবে রিপ্লেস (Force Replace) করা
kubectl replace --force -f create_pods.yml -n ostad


# ==========================================
# ৪. Pod ডিলিট বা বন্ধ করা (Delete)
# ==========================================
# default namespace-এর নির্দিষ্ট Pod ডিলিট করা
kubectl delete pod nginx-pod

# নির্দিষ্ট namespace ('ostad')-এর একটি Pod ডিলিট করা
kubectl delete pod nginx-pod -n ostad

# YAML ফাইল ব্যবহার করে Pod ডিলিট করা
kubectl delete -f create_pods.yml -n ostad

# নির্দিষ্ট namespace ('ostad')-এর সব Pod একসাথে ডিলিট করা
kubectl delete pods --all -n ostad

# দেরি না করে সাথে সাথে (Force) Pod ডিলিট করা
kubectl delete pod nginx-pod -n ostad --grace-period=0 --force
```

---

## ৯. Service Management All Commands (CRUD)

```bash
# ==========================================
# ১. Service তৈরি করা (Create)
# ==========================================
# default namespace-এ YAML ফাইল থেকে Service তৈরি করা
kubectl apply -f create_service.yml

# নির্দিষ্ট namespace ('ostad' বা '1000fix')-এ Service তৈরি করা
kubectl apply -f create_service.yml -n 1000fix

# YAML ছাড়াই সরাসরি কমান্ড দিয়ে Deployment-এর জন্য ClusterIP Service তৈরি করা (শুধু ক্লাস্টারের ভেতরে অ্যাক্সেসের জন্য)
kubectl expose deployment nginx-deployment --port=80 --target-port=80 -n 1000fix

# বাইরে থেকে ব্রাউজারে অ্যাক্সেসের জন্য সরাসরি NodePort Service তৈরি করা
kubectl expose deployment nginx-deployment --type=NodePort --port=80 --target-port=80 -n 1000fix

# LoadBalancer টাইপ Service তৈরি করা (K3s-এ এটি অটোমেটিক হোস্ট IP-তে পোর্ট বাইন্ড করে)
kubectl expose deployment nginx-deployment --type=LoadBalancer --port=80 --target-port=80 -n 1000fix


# ==========================================
# ২. Service দেখা ও ডিবাগ করা (Read / Inspect)
# ==========================================
# নির্দিষ্ট namespace-এর সব Service-এর তালিকা দেখা ('service' এর সংক্ষিপ্ত রূপ 'svc')
kubectl get svc -n 1000fix

# সব namespace-এর Service একসাথে দেখা
kubectl get svc -A

# Service-এর বিস্তারিত তথ্য ও Selector দেখা
kubectl get svc -n 1000fix -o wide

# Service-এর ভেতরের কনফিগারেশন, NodePort নম্বর এবং কোনো এরর আছে কি না দেখা
kubectl describe svc nginx-service -n 1000fix

# Service-টি সঠিকভাবে Pod-গুলোর সাথে কানেক্ট হয়েছে কি না তা চেক করা (খুবই গুরুত্বপূর্ণ!)
# (এখানে যদি Endpoints-এ Pod-গুলোর IP দেখায়, তবে কানেকশন ঠিক আছে; '<none>' দেখালে Selector ভুল হয়েছে)
kubectl get endpoints -n 1000fix

# Service-এ সরাসরি Port-Forward করে ব্রাউজারে টেস্ট করা
kubectl port-forward svc/nginx-service 8080:80 -n 1000fix


# ==========================================
# ৩. Service আপডেট করা (Update)
# ==========================================
# YAML ফাইলে কোনো পরিবর্তন (যেমন port বা type) করার পর পুনরায় অ্যাপ্লাই করা
kubectl apply -f create_service.yml -n 1000fix

# সরাসরি টার্মিনাল থেকে live Service-এর কনফিগারেশন এডিট করা
kubectl edit svc nginx-service -n 1000fix

# চলমান Service-এর টাইপ পরিবর্তন করা (যেমন ClusterIP থেকে NodePort করা)
kubectl patch svc nginx-service -n 1000fix -p '{"spec": {"type": "NodePort"}}'


# ==========================================
# ৪. Service ডিলিট বা বন্ধ করা (Delete)
# ==========================================
# default namespace-এর নির্দিষ্ট Service ডিলিট করা
kubectl delete svc nginx-service

# নির্দিষ্ট namespace ('1000fix')-এর একটি Service ডিলিট করা
kubectl delete svc nginx-service -n 1000fix

# YAML ফাইল ব্যবহার করে Service ডিলিট করা
kubectl delete -f create_service.yml -n 1000fix

# নির্দিষ্ট namespace ('1000fix')-এর সব Service একসাথে ডিলিট করা
kubectl delete svc --all -n 1000fix

# ==========================================
# 5. All create + delete for 1000fix namespace
# ==========================================
#*** Create all together for 1000fix namespace : 
kubectl apply -f create_deployment.yml -f create_service.yml -n 1000fix

#**** Delete all : Deployment + Service for namespace : 1000fix
kubectl delete all --all -n 1000fix
 
```
