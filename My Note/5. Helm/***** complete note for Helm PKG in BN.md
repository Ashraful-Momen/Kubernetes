# Helm (Kubernetes Package Manager & Ingress) — ক্লাস নোট (লেসন ৫)

এই গাইডে লেসন ৫-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **Helm কী**, **Helm ইনস্টলেশন**, **Helm Chart-এর স্ট্রাকচার (`Chart.yaml`, `values.yaml`, `templates/`, `_helpers.tpl`)**, প্রতিটি রিসোর্স টেমপ্লেট (`Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`), **Value Resolution Flow** এবং প্রতিদিনের কাজের জন্য **Helm ও Ingress কমান্ড চিটশিট** সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `chart.yaml` — Helm Chart-এর মেটাডাটা (`name: django-app`, `version: 1.0.0`, `appVersion: "1.0.0"`)।
* `3. values.yaml` — Chart-এর ডিফল্ট ভ্যালু (`replicaCount`, `image`, `resources`, `service`)।
* `template/` — টেমপ্লেট ফোল্ডার: `_help.tpl`, `4. deployment.yaml`, `5. service.yaml`, `6. configMap.yaml`, `7. secrects.yaml`, `8.ingress.yaml`।
* `Read my note first - My notes/` — ক্লাসের বিস্তারিত নোট (`1. Helm command class file.txt`), Ingress-এর লাইন-বাই-লাইন ব্যাখ্যা (`2. Ingress file note .md`), এবং ছাত্রদের শেখানোর জন্য পলিশড গাইড (`3.` ও `4.`)।
* `2. cheat sheet for helm - ai.md` — Helm-এর কমান্ড ও Chart স্ট্রাকচার চিটশিট।

> **গুরুত্বপূর্ণ টিপস (প্র্যাকটিস করার সময় খেয়াল রাখবেন):**  
> আসল Helm প্রজেক্ট চালানোর সময় ফাইল/ফোল্ডারের নামগুলো স্ট্যান্ডার্ড রাখতে হয়: `Chart.yaml`, `values.yaml`, `templates/` (বহুবচন) এবং `templates/_helpers.tpl`। এছাড়া `Deployment`-এ `apiVersion: apps/v1` (সঠিক) এবং `_helpers.tpl`-এ `{{- define "django-app.name" -}}` (দুটো কোটেশন ঠিক থাকা) নিশ্চিত করতে হয়।

---

## ২. Helm কী এবং কেন ব্যবহার করা হয়?

**Helm** হলো **Kubernetes-এর প্যাকেজ ম্যানেজার** — অনেকটা Ubuntu-তে `apt`, Node-এ `npm` বা Python-এ `pip`-এর মতো।

* Kubernetes-এ একটি অ্যাপ্লিকেশন চালাতে `Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress` — অনেকগুলো YAML ফাইল আলাদা আলাদা চালাতে হয়।
* **Helm Chart** এই সব YAML ফাইলকে একসাথে একটি প্যাকেজে রূপান্তর করে, যাতে আপনি একটি মাত্র `helm install` কমান্ড দিয়ে পুরো অ্যাপটি ইনস্টল, আপগ্রেড বা আনইনস্টল করতে পারেন এবং `values.yaml` দিয়ে সহজেই মান পরিবর্তন করতে পারেন।

---

## ৩. Helm ইনস্টল করা (Ubuntu / Debian / Parrot OS)

### ৩.১ সহজ স্ক্রিপ্ট দিয়ে ইনস্টল (সব ডিস্ট্রোতে কাজ করে — K3s-এর জন্যও সেরা)
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### ৩.২ `apt` রিপোজিটরি দিয়ে ইনস্টল (Debian / Parrot OS)
```bash
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt update
sudo apt install helm -y
helm version
```

---

## ৪. Helm Chart-এর স্ট্রাকচার ও ডেটা ফ্লো

একটি স্ট্যান্ডার্ড Helm Chart-এর ফোল্ডার গঠন:

```text
mychart/
├── Chart.yaml              # Chart-এর নাম, ভার্সন ও মেটাডাটা (.Chart.*)
├── values.yaml             # কনফিগারেশন ভেরিয়েবল — অনেকটা .env ফাইলের মতো (.Values.*)
└── templates/              # আসল Kubernetes YAML টেমপ্লেটগুলো
    ├── _helpers.tpl        # পুনর্ব্যবহারযোগ্য হেল্পার ফাংশন (define / include)
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── secret.yaml
    └── ingress.yaml
```

### ৪.১ Value Resolution Flow (ডেটা কীভাবে যায়?)

```text
+----------------+      +----------------+      +----------------------+      +-----------------------+
|   Chart.yaml   |      |   values.yaml  |      | templates/_helpers   |      |  templates/*.yaml     |
|  ( .Chart.* )  |      | ( .Values.* )  | ---> | ( define helpers )   | ---> | deployment / service  |
+-------+--------+      +-------+--------+      +----------+-----------+      | configmap / secret    |
        |                       |                          |                  | ingress.yaml          |
        +-----------------------+--------------------------+----------------->+-----------------------+
                          Helm সবকিছুকে Rendering Context '.'-এ লোড করে
```

---

## ৫. Chart-এর মূল ফাইলগুলোর ব্যাখ্যা

### ৫.১ `Chart.yaml` (প্যাকেজের মেটাডাটা)
```yaml
apiVersion: v2
name: django-app              # Helm chart-এর নাম (.Chart.Name দিয়ে পাওয়া যায়)
description: A Helm chart for deploying My Application
type: application             # ডিফল্ট টাইপ 'application'
version: 1.0.0                # Chart-এর ভার্সন
appVersion: "1.0.0"           # অ্যাপ্লিকেশনের ভার্সন
maintainers:
  - name: Jane Doe
    email: 6Dm0k@example.com
```

### ৫.২ `values.yaml` (কনফিগারেশন / `.env` ফাইল)
```yaml
replicaCount: 3

image:
  repository: my-django-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: "myapp.mydomain.com"
```

### ৫.৩ `templates/_helpers.tpl` (হেল্পার ফাংশন)
বারবার একই নাম না লিখে `_helpers.tpl`-এ ভেরিয়েবল/ফাংশন `define` করে যেকোনো YAML-এ `include` দিয়ে ব্যবহার করা হয়:

```yaml
{{- define "django-app.name" -}}
{{- .Chart.Name -}}
{{- end -}}

{{- define "django-app.fullname" -}}
{{- printf "%s-%s" .Release.Name (include "django-app.name" .) | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```
* `{{ include "django-app.name" . }}` — এখানে শেষের ডট (`.`) বর্তমান Rendering Context পাস করে।
* `%s-%s` — স্ট্রিং ফরম্যাটিং, যা `.Release.Name` এবং চার্টের নাম একসাথে জোড়া লাগায়।

---

## ৬. টেমপ্লেট ফাইলসমূহ (`templates/`)

### ৬.১ `deployment.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "django-app.name" . }}-deployment
  labels:
    app: {{ include "django-app.name" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ include "django-app.name" . }}
  template:
    metadata:
      labels:
        app: {{ include "django-app.name" . }}
    spec:
      containers:
        - name: django
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: 8000
          env:
            - name: Django_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: {{ include "django-app.name" . }}-secret
                  key: Django_SECRET_KEY
          resources:
            limits: {{- toYaml .Values.resources.limits | nindent 14 }}
```
> **নোট (`nindent 14`):** `toYaml` ফাংশনটি `values.yaml` থেকে `resources.limits` ব্লকটি নেয় এবং `nindent 14` দিয়ে নতুন লাইনসহ ১৪টি স্পেস ইনডেন্ট করে বসিয়ে দেয় যাতে YAML ফরম্যাট ঠিক থাকে।

### ৬.২ `service.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "django-app.name" . }}-service
  labels:
    app: {{ include "django-app.name" . }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ include "django-app.name" . }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 8000
```

### ৬.৩ `configMap.yaml` ও `secret.yaml`
```yaml
# configMap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "django-app.name" . }}-configmap
  labels:
    app: {{ include "django-app.name" . }}
data:
  Allowed_Hosts: "localhost,django.local"
  Debug: "False"
```
```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "django-app.name" . }}-secret
  labels:
    app: {{ include "django-app.name" . }}
type: Opaque
data:
  Django_SECRET_KEY: {{ .Values.secrets.Django_SECRET_KEY | b64enc | quote }}
```
*(এখানে `| b64enc | quote` দিয়ে মানটিকে অটোমেটিক Base64 এনকোড ও কোটেশন দেওয়া হয়।)*

### ৬.৪ `ingress.yaml` (Conditional Rendering)
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "django-app.name" . }}-ingress
spec:
  rules:
    - host: {{- if .Values.ingress.host }}{{ .Values.ingress.host }}{{ else }}"{{ include "django-app.name" . }}.example.com"{{ end }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "django-app.name" . }}-service
                port:
                  number: {{ .Values.service.port }}
{{- end }}
```
* **কাজের নিয়ম:** `values.yaml`-এ `ingress.enabled: true` থাকলে তবেই Ingress রিসোর্সটি রেন্ডার হবে; `false` থাকলে ফাইলটি পুরোপুরি বাদ যাবে।
* `host` দেওয়া থাকলে সেটি ব্যবহার হবে, না থাকলে ডিফল্ট `<chart-name>.example.com` বসবে।
* ট্রাফিক ফ্লো: **User → Ingress (`/`) → Service (`port: 80`) → Pod (`targetPort: 8000`)**।

---

## ৭. Helm ও Ingress কমান্ড চিটশিট

### ৭.১ Helm ইনস্টল, আপগ্রেড ও ম্যানেজমেন্ট
```bash
# নতুন রিলিজ ইনস্টল করা
helm install myapp ./mychart
helm install myapp ./mychart -f values.yaml
helm install myapp ./mychart --set replicaCount=5

# আসল ডিপ্লয়ের আগে টেস্ট করা (Dry Run)
helm install --dry-run --debug myapp ./mychart

# চলমান রিলিজ আপগ্রেড করা (সবচেয়ে গুরুত্বপূর্ণ)
helm upgrade myapp ./mychart
helm upgrade myapp ./mychart -f values.yaml
helm upgrade myapp ./mychart --set replicaCount=10

# রিলিজ দেখা ও আনইনস্টল করা
helm list
helm uninstall myapp
```

### ৭.২ টেমপ্লেট ভ্যালিডেশন ও রিপোজিটরি কমান্ড
```bash
# লোকালি রেন্ডার করা YAML আউটপুট দেখা
helm template ./mychart
helm template myapp ./mychart

# Chart-এ কোনো সিনট্যাক্স বা ফরম্যাট ভুল আছে কিনা চেক করা
helm lint ./mychart

# Chart-এর ডিফল্ট values দেখা
helm show values ./mychart

# এক্সটার্নাল Helm রিপোজিটরি যোগ, আপডেট ও সার্চ করা
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
```

### ৭.৩ Ingress ও ডিবাগিং কমান্ড
```bash
# Ingress দেখা, ডিবাগ ও ডিলিট করা
kubectl get ingress
kubectl describe ingress myapp-ingress
kubectl delete ingress myapp-ingress

# Ingress Controller-এর Pod ও লগ চেক করা
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller

# সার্ভিস সরাসরি লোকালি টেস্ট করা (Ingress বাইপাস করে)
kubectl port-forward svc/myapp-service 8000:80
```

> **K3s নোট:** K3s-এ ডিফল্টভাবে **Traefik** Ingress Controller বিল্ট-ইন থাকে (`kube-system` namespace-এ)। তাই K3s-এ আলাদা করে `ingress-nginx` ইনস্টল না করলেও Ingress কাজ করে।
