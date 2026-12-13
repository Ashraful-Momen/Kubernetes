# Observability Stack (Prometheus, Grafana & Loki) — ক্লাস নোট (লেসন ১১)

এই গাইডে Kubernetes (বিশেষ করে **K3s**) ক্লাস্টারের সম্পূর্ণ **Observability (মনিটরিং ও লগিং)** সিস্টেম — **Prometheus** (Metrics সংগ্রহ), **Grafana** (Dashboard ভিজ্যুয়ালাইজেশন), এবং **Loki + Promtail** (Centralized Logging) — Helm দিয়ে ইনস্টল, কনফিগার, PromQL/LogQL ব্যবহার এবং Troubleshooting সহজ বাংলায় সাজানো হয়েছে।

*(ArgoCD ও GitOps-এর সম্পূর্ণ গাইডের জন্য এই ফোল্ডারের [1. argocd_gitops_class_note_bangla.md](file:///media/ashraful/b8df7bae-e9ee-4f20-83ce-3bc9e63a05d42/Practise_Code/Kubernetes/Kubernetes-main/My%20Note/11.%20Observility%20:%20Promithuse%20,%20Grafana,%20Loki%20and%20ArgoCD/1.%20argocd_gitops_class_note_bangla.md) ফাইলটি দেখুন।)*

---

## ১. Observability আর্কিটেকচার (এক নজরে)

```text
┌─────────────────────────────────────────────────────────────┐
│                   Kubernetes / K3s Cluster                  │
│                                                             │
│  [ Pods / Nodes ] ──(Metrics)──► [ Prometheus ] ──┐         │
│                                                   ├──► [ Grafana ] (Dashboard + Alerts)
│  [ Container Logs ] ─► [ Promtail ] ─► [ Loki ] ──┘         │
└─────────────────────────────────────────────────────────────┘
```

* **Prometheus (Metrics):** ক্লাস্টারের CPU, RAM, Disk, Network এবং Pod-এর সংখ্যাসূচক ডেটা (Time-series Metrics) সংগ্রহ ও সংরক্ষণ করে।
* **Loki + Promtail (Logs):** প্রতিটি Node-এ `Promtail` এজেন্ট হিসেবে চলে এবং সব কন্টেইনারের লগ সংগ্রহ করে `Loki`-তে পাঠায় (Elasticsearch-এর চেয়ে অনেক হালকা)।
* **Grafana (Visualization):** Prometheus (Metrics) এবং Loki (Logs) উভয়ের ডেটা সুন্দর গ্রাফ, ড্যাশবোর্ড ও অ্যালার্ট আকারে দেখায়।

---

## ২. Prometheus ও Grafana ইনস্টল (`kube-prometheus-stack`)

`kube-prometheus-stack` Helm চার্টটি একসাথে **Prometheus**, **Grafana**, **Alertmanager**, **Node Exporter** এবং ডিফল্ট Kubernetes ড্যাশবোর্ড ইনস্টল করে দেয়।

### ২.১ Helm দিয়ে ইনস্টল
```bash
# Helm রিপোজিটরি যুক্ত ও আপডেট
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# monitoring namespace তৈরি
kubectl create namespace monitoring

# Prometheus + Grafana ইনস্টল
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

### ২.২ যাচাই ও Grafana ড্যাশবোর্ডে প্রবেশ (Verification)
```bash
# সব Pod Running কিনা চেক করা
kubectl get pods -n monitoring

# Grafana-র admin পাসওয়ার্ড বের করা
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```
* **Username:** `admin`
* **Dashboard দেখতে (Port-Forward):**
  ```bash
  kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
  ```
  ব্রাউজারে ভিজিট করুন: `http://localhost:3000`

*(টিপস: Prometheus UI সরাসরি দেখতে চাইলে `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090` চালিয়ে `http://localhost:9090` ভিজিট করতে পারেন।)*

---

## ৩. Centralized Logging (Loki + Promtail) ইনস্টল

সব Pod-এর লগ এক জায়গায় সংগ্রহ করে Grafana-র ভেতর থেকে দেখার জন্য Loki Stack ইনস্টল করুন:

### ৩.১ Helm দিয়ে Loki ও Promtail ইনস্টল
```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=10Gi
```

### ৩.২ Grafana-তে Loki Data Source যুক্ত করা
১. Grafana UI-তে লগইন করে **Connections → Data sources → Add data source**-এ যান।  
২. **Loki** সিলেক্ট করুন এবং **URL** বক্সে লিখুন: `http://loki:3100` (যেহেতু একই `monitoring` namespace-এ আছে)।  
৩. নিচে **Save & test** বাটনে ক্লিক করুন।  
৪. এরপর বাম পাশের **Explore** মেনুতে গিয়ে Data Source হিসেবে **Loki** সিলেক্ট করলেই লাইভ Pod লগ দেখতে পাবেন!

---

## ৪. দরকারি PromQL ও LogQL কুয়েরি (Quick Reference)

### ৪.১ Prometheus (PromQL) উদাহরণ
* **প্রতিটি Pod-এর CPU ব্যবহার:**
  ```promql
  sum(rate(container_cpu_usage_seconds_total{namespace="default"}[5m])) by (pod)
  ```
* **প্রতিটি Pod-এর Memory (RAM) ব্যবহার:**
  ```promql
  sum(container_memory_working_set_bytes{namespace="default"}) by (pod)
  ```
* **Node-এর মোট CPU ব্যবহার (%):**
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```

### ৪.২ Loki (LogQL) উদাহরণ
* **নির্দিষ্ট Namespace-এর সব লগ দেখা:**
  ```logql
  {namespace="default"}
  ```
* **নির্দিষ্ট অ্যাপের লগ থেকে `error` শব্দটি খোঁজা:**
  ```logql
  {app="nginx"} |= "error"
  ```

---

## ৫. Troubleshooting ও Cleanup

```bash
# মনিটরিং স্ট্যাকের সব Pod, Service ও PVC দেখা
kubectl get all,pvc -n monitoring

# কোনো Pod Pending বা CrashLoopBackOff হলে চেক করা
kubectl describe pod <pod-name> -n monitoring
kubectl logs -n monitoring <pod-name>

# আনইনস্টল করতে চাইলে
helm uninstall loki -n monitoring
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
```
