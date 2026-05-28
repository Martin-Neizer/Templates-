# GKE + Cloud SQL — YAML Template Reference
Martin Neizer — ACE Study Path

---

## How to Use

Copy the templates below, replace the VALUES IN CAPS, and apply with `kubectl apply -f filename.yaml`.

**Values you always change:**
- `PROJECT_ID` → your GCP project (e.g. `gcp-practice-491400`)
- `REGION` → where your resources live (e.g. `us-central1`)
- `INSTANCE_NAME` → your Cloud SQL instance name (e.g. `luffy`)
- `IMAGE_PATH` → your full Artifact Registry image path

---

## 1. Backend Deployment

**What it does:** Creates a pod with two containers — your Flask API and the Cloud SQL Auth Proxy sidecar. The proxy handles Cloud SQL authentication so your app never touches credentials directly.

**Key fields:**
- `serviceAccountName` — links pod to KSA for Workload Identity
- `env` — injects DB credentials as environment variables at runtime
- `livenessProbe` — Kubernetes checks `/health` every 10s; restarts container if it fails
- `cloud-sql-proxy args` — instance connection name format: `PROJECT:REGION:INSTANCE`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend          # Must match template labels below
  template:
    metadata:
      labels:
        app: backend        # Must match selector above
    spec:
      serviceAccountName: ksa-sa   # KSA for Workload Identity
      containers:
      - name: backend
        image: REGION-docker.pkg.dev/PROJECT_ID/REPO/IMAGE:TAG
        ports:
        - containerPort: 8080
        env:
        - name: DB_USER
          value: "DB_USERNAME"
        - name: DB_PASS
          value: "DB_PASSWORD"
        - name: DB_NAME
          value: "DATABASE_NAME"
        livenessProbe:
          httpGet:
            path: /health   # Must exist as a route in your app
            port: 8080
          initialDelaySeconds: 10  # Wait before first check
          periodSeconds: 10        # Check every 10 seconds
      - name: cloud-sql-proxy
        image: gcr.io/cloud-sql-connectors/cloud-sql-proxy:2.0.0
        args:
        - "--structured-logs"
        - "PROJECT_ID:REGION:INSTANCE_NAME"  # Instance connection name
```

---

## 2. Backend Service (ClusterIP)

**What it does:** Exposes backend pods internally within the cluster. Other pods reach it by DNS name (`backend-service`). Never accessible from outside the cluster.

**Key fields:**
- `selector: app: backend` — must match pod labels in the Deployment exactly
- `port: 80` — what callers use (e.g. `http://backend-service/crew`)
- `targetPort: 8080` — what the container actually listens on
- `type: ClusterIP` — internal only, no external IP assigned

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend          # Must match pod labels exactly
  ports:
  - port: 80              # Callers use this port
    targetPort: 8080      # Container listens on this port
  type: ClusterIP         # Internal only
```

---

## 3. Frontend Deployment

**What it does:** Creates a pod with one container — your frontend Flask app. No Auth Proxy needed because the frontend doesn't talk to Cloud SQL, only to the backend over HTTP.

**Key fields:**
- No `serviceAccountName` — frontend doesn't need GCP identity
- No `env` vars — no DB credentials needed
- One container only — no sidecar

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: REGION-docker.pkg.dev/PROJECT_ID/REPO/IMAGE:TAG
        ports:
        - containerPort: 8080
```

---

## 4. Frontend Service (LoadBalancer)

**What it does:** Exposes frontend pods externally. GCP provisions a public IP. External traffic hits this IP and gets routed to frontend pods.

**Key fields:**
- `type: LoadBalancer` — GCP creates an external IP automatically
- `port: 80` — users hit this (standard HTTP)
- `targetPort: 8080` — container listens on this

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer      # GCP assigns external IP
```

---

## 5. Flask App Templates

### Backend app.py

Connects to Cloud SQL via Auth Proxy (`127.0.0.1:3306`), queries the crew table, returns JSON. Includes `/health` endpoint for the liveness probe.

```python
from flask import Flask, jsonify
import mysql.connector
import os

app = Flask(__name__)

@app.route('/crew')
def get_crew():
    conn = mysql.connector.connect(
        host='127.0.0.1',          # Auth Proxy — never the real SQL IP
        user=os.environ.get('DB_USER'),
        password=os.environ.get('DB_PASS'),
        database=os.environ.get('DB_NAME')
    )
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM crew')
    rows = cursor.fetchall()
    conn.close()
    return jsonify(rows)

@app.route('/health')
def health():
    return 'OK', 200              # 200 = Kubernetes sees pod as healthy

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### Frontend app.py

Calls backend service by DNS name. Returns whatever the backend returns.

```python
from flask import Flask
import requests

app = Flask(__name__)

@app.route('/')
def index():
    response = requests.get('http://backend-service/crew')
    return response.text          # Kubernetes DNS resolves backend-service

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

### requirements.txt (backend)

```
flask
mysql-connector-python
```

### requirements.txt (frontend)

```
flask
requests
```

---

## 6. Dockerfile (same for both)

```dockerfile
FROM python:3.11-slim      # Small Python base image
WORKDIR /app               # All commands run from /app
COPY requirements.txt .    # Copy deps list first (Docker cache efficiency)
RUN pip install -r requirements.txt
COPY app.py .              # Copy app code
CMD ["python", "app.py"]   # Run the app
```

---

## 7. Build & Push Commands

Image path format: `REGION-docker.pkg.dev/PROJECT_ID/REPO_NAME/IMAGE_NAME:TAG`

```bash
# Authenticate Docker to Artifact Registry (one time per session)
gcloud auth configure-docker REGION-docker.pkg.dev

# Create repository (one time only)
gcloud artifacts repositories create REPO_NAME \
  --repository-format=docker \
  --location=REGION

# Build image (run from directory containing Dockerfile)
docker build -t REGION-docker.pkg.dev/PROJECT_ID/REPO/IMAGE:TAG .

# Push image to Artifact Registry
docker push REGION-docker.pkg.dev/PROJECT_ID/REPO/IMAGE:TAG
```

---

## 8. Workload Identity Setup

Always in this order:

```bash
# 1. Create GSA (GCP Service Account)
gcloud iam service-accounts create GSA_NAME

# 2. Grant GSA the role it needs
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=serviceAccount:GSA_NAME@PROJECT_ID.iam.gserviceaccount.com \
  --role=roles/cloudsql.client

# 3. Create KSA (Kubernetes Service Account)
kubectl create serviceaccount KSA_NAME

# 4. Bind KSA to GSA
gcloud iam service-accounts add-iam-policy-binding \
  GSA_NAME@PROJECT_ID.iam.gserviceaccount.com \
  --member=serviceAccount:PROJECT_ID.svc.id.goog[default/KSA_NAME] \
  --role=roles/iam.workloadIdentityUser

# 5. Annotate KSA — tells it which GSA to impersonate
kubectl annotate serviceaccount KSA_NAME \
  iam.gke.io/gcp-service-account=GSA_NAME@PROJECT_ID.iam.gserviceaccount.com

# Remove annotation (add - at end of key, no value)
kubectl annotate serviceaccount KSA_NAME iam.gke.io/gcp-service-account-
```

---

## 9. Diagnostic Commands

Always in this order:

```bash
# Step 1 — See pod status and restart count
kubectl get pods

# Step 2 — See events and probe failures
kubectl describe pod POD_NAME

# Step 3 — See app output and errors
kubectl logs POD_NAME -c CONTAINER_NAME

# Exec into a pod
kubectl exec -it POD_NAME -c CONTAINER_NAME -- bash
kubectl exec -it POD_NAME -- sh        # if bash not available

# Check service endpoints (selector match)
kubectl describe service SERVICE_NAME
kubectl get pods --show-labels

# Check KSA annotation
kubectl get serviceaccount KSA_NAME -o yaml

# Rollback a deployment
kubectl rollout undo deployment/DEPLOYMENT_NAME

# Scale a deployment
kubectl scale deployment DEPLOYMENT_NAME --replicas=3

# Patch Cloud SQL authorized networks
gcloud sql instances patch INSTANCE_NAME --authorized-networks=YOUR_IP
```

---

## 10. Full Cleanup

```bash
kubectl delete deployment backend frontend
kubectl delete service backend-service frontend-service
gcloud container clusters delete CLUSTER_NAME --zone=ZONE --quiet
gcloud sql instances delete INSTANCE_NAME --quiet
gcloud iam service-accounts delete GSA_NAME@PROJECT_ID.iam.gserviceaccount.com --quiet
gcloud artifacts repositories delete REPO_NAME --location=REGION --quiet
rm -rf ~/backend ~/frontend
rm ~/backend-deployment.yaml ~/backend-service.yaml ~/frontend-deployment.yaml ~/frontend-service.yaml
```

---

## 11. Quick Reference

| Topic | Remember |
|-------|----------|
| `ClusterIP` | Internal only. Stable DNS name inside cluster. Load balances across all matching pods. |
| `LoadBalancer` | External IP assigned by GCP. Use for user-facing services. |
| `selector` | Must match pod labels exactly. Wrong selector = no endpoints = connection failure. |
| Auth Proxy | Sidecar container. App connects to `127.0.0.1:3306`. Proxy handles Cloud SQL auth. |
| Workload Identity | Pod → KSA → GSA → GCP API. No key files ever. |
| `livenessProbe` | Restarts container if health check fails. Check Events in `kubectl describe`. |
| 403 on proxy | GSA missing IAM role on resource — NOT a WI chain problem. |
| WI broken | Annotation missing → pod loses identity → proxy 403. |
| Pod recovery | Deployment controller maintains replica count. Delete pod → it comes back. |
| Health check IPs | `130.211.0.0/22` and `35.191.0.0/16` — must be allowed in firewall for LB. |
| Diagnostic order | `kubectl get pods` → `kubectl describe pod` → `kubectl logs` |
| `kubectl patch` | Updates a specific field on an existing resource |
