# NoteStack — Scalable Notes App on Docker + Kubernetes

> A production-style full-stack Notes application demonstrating container orchestration, auto-scaling, and CI/CD pipelines using Docker, Kubernetes (Minikube), and GitHub Actions.

---

## 📐 Architecture

```
                         ┌─────────────────────────────────────────────┐
                         │              Kubernetes Cluster              │
                         │                (Minikube)                    │
                         │                                              │
  Browser ──── :30080 ──►│  ┌─────────────┐     ┌──────────────────┐  │
                         │  │  Frontend   │────►│    Backend       │  │
                         │  │  (nginx)    │     │  (Node/Express)  │  │
                         │  │  2 replicas │     │  2–6 replicas    │  │
                         │  └─────────────┘     │  (HPA managed)   │  │
                         │                      └────────┬─────────┘  │
                         │                               │             │
                         │                      ┌────────▼─────────┐  │
                         │                      │     MongoDB      │  │
                         │                      │  (PVC: 1Gi disk) │  │
                         │                      └──────────────────┘  │
                         └─────────────────────────────────────────────┘

  GitHub ──► GitHub Actions ──► Docker Hub ──► kubectl apply (manual)
```

### Component Breakdown

| Component    | Technology          | Replicas    | Exposed      |
|-------------|---------------------|-------------|--------------|
| Frontend    | nginx (static HTML) | 2           | NodePort 30080 |
| Backend     | Node.js + Express   | 2–6 (HPA)   | ClusterIP    |
| Database    | MongoDB 7           | 1           | ClusterIP    |

---

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JS (served by nginx)
- **Backend:** Node.js 18, Express.js, Mongoose
- **Database:** MongoDB 7
- **Containerization:** Docker (multi-stage builds)
- **Orchestration:** Kubernetes (Minikube for local)
- **CI/CD:** GitHub Actions → Docker Hub
- **Scaling:** Horizontal Pod Autoscaler (HPA)
- **Config:** Kubernetes ConfigMaps + Secrets

---

## 📁 Project Structure

```
notes-app/
├── backend/
│   ├── src/
│   │   ├── index.js          # Express app + MongoDB connection
│   │   ├── models/
│   │   │   └── Note.js       # Mongoose schema
│   │   └── routes/
│   │       └── notes.js      # REST API routes
│   ├── Dockerfile            # Multi-stage production build
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── index.html            # Single-page app
│   ├── Dockerfile            # nginx static server
│   └── nginx.conf            # Reverse proxy to backend
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-secret.yaml        # MongoDB credentials (base64)
│   ├── 02-configmap.yaml     # App environment config
│   ├── 03-mongo-pvc.yaml     # Persistent volume claim
│   ├── 04-mongo-deployment.yaml
│   ├── 05-backend-deployment.yaml
│   ├── 06-frontend-deployment.yaml
│   └── 07-hpa.yaml           # Horizontal Pod Autoscaler
├── .github/
│   └── workflows/
│       └── ci-cd.yml         # GitHub Actions pipeline
├── docker-compose.yml        # Local dev (no Kubernetes needed)
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- [WSL2 (Ubuntu)](https://learn.microsoft.com/en-us/windows/wsl/) on Windows
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with WSL2 backend enabled
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## Phase 1 — Run Locally (No Docker)

```bash
# 1. Install MongoDB locally or use Docker just for Mongo:
docker run -d -p 27017:27017 --name mongo mongo:7-jammy

# 2. Start backend
cd backend
npm install
cp .env.example .env       # Edit MONGO_URI if needed
npm run dev                # Runs on http://localhost:5000

# 3. Open frontend
# Open frontend/index.html in your browser
```

Test your API with curl:
```bash
# Create a note
curl -X POST http://localhost:5000/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","content":"My first note","tags":["test"]}'

# Get all notes
curl http://localhost:5000/notes

# Delete a note (replace ID)
curl -X DELETE http://localhost:5000/notes/<id>
```

---

## Phase 2 — Docker Compose

```bash
# From project root
docker-compose up --build

# App → http://localhost:3000
# API → http://localhost:5000/notes
```

Stop and clean up:
```bash
docker-compose down -v
```

---

## Phase 3 — Kubernetes (Minikube)

### 1. Start Minikube

```bash
minikube start --memory=4096 --cpus=2
minikube addons enable metrics-server   # Required for HPA
```

### 2. Build images inside Minikube (so it can pull them)

```bash
# Point Docker CLI to Minikube's Docker daemon
eval $(minikube docker-env)

# Build images
docker build -t notes-backend:latest ./backend
docker build -t notes-frontend:latest ./frontend
```

> **Important:** Update `image:` in `k8s/05-backend-deployment.yaml` and  
> `k8s/06-frontend-deployment.yaml` to `notes-backend:latest` and  
> `notes-frontend:latest` respectively, and set `imagePullPolicy: Never`.

### 3. Apply all manifests

```bash
kubectl apply -f k8s/
```

### 4. Verify everything is running

```bash
kubectl get all -n notes-app
kubectl get pods -n notes-app        # All should be Running
kubectl get services -n notes-app
kubectl get hpa -n notes-app
```

### 5. Access the app

```bash
minikube service frontend-service -n notes-app
# Opens the app in your browser automatically
```

Or manually:
```bash
minikube ip   # e.g. 192.168.49.2
# Visit http://192.168.49.2:30080
```

---

## Phase 4 — CI/CD with GitHub Actions

### Setup

1. Push this repo to GitHub
2. Add these repository secrets (`Settings → Secrets → Actions`):
   - `DOCKERHUB_USERNAME` — your Docker Hub username
   - `DOCKERHUB_TOKEN` — Docker Hub access token (not password)

3. Update image names in:
   - `k8s/05-backend-deployment.yaml`
   - `k8s/06-frontend-deployment.yaml`

### Workflow

Every push to `main`:
1. ✅ Lint & syntax check
2. 🐳 Build Docker images
3. 📤 Push to Docker Hub with `latest` + commit SHA tags

---

## Phase 5 — Auto Scaling Demo

```bash
# Watch HPA in real time
kubectl get hpa -n notes-app -w

# Watch pods scale
kubectl get pods -n notes-app -w

# Simulate load (in a separate terminal)
kubectl run -i --tty load-generator \
  --image=busybox --restart=Never -n notes-app -- \
  sh -c "while true; do wget -q -O- http://backend-service:5000/notes; done"

# Stop the load generator when done
kubectl delete pod load-generator -n notes-app
```

---

## REST API Reference

| Method | Endpoint          | Description         | Body                                  |
|--------|-------------------|---------------------|---------------------------------------|
| GET    | `/notes`          | Get all notes       | —                                     |
| GET    | `/notes/:id`      | Get single note     | —                                     |
| POST   | `/notes`          | Create a note       | `{ title, content, tags[] }`          |
| PUT    | `/notes/:id`      | Update a note       | `{ title?, content?, tags[]? }`       |
| DELETE | `/notes/:id`      | Delete a note       | —                                     |
| GET    | `/health`         | Health check        | —                                     |

---

## 🔍 Useful kubectl Commands

```bash
# Describe a pod (great for debugging)
kubectl describe pod <pod-name> -n notes-app

# View logs
kubectl logs -f deployment/backend -n notes-app

# Shell into a pod
kubectl exec -it deployment/backend -n notes-app -- sh

# Scale manually
kubectl scale deployment backend --replicas=4 -n notes-app

# Rollout status
kubectl rollout status deployment/backend -n notes-app

# Rollback
kubectl rollout undo deployment/backend -n notes-app
```

---

## 🔐 Security Notes

- MongoDB is only accessible within the cluster (ClusterIP)
- Credentials stored in Kubernetes Secrets (base64 encoded)
- Backend Docker image runs as non-root user
- Multi-stage Docker build — no dev dependencies in production image

---

## 📜 Certificate

This project was built as part of hands-on practice after completing:  
**"Introduction to Containers with Docker, Kubernetes & OpenShift"**  
Issued by: IBM / Coursera

---

## 👤 Author

**Sarvesh Walse**  
[LinkedIn](https://www.linkedin.com/in/sarveshwalse1073/) · [GitHub](https://github.com/Sarveshw10)
