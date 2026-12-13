# Local Ollama (Docker) থেকে Kubernetes Production LLMOps — ক্লাস নোট (লেসন ১৩.১)

আপনি যেহেতু লোকালি **Docker-এ Ollama** ব্যবহার করে LLM মডেল চালান, এই গাইডে দেখানো হয়েছে কীভাবে সেই একই Ollama ওয়ার্কফ্লো ব্যবহার করে **Kubernetes (K3s)**-এ **Production-Ready MLOps / LLMOps** সেটআপ করবেন — **Persistent Storage (`PVC`)**, **কাস্টম `Modelfile`**, **FastAPI / Open WebUI ইন্টিগ্রেশন**, **Canary Model Update** এবং **Prometheus/Grafana মনিটরিং**সহ।

---

## ১. Ollama LLMOps আর্কিটেকচার (Docker → Kubernetes)

```text
[ Developer ] ──(Modelfile + App Code)──► [ GitHub ] ──(ArgoCD GitOps)──┐
                                                                        ▼
[ Users ] ──► [ Ingress / LB ] ──► [ FastAPI / Open WebUI ] ──► [ Ollama Service (:11434) ]
                                            │                           │
                                            ▼                           ▼
                                  [ Prometheus + Loki ]       [ Ollama Pod + PVC (/root/.ollama) ]
                                  (Latency, Tokens/sec)       (মডেল স্থায়ীভাবে সেভ থাকে)
```

---

## ২. ধাপ ১: লোকাল Docker-এ Ollama ও কাস্টম `Modelfile`

### ২.১ Docker-এ Ollama চালানো (CPU বা GPU)
```bash
# শুধু CPU-তে চালাতে:
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# NVIDIA GPU থাকলে:
docker run -d --gpus=all -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# মডেল ডাউনলোড ও রান করা
docker exec -it ollama ollama run llama3.2
```

### ২.২ প্রোডাকশনের জন্য কাস্টম `Modelfile` তৈরি (Model Versioning)
MLOps-এ মডেলের কনফিগারেশন কোড আকারে Git-এ রাখতে হয়। একটি `Modelfile` তৈরি করুন:

```dockerfile
FROM llama3.2:3b

# মডেলের সৃজনশীলতা ও কনটেক্সট সাইজ সেট করা
PARAMETER temperature 0.3
PARAMETER num_ctx 4096

# কাস্টম System Prompt
SYSTEM """
You are a helpful DevOps & Kubernetes assistant. Answer concisely and accurately.
"""
```
```bash
# কাস্টম মডেল বিল্ড ও টেস্ট করা
docker cp Modelfile ollama:/tmp/Modelfile
docker exec -it ollama ollama create devops-bot:v1 -f /tmp/Modelfile
docker exec -it ollama ollama run devops-bot:v1
```

---

## ৩. ধাপ ২: Kubernetes (K3s)-এ Ollama ডিপ্লয়মেন্ট

Kubernetes-এ Ollama চালানোর সবচেয়ে বড় বিষয় হলো **`PersistentVolumeClaim (PVC)`** ব্যবহার করা। PVC না দিলে প্রতিবার Pod রিস্টার্ট হলে বিশাল সাইজের মডেল (৪–১০ GB) আবার ডাউনলোড করতে হবে!

### ৩.১ `ollama-k8s.yml` (PVC + Deployment + Service)
```yaml
# ১. মডেল স্টোরেজের জন্য PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ollama-models-pvc
  namespace: mlops
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 30Gi            # মডেলের সাইজ অনুযায়ী বাড়াতে পারেন
---
# ২. Ollama Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ollama
  namespace: mlops
  labels:
    app: ollama
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ollama
  template:
    metadata:
      labels:
        app: ollama
    spec:
      containers:
      - name: ollama
        image: ollama/ollama:latest
        ports:
        - containerPort: 11434
        volumeMounts:
        - name: ollama-storage
          mountPath: /root/.ollama   # এখানেই সব ডাউনলোড করা মডেল থাকে
        readinessProbe:
          httpGet:
            path: /api/tags          # Ollama রেডি হলেই সার্ভিস ট্রাফিক পাঠাবে
            port: 11434
          initialDelaySeconds: 10
          periodSeconds: 5
        resources:
          requests:
            cpu: "1000m"
            memory: "4Gi"
          limits:
            cpu: "4000m"
            memory: "8Gi"
            # GPU থাকলে নিচের লাইনটি আনকমেন্ট করুন:
            # nvidia.com/gpu: 1
      volumes:
      - name: ollama-storage
        persistentVolumeClaim:
          claimName: ollama-models-pvc
---
# ৩. Ollama Service
apiVersion: v1
kind: Service
metadata:
  name: ollama-svc
  namespace: mlops
spec:
  type: ClusterIP              # প্রোডাকশনে শুধু ভেতরের অ্যাপ (FastAPI/WebUI) অ্যাক্সেস করবে
  selector:
    app: ollama
  ports:
    - port: 11434
      targetPort: 11434
```

### ৩.২ ডিপ্লয় ও মডেল পুল করা
```bash
kubectl apply -f ollama-k8s.yml

# Pod চালু হলে ভেতরে ঢুকে একবার মডেল ডাউনলোড করুন (PVC-তে সেভ হয়ে যাবে)
kubectl exec -it deploy/ollama -n mlops -- ollama pull llama3.2:3b
kubectl exec -it deploy/ollama -n mlops -- ollama list
```

---

## ৪. ধাপ ৩: আপনার অ্যাপ (FastAPI / Open WebUI) কানেক্ট করা

ক্লাস্টারের ভেতর থাকা আপনার **FastAPI / LangChain / RAG অ্যাপ** বা **Open WebUI** থেকে Ollama-কে কল করার জন্য `ConfigMap`-এ সার্ভিসের ইন্টারনাল DNS দিন:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: llm-app-config
  namespace: mlops
data:
  OLLAMA_BASE_URL: "http://ollama-svc.mlops.svc.cluster.local:11434"
  OLLAMA_MODEL: "llama3.2:3b"
```

### ৪.১ Open WebUI (ChatGPT-র মতো ড্যাশবোর্ড) চালানো (ঐচ্ছিক)
```bash
kubectl create deployment open-webui --image=ghcr.io/open-webui/open-webui:main -n mlops
kubectl set env deployment/open-webui -n mlops \
  OLLAMA_BASE_URL=http://ollama-svc.mlops.svc.cluster.local:11434
kubectl expose deployment open-webui --port=8080 --type=LoadBalancer -n mlops
```

---

## ৫. ধাপ ৪: Ollama দিয়ে Production MLOps (GitOps + Monitoring + Canary)

1. **মডেল ভার্সনিং ও Rollout (GitOps):**  
   `llm-app-config` (`ConfigMap`)-এ `OLLAMA_MODEL: "llama3.2:3b"` পরিবর্তন করে `"qwen2.5:7b"`-এ আপডেট করলে ArgoCD অটোমেটিক আপনার অ্যাপ রিস্টার্ট করে নতুন মডেলে সুইচ করবে।
2. **Canary Testing (`v1` vs `v2`):**  
   দুটো আলাদা অ্যাপ Pod (`app-v1` → `llama3.2`, `app-v2` → নতুন কাস্টম `Modelfile`) চালিয়ে ১০% ট্রাফিকে নতুন প্রম্পট বা মডেলের উত্তর যাচাই করুন।
3. **LLM Observability (Prometheus + Grafana + Loki):**  
   * FastAPI-তে `/metrics` এক্সপোজ করে **Time-to-First-Token**, **Tokens/sec**, এবং **Request Latency** Prometheus-এ পাঠান।
   * `Loki` দিয়ে ইউজারের এরর ও মডেল আউটপুট লগ মনিটর করুন।

---

## ৬. Quick Command Cheatsheet (Docker ও K8s)

```bash
# লোকাল Docker Ollama API টেস্ট করা
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2:3b",
  "prompt": "Explain Kubernetes Pod in one line.",
  "stream": false
}'

# Kubernetes-এ কোন মডেলগুলো লোড ও রানিং আছে দেখা
kubectl exec -it deploy/ollama -n mlops -- ollama list
kubectl exec -it deploy/ollama -n mlops -- ollama ps

# Ollama Pod-এর লগ ও RAM/CPU দেখা
kubectl logs -f deploy/ollama -n mlops
kubectl top pod -n mlops
```
