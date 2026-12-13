# Kubernetes (ConfigMap, Secrets & Volume) — ক্লাস নোট (লেসন ৩)

এই গাইডে লেসন ৩-এর সম্পূর্ণ ফোল্ডার অ্যানালাইসিস অনুযায়ী **ConfigMap**, **Secrets**, **Environment Variables (`env` / `envFrom`)**, **Volume Mount (`volumes` ও `volumeMounts`)** এবং **`metadata` / `labels` / `selector`**-এর বিস্তারিত ব্যাখ্যা ও ব্যবহারিক কমান্ড সহজ বাংলায় সাজানো হয়েছে।

---

## ১. ফোল্ডারের ফাইল পরিচিতি (Overview)

এই লেসনের ফোল্ডারে থাকা মূল ফাইলসমূহ:

* `configMap.yml` — সাধারণ কনফিগারেশন ডেটা (`DEBUG: "true"`) রাখার জন্য `nginx-config` ConfigMap।
* `secrets.yml` — পাসওয়ার্ড/সেনসিটিভ ডেটা (Base64 এনকোডেড `username`, `password`) রাখার জন্য `nginx-secret` Secret।
* `create_deployment.yml` — `nginx-config` ConfigMap-কে **Volume** হিসেবে `/etc/nginx/conf.d`-তে মাউন্ট করা Deployment (`nginx-deployment`, `replicas: 3`)।
* `create_service.yml` — Deployment-এর Pod-গুলোতে ট্রাফিক পাঠানোর জন্য `LoadBalancer` Service (`namespace: ostad`, `port: 8088`)।
* `create_pods.yml` — একক Nginx Pod (`nginx-pod`)।
* `1. Command - Class 3.txt` — ক্লাসের কমান্ড ও `env`, `envFrom`, `volumeMounts`, `secretKeyRef`-এর উদাহরণ।
* `#volume_mount_explain.md` ও `#metadata, lavbels, selector : explain.md` — কনসেপ্ট ব্যাখ্যার রেফারেন্স নোট।

---

## ২. ConfigMap বনাম Secret (মূল পার্থক্য)

* **ConfigMap (`cm`):** যেসব কনফিগারেশন বা এনভায়রনমেন্ট ভেরিয়েবল **গোপন বা পাসওয়ার্ড-জাতীয় নয়** (যেমন: `DEBUG: "true"`, `APP_ENV: "production"`), সেগুলো এখানে রাখা হয়।
* **Secret:** যেসব ডেটা **সংবেদনশীল বা পাসওয়ার্ড-জাতীয়** (যেমন: Database Password, `APP_KEY`, API Token), সেগুলো Base64 এনকোডেড ফরম্যাটে এখানে রাখা হয়।

---

## ৩. ConfigMap তৈরি ও ব্যবহার (`configMap.yml`)

### ৩.১ YAML কনফিগারেশন (`configMap.yml`)
```yaml
apiVersion: v1                   # ConfigMap-এর জন্য API ভার্সন
kind: ConfigMap                  # রিসোর্সের ধরন = ConfigMap
metadata:
  name: nginx-config             # ConfigMap-এর নাম
  # namespace: my-namespace      # ঐচ্ছিক: না দিলে default namespace ব্যবহার হবে

data:
  DEBUG: "true"                  # Key-Value আকারে কনফিগারেশন ডেটা
```

### ৩.২ ConfigMap রান ও যাচাই (Verification)
```bash
# ConfigMap তৈরি করা ('ostad' namespace-এ)
kubectl apply -f configMap.yml -n ostad

# ConfigMap তালিকা দেখা (cm = ConfigMap)
kubectl get cm -n ostad

# ConfigMap ডিলিট করা
kubectl delete cm nginx-config -n ostad
```

---

## ৪. Deployment-এ ConfigMap ও Env ব্যবহারের ৩টি উপায়

### ৪.১ উপায় ১: ConfigMap-কে Volume হিসেবে মাউন্ট করা (`create_deployment.yml`)

এভাবে করলে ConfigMap-এর প্রতিটি `key` কন্টেইনারের ভেতরে একটি **ফাইল** হিসেবে তৈরি হয়।

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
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
      - name: nginx-container
        image: nginx:latest
        ports:
        - containerPort: 80
        volumeMounts:                    # কন্টেইনারের ভেতরে কোথায় মাউন্ট হবে
        - name: config-volume            # Volume-এর নাম (নিচের volumes-এর সাথে মিলতে হবে)
          mountPath: /etc/nginx/conf.d   # কন্টেইনারের ভেতরের ফোল্ডার পাথ

      volumes:                           # কন্টেইনারের বাইরে থেকে কোন সোর্স আসবে
      - name: config-volume              # উপরের volumeMounts-এর নামের সাথে মিলতে হবে
        configMap:
          name: nginx-config             # কোন ConfigMap ফাইল থেকে ডেটা আসবে
```

#### Volume ও VolumeMount কীভাবে কাজ করে?
| অংশ | কী নির্দেশ করে | কাজ |
| :--- | :--- | :--- |
| **`ConfigMap (nginx-config)`** | Key-Value ডেটা | প্রতিটি Key একটি ফাইল এবং Value তার ভেতরের টেক্সট হয়ে যায় |
| **`volumes`** | সোর্স (কোথা থেকে আসবে) | `nginx-config` ConfigMap থেকে ডেটা সংগ্রহ করে |
| **`volumeMounts`** | গন্তব্য (কোথায় যাবে) | কন্টেইনারের `/etc/nginx/conf.d` ফোল্ডারে ফাইলগুলো বসিয়ে দেয় |

```
ConfigMap (nginx-config: DEBUG="true")
     │
     ▼ (volume: config-volume)
কন্টেইনারের ভেতরে মাউন্ট হয়:
     └──► /etc/nginx/conf.d/DEBUG   (ভেতরের লেখা: true)
```

> **সতর্কতা (গুরুত্বপূর্ণ):** Nginx `/etc/nginx/conf.d` ফোল্ডারের ভেতরে `.conf` এক্সটেনশনযুক্ত ফাইল আশা করে। `DEBUG` কোনো বৈধ `.conf` ফাইল নয়। আসল Nginx কনফিগ ওভাররাইড করতে চাইলে ConfigMap-এ এভাবে `.conf` ফাইল দিন:
> ```yaml
> data:
>   custom.conf: |
>     server {
>       listen 80;
>       location / {
>         return 200 'Hello from ConfigMap!';
>       }
>     }
> ```

---

### ৪.২ উপায় ২: Deployment-এ সরাসরি `env` ভেরিয়েবল দেওয়া

কোনো আলাদা ConfigMap ফাইল ছাড়াই সরাসরি Deployment-এর `containers` সেকশনে `env:` যোগ করা যায়:

```yaml
        env:
        - name: ENVIRONMENT
          value: "production"
        - name: APP_VERSION
          value: "v1"
```

---

### ৪.৩ উপায় ৩: `envFrom` দিয়ে পুরো ConfigMap/Secret একসাথে লোড করা

যদি ফাইল/ভলিউম হিসেবে মাউন্ট না করে সরাসরি **Environment Variable** হিসেবে পুরো ConfigMap বা Secret লোড করতে চান, তাহলে `volumes` ছাড়াই `envFrom:` ব্যবহার করুন:

```yaml
        envFrom:
        - configMapRef:          # ConfigMap-এর সব ভেরিয়েবল একসাথে লোড করবে
            name: nginx-config-env
        - secretRef:             # (ঐচ্ছিক) Secret-এর সব ভেরিয়েবল একসাথে লোড করবে
            name: nginx-secret-env
```

---

## ৫. Secret তৈরি ও ব্যবহার (`secrets.yml`)

### ৫.১ YAML কনফিগারেশন (`secrets.yml`)
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nginx-secret
type: Opaque                  # সাধারণ Secret-এর জন্য ডিফল্ট টাইপ
data:
  username: dXNlcm5hbWU=      # Base64 এনকোডেড 'username'
  password: cGFzc3dvcmQ=      # Base64 এনকোডেড 'password'
```

> **টিপস:** Base64 হাতে এনকোড না করে সরাসরি কমান্ড লাইন দিয়েও Secret তৈরি করা যায়:
> ```bash
> kubectl create secret generic my-secret \
>   --from-literal=username=username \
>   --from-literal=password=password
> ```
> অথবা Linux টার্মিনালে Base64 এনকোড/ডিকোড করতে:
> ```bash
> echo -n 'password' | base64
> echo 'cGFzc3dvcmQ=' | base64 --decode
> ```

### ৫.২ Deployment-এ Secret থেকে নির্দিষ্ট Key ব্যবহার (`secretKeyRef`)
```yaml
        env:
        - name: APP_USERNAME          # কন্টেইনারের ভেতরের env নাম (যেকোনো নাম হতে পারে)
          valueFrom:
            secretKeyRef:
              name: nginx-secret      # Secret-এর metadata.name
              key: username           # Secret-এর data সেকশনের key

        - name: APP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: nginx-secret
              key: password
```

### ৫.৩ Secret রান ও যাচাই (Verification)
```bash
# Secret তৈরি করা
kubectl apply -f secrets.yml

# Secret-এর তালিকা দেখা
kubectl get secrets

# Secret ডিলিট করা
kubectl delete secret nginx-secret
```

---

## ৬. এক নজরে `metadata`, `name`, `labels` ও `selector`

YAML ফাইলে এই ৪টি শব্দের ভূমিকা প্রায়ই গুলিয়ে যায়—সহজ তুলনাটি মনে রাখুন:

| শব্দ | সহজ তুলনা | কাজ ও নিয়ম |
| :--- | :--- | :--- |
| **`metadata`** | রিসোর্সের **আইডি কার্ড** | এর ভেতরে রিসোর্সের `name`, `labels`, `namespace` ইত্যাদি থাকে |
| **`name`** | আইডি কার্ডের **নাম** | একই namespace-এর ভেতরে অবশ্যই ইউনিক হতে হবে |
| **`labels`** | আইডি কার্ডের **ট্যাগ/স্টিকার** | `app: nginx`-এর মতো Key-Value ট্যাগ, যা দিয়ে রিসোর্সকে গ্রুপ করা হয় |
| **`selector`** | **ফিল্টার / খোঁজার মাধ্যম** | Deployment বা Service এই ফিল্টার দিয়ে নির্দিষ্ট `labels`-যুক্ত Pod খুঁজে বের করে |

> **নোট:** YAML-এ `level` নামে কোনো Kubernetes কীওয়ার্ড নেই—এটি দিয়ে মূলত YAML-এর **Indentation / Hierarchy** (কোন লাইনের নিচে কত স্পেস দিয়ে কোন কী বসবে) বোঝানো হয়।
