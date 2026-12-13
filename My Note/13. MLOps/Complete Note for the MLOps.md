# Production MLOps on Kubernetes (K3s & GPU/CPU) — ক্লাস নোট (লেসন ১৩)

এই গাইডে বাস্তব প্রোডাকশনে **Kubernetes (K3s / kubeadm)**-এর ওপর **End-to-End MLOps** সিস্টেম কীভাবে ডিজাইন ও ডিপ্লয় করতে হয় — **Experiment Tracking (MLflow)**, **Object Storage (MinIO/S3)**, **Training Jobs (`Job`/`CronJob`)**, **Model Serving (`Deployment` + Probes + `HPA` + GPU)**, **Canary Model Rollout** এবং **Monitoring & Drift Detection** — সহজ বাংলায় ধাপে ধাপে সাজানো হয়েছে।

---

## ১. Production MLOps আর্কিটেকচার (ASCII)

```text
[ Data + Code (Git + DVC) ]
           │
           ▼
┌─────────────────────────────┐      লগ ও মডেল সেভ করে      ┌──────────────────────────┐
│  Training Pipeline (K8s Job)│ ──────────────────────────► │  MLflow + MinIO (S3)     │
└─────────────────────────────┘                             │  (Model Registry)        │
                                                            └────────────┬─────────────┘
                                                                         │ প্রোডাকশন মডেল লোড করে
                                                                         ▼
[ Users ] ──► [ Ingress / LB ] ──► [ Service ] ──► [ Model Serving Pods (FastAPI / KServe / vLLM) ]
                                                                │ (HPA + Canary + Probes)
                                                                ▼
                                                   [ Prometheus + Grafana + Drift Alert ]
```

---

## ২. প্রোডাকশন MLOps স্ট্যাক (কোন কাজের জন্য কী ব্যবহার করবেন?)

| কাজের ধাপ | প্রোডাকশন টুল | কেন ব্যবহার করা হয়? |
| :--- | :--- | :--- |
| **Data Versioning** | **DVC + MinIO (S3)** | বড় ডেটাসেট Git-এ না রেখে S3/MinIO-তে ভার্সনসহ রাখা |
| **Experiment & Registry** | **MLflow** | মডেল Accuracy, Parameters ও ভার্সন (`Staging` → `Production`) ট্র্যাক করা |
| **Model Training** | **Kubernetes `Job` / `CronJob`** | নির্দিষ্ট সময় পরপর বা নতুন ডেটা এলে অটোমেটিক মডেল ট্রেইন করা |
| **Model Serving (API)** | **FastAPI / Triton / KServe / vLLM** | HTTP/gRPC API দিয়ে রিয়েল-টাইম প্রেডিকশন (LLM হলে `vLLM`) |
| **Deployment & GitOps** | **ArgoCD + Canary** | নতুন মডেল `v2` আগে ১০% ট্রাফিকে টেস্ট করে তারপর ১০০% রোলআউট করা |
| **Monitoring** | **Prometheus + Grafana + Evidently** | API Latency, GPU/RAM ব্যবহার ও Model Data Drift মনিটর করা |

---

## ৩. ধাপে ধাপে প্রোডাকশন সেটআপ

### ৩.১ ধাপ ১: MLflow ও MinIO (Storage + Model Registry) চালানো
```bash
# mlops নামে আলাদা Namespace তৈরি
kubectl create namespace mlops

# MinIO (S3-compatible Storage) Helm দিয়ে ইনস্টল
helm repo add minio https://charts.min.io/
helm install minio minio/minio -n mlops \
  --set rootUser=admin,rootPassword=strongpassword123 \
  --set persistence.size=20Gi
```
*(এরপর MLflow Tracking Server একটি `Deployment` ও `Service` হিসেবে `mlops` namespace-এ চালালে সব ট্রেইনিং জব `http://mlflow-svc.mlops:5000`-এ লগ পাঠাতে পারবে।)*

---

### ৩.২ ধাপ ২: Model Training Pipeline (`Job` ও `CronJob`)

মডেল ট্রেইনিং শেষ হয়ে গেলে Pod বন্ধ হয়ে যাওয়া উচিত (Nginx-এর মতো সারাক্ষণ চালু থাকা উচিত নয়)—এজন্য `Deployment`-এর বদলে Kubernetes **`Job`** (বা নির্ধারিত সময়ে রি-ট্রেইনের জন্য **`CronJob`**) ব্যবহার করা হয়।

```yaml
# train-job.yml
apiVersion: batch/v1
kind: Job
metadata:
  name: model-train-v1
  namespace: mlops
spec:
  backoffLimit: 3              # ফেইল করলে সর্বোচ্চ ৩ বার রিট্রাই করবে
  template:
    spec:
      restartPolicy: OnFailure
      containers:
      - name: trainer
        image: myrepo/ml-trainer:v1.0
        env:
        - name: MLFLOW_TRACKING_URI
          value: "http://mlflow-svc.mlops.svc.cluster.local:5000"
        resources:
          requests:
            cpu: "1000m"
            memory: "2Gi"
          limits:
            cpu: "2000m"
            memory: "4Gi"
```
```bash
kubectl apply -f train-job.yml
kubectl get jobs -n mlops
kubectl logs -f job/model-train-v1 -n mlops
```

---

### ৩.৩ ধাপ ৩: Production Model Serving (`Deployment` + Probes + `HPA`)

ML মডেল লোড হতে ৫–৩০ সেকেন্ড সময় লাগে। তাই প্রোডাকশনে **`readinessProbe`** ও **`livenessProbe`** না দিলে মডেল লোড হওয়ার আগেই ইউজাররা `502/503` এরর পাবে!

```yaml
# model-serving.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ml-api
  namespace: mlops
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # আপডেটের সময় কোনো Pod কমবে না (Zero Downtime)
  selector:
    matchLabels:
      app: ml-api
  template:
    metadata:
      labels:
        app: ml-api
    spec:
      containers:
      - name: ml-api
        image: myrepo/ml-serving-fastapi:v1.0
        ports:
        - containerPort: 8000
        env:
        - name: MODEL_URI
          value: "models:/fraud-detector/Production"
        readinessProbe:        # মডেল মেমোরিতে লোড হলে তবেই সার্ভিস ট্রাফিক পাঠাবে
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 5
        livenessProbe:         # অ্যাপ হ্যাং হলে Kubernetes অটো রিস্টার্ট করবে
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        resources:
          requests:
            cpu: "500m"
            memory: "1Gi"
          limits:
            cpu: "2000m"
            memory: "4Gi"
```

---

### ৩.৪ ধাপ ৪: GPU Node সাপোর্ট (LLM বা Deep Learning হলে)

যদি ক্লাস্টারে NVIDIA GPU Node থাকে, তাহলে `nvidia-gpu-operator` ইনস্টল করে Pod-এ নিচের অংশটুকু যোগ করতে হয়:

```yaml
        resources:
          limits:
            nvidia.com/gpu: 1  # ১টি GPU বরাদ্দ করবে
      nodeSelector:
        accelerator: nvidia-gpu # শুধু GPU যুক্ত নোডেই Pod শিডিউল হবে
```

---

## ৪. প্রোডাকশন সেফটি: Canary Model Rollout ও Monitoring

1. **Canary Deployment (নতুন মডেল `v2` টেস্ট করা):**  
   নতুন ট্রেইন করা মডেল (`v2`) সরাসরি ১০০% ইউজারকে না দিয়ে লেসন ১০-এর নিয়ম অনুযায়ী প্রথমে **১০% ট্রাফিক** (`1`টি Canary Pod বনাম `9`টি Stable Pod) দিয়ে Accuracy ও Latency পরীক্ষা করুন।
2. **Monitoring (Prometheus + Grafana):**  
   * **System Metrics:** CPU, RAM, GPU Utilization (`DCGM Exporter`)।
   * **ML Metrics:** Prediction Latency (`p95 < 200ms`), Request/sec, Error Rate (`5xx`)।
   * **Data / Concept Drift:** ইনপুট ডেটার ধরন বদলে গেলে (যেমন: প্রতারণার নতুন ধরন) অ্যালার্ট ট্রিগার করে `CronJob` দিয়ে মডেল রি-ট্রেইন করা।

---

## ৫. Production MLOps Runbook (দরকারি কমান্ড)

```bash
# সব ML জব, Pod ও HPA অবস্থা দেখা
kubectl get jobs,pods,svc,hpa -n mlops

# ট্রেইনিং জবের লাইভ লগ দেখা
kubectl logs -f job/model-train-v1 -n mlops

# মডেল সার্ভিং API-র CPU/RAM ব্যবহার দেখা
kubectl top pods -n mlops

# GPU নোডে GPU ঠিকমতো কাজ করছে কিনা দেখা
kubectl describe nodes | grep -i nvidia.com/gpu
```
