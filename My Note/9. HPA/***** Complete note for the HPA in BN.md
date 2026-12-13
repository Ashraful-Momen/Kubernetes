# Horizontal Pod Autoscaler (HPA) ও Load Testing (`k6`) — ক্লাস নোট (লেসন ৯)

এই গাইডে লেসন ৯-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **Horizontal Pod Autoscaler (HPA)** কীভাবে কাজ করে, **Resource `requests` ও `limits`**, **Metrics Server** (K3s বনাম kubeadm), **Scale Up ও Scale Down (Cooldown / Stabilization Window)** এবং **`k6` দিয়ে লোড টেস্টিং** সহজ বাংলায় ধাপে ধাপে সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `1.deployment.yml` — Nginx Deployment (`replicas: 3`, CPU ও Memory `requests`/`limits` সহ)।
* `2.nginx_hpa.yml` — `autoscaling/v2` HPA কনফিগারেশন (`minReplicas: 2`, `maxReplicas: 10`, CPU ৫০% লক্ষ্য)।
* `test.js` — `k6` লোড টেস্টিং স্ক্রিপ্ট (`vus: 2000`, `duration: 30s`)।
* `HPA.txt` — Deployment + HPA + `k6` টেস্টের সংক্ষিপ্ত নোট।
* `HPA Complete Note - HPA Cold- down/HPA Complete Note.md` — Scale Down পলিসি (`stabilizationWindowSeconds: 300`), Metrics Server সেটআপ, `scale-test.js` এবং অটোমেশন স্ক্রিপ্ট।

> **ফাইলের ২টি ছোট ভুল (প্র্যাকটিসের আগে ঠিক করে নেবেন):**
> 1. `1.deployment.yml`-এর ১ম লাইনে `appVersion: app/v1` লেখা আছে — সঠিক হবে **`apiVersion: apps/v1`**।
> 2. `2.nginx_hpa.yml`-এ `name: ram` লেখা আছে — Kubernetes-এ সঠিক নাম হলো **`memory`** (এবং CPU ও Memory দুটো আলাদা `- type: Resource` আইটেম হিসেবে লিখতে হয়)।

---

## ২. HPA কীভাবে কাজ করে?

```text
┌──────────────────────────────────────────────────────────┐
│                 HPA (Auto Scaling Flow)                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│   ┌──────────────┐   লোড বাড়লে   ┌──────────────┐        │
│   │   ২টি Pod    │ ─────────────► │  ১০টি Pod    │        │
│   │ (minReplicas)│   (Scale Up)   │ (maxReplicas)│        │
│   └──────▲───────┘                └──────┬───────┘        │
│          │                               │               │
│          │     লোড কমলে (৫ মিনিট পর)     │               │
│          └───────────────────────────────┘               │
│                    (Scale Down)                          │
│         ডিফল্ট Cooldown / Stabilization: 300s (৫ মিনিট)  │
└──────────────────────────────────────────────────────────┘
```

* **Scale Up:** যখন Pod-গুলোর গড় CPU/Memory ব্যবহার আপনার দেওয়া টার্গেট (যেমন `50%`) ছাড়িয়ে যায়, HPA তখন `maxReplicas` পর্যন্ত নতুন Pod বাড়ায়।
* **Scale Down:** লোড কমে গেলে হুট করে Pod না কমিয়ে ডিফল্টভাবে **৩০০ সেকেন্ড (৫ মিনিট)** অপেক্ষা করে (যাকে **Cooldown / Stabilization Window** বলে), যাতে ট্রাফিক ওঠানামার কারণে বারবার Pod তৈরি ও ডিলিট না হয়।

---

## ৩. ধাপে ধাপে HPA সেটআপ

### ৩.১ Metrics Server যাচাই / ইনস্টল (HPA-এর জন্য বাধ্যতামূলক)
HPA কাজ করার জন্য ক্লাস্টারে **Metrics Server** চালু থাকতে হয়:
* **K3s ব্যবহার করলে:** K3s-এ Metrics Server **বিল্ট-ইন** থাকে, আলাদা করে ইনস্টল করতে হয় না!
* **kubeadm ব্যবহার করলে:**
  ```bash
  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
  kubectl patch deployment metrics-server -n kube-system \
    --type=json -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
  ```
* **Minikube ব্যবহার করলে:** `minikube addons enable metrics-server`

**যাচাই (Verification):**
```bash
kubectl top nodes
kubectl top pods
```

---

### ৩.২ Deployment-এ `requests` ও `limits` সেট করা (সঠিক YAML)
HPA শতাংশ (`%`) হিসাব করে **`resources.requests`**-এর ওপর ভিত্তি করে—তাই Deployment-এ `requests` না থাকলে HPA কাজ করবে না:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        resources:
          requests:            # HPA এই ন্যূনতম রিসোর্সের ওপর % হিসাব করে
            cpu: "100m"        # 100 millicores = 0.1 CPU core (1 core = 1000m)
            memory: "128Mi"    # 128 MB RAM (1Gi = 1024Mi)
          limits:              # একটি কন্টেইনার সর্বোচ্চ কতটুকু নিতে পারবে
            cpu: "500m"
            memory: "512Mi"
```

---

### ৩.৩ HPA তৈরি করা (Scale Down পলিসিসহ সঠিক YAML)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2               # সর্বনিম্ন Pod সংখ্যা
  maxReplicas: 10              # সর্বোচ্চ Pod সংখ্যা

  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # ৫ মিনিট অপেক্ষা করে তারপর কমাবে
      policies:
      - type: Percent
        value: 50              # প্রতি ৬০ সেকেন্ডে সর্বোচ্চ ৫০% Pod কমাবে
        periodSeconds: 60

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50 # requests (100m)-এর ৫০% অর্থাৎ 50m পার হলে Scale Up
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 50
```

---

## ৪. `k6` দিয়ে লোড টেস্ট ও অটো-স্কেলিং দেখা

### ৪.১ লোড টেস্ট স্ক্রিপ্ট (`test.js`)
```javascript
import http from 'http';
import { sleep } from 'k6';

export const options = {
  vus: 2000,          // একসাথে ২০০০ Virtual User হিট করবে
  duration: '30s',    // ৩০ সেকেন্ড ধরে টেস্ট চলবে
  thresholds: {
    http_req_duration: ['p(95)<500'], // ৯৫% রিকোয়েস্ট ৫০০ms-এর নিচে থাকতে হবে
  },
};

export default function () {
  http.get('http://localhost:8080/');
  sleep(1);
}
```

### ৪.২ রান ও মনিটর করার কমান্ড
```bash
# Deployment, Service এবং HPA apply করা
kubectl apply -f 1.deployment.yml
kubectl apply -f 2.nginx_hpa.yml

# k6 দিয়ে লোড তৈরি করা
k6 run test.js
# অথবা বেশি সময়ের জন্য:
k6 run --vus 1000 --duration 2m test.js

# লাইভ Scale Up / Scale Down দেখা
watch -n 2 kubectl get hpa,pods
```

---

## ৫. HPA মনিটরিং ও Troubleshooting কমান্ড

```bash
# HPA-এর বর্তমান অবস্থা ও ইভেন্ট দেখা
kubectl get hpa -o wide
kubectl describe hpa nginx-hpa

# Pod-গুলোর লাইভ CPU ও Memory ব্যবহার দেখা
kubectl top pods -l app=nginx

# যদি HPA-তে <unknown> দেখায়, তাহলে Metrics Server রিস্টার্ট দিন
kubectl get pods -n kube-system | grep metrics
kubectl delete pod -n kube-system -l k8s-app=metrics-server

# জরুরি প্রয়োজনে ম্যানুয়ালি স্কেল করা (টেস্টিংয়ের জন্য)
kubectl scale deployment nginx-deployment --replicas=10
kubectl scale deployment nginx-deployment --replicas=2
```
