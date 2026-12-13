# Kubernetes Ingress, Egress & NetworkPolicy — ক্লাস নোট (লেসন ৮)

এই গাইডে Kubernetes-এর **Ingress (HTTP/HTTPS রাউটিং)** এবং **NetworkPolicy (Pod-এর ইনকামিং Ingress ও আউটগোয়িং Egress ফায়ারওয়াল নিয়ম)** — Minikube ও K3s-এর পার্থক্য, সম্পূর্ণ YAML উদাহরণ এবং টেস্টিং কমান্ডসহ সহজ বাংলায় সাজানো হয়েছে।

---

## ১. Ingress, Egress ও NetworkPolicy — মূল ধারণা

Kubernetes-এ **Ingress** শব্দটি দুটো আলাদা জায়গায় ব্যবহৃত হয়—তাই পার্থক্যটি পরিষ্কার রাখা জরুরি:

```text
১. Ingress (Resource / Controller):
   Internet ──► [ Ingress (my-site.com/api) ] ──► [ Service ] ──► [ Pod ]

২. NetworkPolicy (Pod-এর ভেতরের Firewall):
   • Ingress Rule = কোন Pod/IP থেকে এই Pod-এর ভেতরে ট্রাফিক ঢুকতে পারবে (Incoming)
   • Egress Rule  = এই Pod থেকে বাইরে কোন Pod/IP-তে ট্রাফিক যেতে পারবে (Outgoing)
```

| বিষয় | কাজ কী? | কোন লেভেলে কাজ করে? |
| :--- | :--- | :--- |
| **`Ingress` (Resource)** | ডোমেইন ও পাথ অনুযায়ী বাইরের HTTP/HTTPS ট্রাফিক সার্ভিসে পাঠায় | Layer 7 (HTTP/HTTPS) |
| **`NetworkPolicy` (Ingress)** | কোন Pod-গুলো আপনার Pod-এ কানেক্ট করতে পারবে তা নিয়ন্ত্রণ করে | Layer 3/4 (IP ও Port) |
| **`NetworkPolicy` (Egress)** | আপনার Pod বাইরে কোথায় কোথায় (DB বা ইন্টারনেট) কানেক্ট করতে পারবে তা নিয়ন্ত্রণ করে | Layer 3/4 (IP ও Port) |

---

## ২. Kubernetes Ingress (HTTP/HTTPS রাউটিং)

### ২.১ Minikube বনাম K3s-এ Ingress Controller
* **K3s-এ:** ইনস্টল করার সাথেই **Traefik Ingress Controller** বিল্ট-ইন থাকে (`ingressClassName: traefik`)। আলাদা কিছু ইনস্টল না করলেও কাজ করে। *(আর Cilium/NGINX চাইলে আলাদা সেটআপ করা যায়।)*
* **Minikube-এ:** আগে Ingress addon চালু করে নিতে হয়:
  ```bash
  minikube addons enable ingress
  ```

### ২.২ Path-Based ও SSL/TLS Ingress YAML (`ingress.yml`)
উদাহরণ: `myapp.example.com/` যাবে `frontend-svc`-তে এবং `myapp.example.com/api` যাবে `backend-svc`-তে:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: production
spec:
  ingressClassName: traefik    # K3s-এর জন্য 'traefik', NGINX হলে 'nginx'
  tls:                         # (ঐচ্ছিক) HTTPS / SSL-এর জন্য
  - hosts:
      - myapp.example.com
    secretName: myapp-tls-secret
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-svc
            port:
              number: 8000
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
```
```bash
kubectl apply -f ingress.yml
kubectl get ingress -n production
kubectl describe ingress myapp-ingress -n production
```

---

## ৩. NetworkPolicy (Ingress ও Egress ফায়ারওয়াল)

ডিফল্টভাবে Kubernetes-এ **সব Pod একে অপরের সাথে কথা বলতে পারে**। প্রোডাকশনে নিরাপত্তার জন্য (যেমন: শুধু `backend` Pod-ই `database` Pod-এ ঢুকতে পারবে, `frontend` সরাসরি `database`-এ ঢুকতে পারবে না) **NetworkPolicy** ব্যবহার করা হয়।

> **গুরুত্বপূর্ণ (CNI নোট):** NetworkPolicy কাজ করার জন্য ক্লাস্টারে এমন CNI থাকতে হবে যা NetworkPolicy সাপোর্ট করে:
> * **K3s:** বিল্ট-ইন `kube-router` বা **Cilium (eBPF)** বা **Calico** থাকলে NetworkPolicy কাজ করে।
> * **kubeadm:** **Calico** বা **Cilium** থাকলে কাজ করে (শুধু সাধারণ Flannel-এ NetworkPolicy কাজ করে না)।
> * **Minikube:** `--cni=calico` বা `--cni=cilium` দিয়ে স্টার্ট করলে NetworkPolicy কাজ করে।

---

### ৩.১ উদাহরণ ১: Default Deny All (সব ইনকামিং ও আউটগোয়িং ব্লক)
নিরাপত্তার জন্য প্রথমে একটি Namespace-এর সব ট্রাফিক বন্ধ করে দিয়ে তারপর শুধু দরকারি পোর্টগুলো খোলা ভালো অভ্যাস:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}              # {} মানে ওই namespace-এর সব Pod-এর ওপর প্রযোজ্য
  policyTypes:
  - Ingress                    # সব ইনকামিং ব্লক
  - Egress                     # সব আউটগোয়িং ব্লক
```

---

### ৩.২ উদাহরণ ২: Ingress Policy (কোন Pod ঢুকতে পারবে?)
উদাহরণ: `app: postgres` (Database Pod)-এর `5432` পোর্টে **শুধুমাত্র `app: backend` লেবেলযুক্ত Pod** ঢুকতে পারবে:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: postgres            # এই নীতিটি postgres Pod-কে রক্ষা করবে
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend         # শুধু backend Pod ঢুকতে পারবে
    ports:
    - protocol: TCP
      port: 5432
```

---

### ৩.৩ উদাহরণ ৩: Egress Policy (Pod বাইরে কোথায় যেতে পারবে?)
উদাহরণ: `app: backend` Pod বাইরে শুধু **Database (`5432`)**, **DNS (`53/UDP`)**, এবং একটি নির্দিষ্ট এক্সটার্নাল API IP (`203.0.113.10/32`)-তে যেতে পারবে:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-egress-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Egress
  egress:
  # ১. Database Pod-এ যাওয়ার অনুমতি
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432

  # ২. DNS রেজোলিউশনের অনুমতি (খুবই জরুরি, নাহলে সার্ভিস নাম কাজ করবে না!)
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53

  # ৩. নির্দিষ্ট বাইরের IP-তে যাওয়ার অনুমতি (যেমন: Payment Gateway)
  - to:
    - ipBlock:
        cidr: 203.0.113.10/32
    ports:
    - protocol: TCP
      port: 443
```

> **সতর্কতা (DNS টিপস):** Egress Policy দিলে অবশ্যই `kube-dns` (`53/UDP` ও `53/TCP`) Allow করতে ভুলবেন না—নাহলে Pod-গুলো `postgres-svc` বা `google.com`-এর মতো কোনো ডোমেইন নাম resolve করতে পারবে না।

---

## ৪. টেস্টিং ও ডিবাগিং কমান্ড (Verification)

```bash
# সব NetworkPolicy দেখা
kubectl get networkpolicy -n production
# সংক্ষেপে:
kubectl get netpol -n production

# একটি Policy-র বিস্তারিত দেখা
kubectl describe netpol allow-backend-to-db -n production

# কানেক্টিভিটি টেস্ট করা (Pod-এর ভেতর থেকে)
kubectl exec -it <backend-pod> -n production -- nc -zv postgres-svc 5432   # কাজ করবে
kubectl exec -it <frontend-pod> -n production -- nc -zv postgres-svc 5432  # টাইমআউট/ব্লক হবে!
```
