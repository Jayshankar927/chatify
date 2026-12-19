# Real-Time Chat Application (Chatify)

A full-stack, scalable, real-time direct messaging web application engineered with modern DevOps practices—from multi-stage Dockerization and local Kubernetes horizontal scaling to automated CI/CD pipelines, serverless cloud hosting, and Prometheus/Grafana observability.

---

## ✨ Features

### Core & Real-Time Features
* **JWT Authentication & Persistent Sessions:** Secure registration and login with `bcryptjs` password hashing, unique email/username validation, strong password enforcement, and persistent sessions via JWT.
* **Private Direct Messaging (1-on-1):** Real-time messaging over authenticated WebSockets (`wss://` / `ws://`) backed by **Redis Pub/Sub** for horizontal scaling across multiple backend instances.
* **Message Persistence & History:** All messages and user accounts are stored persistently in **PostgreSQL** with indexed participant queries.
* **Real-Time Online Presence:** Live online/offline indicators (green/red badges) tracked via Redis Sets (`online_users`) and broadcasted via Redis Pub/Sub on WebSocket connect/disconnect events.
* **Live Typing Indicators:** Transient, zero-database-write typing status events (`TYPING_STATUS`) with animated header indicators and automatic inactivity timeouts.
* **User Search & Recent Conversations:** Search existing users by username and view a dynamically sorted sidebar of recent conversation partners with message snippets.

### UI/UX Enhancements
* **Mobile-Responsive Layout:** Dynamic viewport height (`100dvh`), single-view mobile toggling with back navigation (`←`), and responsive message bubble sizing.
* **Visual Polish:** Distinct left/right message bubble alignment, custom date dividers (`Today`, `Yesterday`, or formatted dates), formatted timestamps (`toLocaleTimeString()`), active chat partner highlighting, hidden scrollbars (`.no-scrollbar`), and a floating scroll-to-bottom button.

---

## 🏗️ Tech Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS | Fast SPA UI with responsive chat dashboard |
| **Backend** | Node.js, Express, TypeScript, `ws` | REST API, JWT auth, WebSocket server, `/healthz` & `/metrics` |
| **Database** | PostgreSQL (`pg`) / **Neon** (Cloud) | Persistent storage for users and chat history |
| **Pub/Sub & Presence** | Redis (`ioredis`) / **Upstash** (Cloud) | Cross-instance message broker, typing events, online presence |
| **Web Server / Proxy** | Nginx | Lightweight static asset serving & SPA routing |
| **Containerization** | Docker & Docker Compose | Multi-stage builds, non-root execution, local orchestration |
| **Orchestration** | Kubernetes (Minikube) | Declarative manifests, health probes, horizontal pod scaling |
| **CI/CD** | GitHub Actions & Docker Hub | Automated builds, type checks, image publishing, auto-deploy hooks |
| **Monitoring** | Prometheus & Grafana (`prom-client`) | Custom metrics scraping, dashboards, latency & socket tracking |
| **Cloud Hosting** | Vercel (Frontend) & Render (Backend) | Zero-cost production deployment with automatic SSL/TLS |

---

## 📂 Project Structure

```text
chat-devops-app/
├── .github/
│   └── workflows/
│       ├── ci.yml                # Automated type-check & build validation on PRs
│       └── cd.yml                # Multi-stage Docker build, push & Render deploy hook
├── k8s/                          # Local Kubernetes manifests
│   ├── configmap.yaml
│   ├── secrets.example.yaml
│   ├── postgres.yaml
│   ├── redis.yaml
│   ├── backend.yaml
│   └── frontend.yaml
├── monitoring/                   # Observability configuration
│   ├── prometheus.yml
│   └── grafana/
│       └── provisioning/
│           └── datasources/
│               └── prometheus.yml
├── scripts/
│   └── init-db.sql               # PostgreSQL schema & indexes
├── src/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── config/           # db.ts, redis.ts, metrics.ts
│   │   │   ├── handlers/         # auth.ts, users.ts
│   │   │   ├── middleware/       # auth.ts (JWT verification)
│   │   │   ├── utils/            # auth.ts (token helpers)
│   │   │   └── app.ts            # Express & WebSocket entrypoint
│   │   ├── Dockerfile            # Multi-stage production build (USER node)
│   │   ├── .dockerignore
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── frontend/
│       ├── src/
│       │   ├── components/       # AuthForm.tsx, ChatDashboard.tsx
│       │   ├── context/          # AuthContext.tsx
│       │   ├── App.tsx
│       │   ├── index.css
│       │   └── main.tsx
│       ├── Dockerfile            # Multi-stage React + Nginx build
│       ├── nginx.conf
│       ├── .dockerignore
│       └── package.json
├── .env.example
├── .gitignore
├── docker-compose.yml            # Full stack + Prometheus + Grafana
└── README.md
```

---

## 🚀 Getting Started (Local Development)

### Prerequisites
* [Docker](https://www.docker.com/) & Docker Compose
* [Node.js](https://nodejs.org/) v20+ (optional, for running outside Docker)
* [Minikube](https://minikube.sigs.k8s.io/) & `kubectl` (optional, for Kubernetes practice)

### 1. Environment Variables
Create a `.env` file in the project root directory based on `.env.example`:

```env
PORT=5000
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_postgres_password
POSTGRES_DB=chatify_db
REDIS_PASSWORD=your_secure_redis_password
JWT_SECRET=your_super_secret_jwt_key_at_least_32_chars_long
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin
```

### 2. Run the Full Stack with Docker Compose
Build and start PostgreSQL, Redis, Backend, Frontend, Prometheus, and Grafana:

```bash
docker compose up --build -d
```

Verify all containers are running and healthy:

```bash
docker compose ps
```

### 3. Access Local Services
| Service | URL | Notes |
| :--- | :--- | :--- |
| **Frontend UI** | `http://localhost:8080` | Served via Nginx |
| **Backend Health** | `http://localhost:5000/healthz` | Checks Postgres & Redis connectivity |
| **Backend Metrics** | `http://localhost:5000/metrics` | Prometheus scrape endpoint |
| **Prometheus UI** | `http://localhost:9090` | Targets & PromQL queries |
| **Grafana UI** | `http://localhost:3000` | Default: `admin` / `admin` |

### 4. Running Without Docker (App Dev Mode)
Start only the databases in Docker, then run backend and frontend with hot reload:

```bash
# Start Postgres & Redis
docker compose up -d postgres redis

# Terminal 1: Backend
cd src/backend
npm install
npm run dev

# Terminal 2: Frontend
cd src/frontend
npm install
npm run dev
```

---

## ☸️ Local Kubernetes & Horizontal Scaling

Spin up a local cluster using Minikube and deploy the declarative manifests:

```bash
minikube start --driver=docker
eval $(minikube docker-env)

# Build local images inside Minikube
docker build -t chat-backend:v1 ./src/backend
docker build -t chat-frontend:v1 ./src/frontend

# Create Kubernetes Secret securely (without committing secrets)
kubectl create secret generic app-secrets \
  --from-literal=POSTGRES_PASSWORD="your_secure_postgres_password" \
  --from-literal=REDIS_PASSWORD="your_secure_redis_password" \
  --from-literal=DATABASE_URL="postgresql://postgres:your_secure_postgres_password@postgres-service:5432/chatify_db" \
  --from-literal=REDIS_URL="redis://:your_secure_redis_password@redis-service:6379" \
  --dry-run=client -o yaml | kubectl apply -f -

# Apply manifests
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/backend.yaml
kubectl apply -f k8s/frontend.yaml

# Scale backend to 3 replicas to test Redis Pub/Sub cross-pod sync
kubectl scale deployment backend-deployment --replicas=3
kubectl get pods -l app=backend -w
```

Port-forward services locally:

```bash
kubectl port-forward svc/backend-service 5000:5000 &
kubectl port-forward svc/frontend-service 8080:80 &
```

---

## 🔌 API & WebSocket Protocol

### REST Endpoints
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/healthz` | Public | Container, Postgres, and Redis health check |
| `GET` | `/metrics` | Public | Prometheus time-series metrics |
| `POST` | `/api/auth/register` | Public | Register user (unique username/email, strong password) |
| `POST` | `/api/auth/login` | Public | Authenticate user & issue JWT |
| `GET` | `/api/auth/me` | Bearer JWT | Verify active session & fetch user profile |
| `GET` | `/api/users/search?q=` | Bearer JWT | Search users by username |
| `GET` | `/api/users/conversations` | Bearer JWT | Fetch recent chat partners & last message |
| `GET` | `/api/messages/:userId` | Bearer JWT | Load direct message history with a user |

### WebSocket Events (`/ws?token=<JWT>`)
* **Send Message:** `{ "recipientId": "<uuid>", "text": "Hello!" }`
* **Typing Indicator:** `{ "type": "TYPING_STATUS", "recipientId": "<uuid>", "isTyping": true }`
* **Initial Online List (Server → Client):** `{ "type": "ONLINE_USERS_LIST", "userIds": [...] }`
* **Presence Update (Server → Client):** `{ "type": "USER_PRESENCE", "userId": "<uuid>", "status": "online" | "offline" }`

---

## 📊 Observability (Prometheus & Grafana)

Custom metrics exposed via `prom-client` at `/metrics`:
* `chat_connected_clients_total` *(Gauge)* — Active WebSocket connections.
* `chat_messages_processed_total` *(Counter)* — Total messages received and broadcasted.
* `http_request_duration_seconds` *(Histogram)* — HTTP request latency by method, route, and status code.
* Default Node.js runtime metrics (memory heap, CPU, event loop).

**Useful PromQL Queries:**
```promql
# Active WebSockets
chat_connected_clients_total

# Message throughput per minute
rate(chat_messages_processed_total[1m])

# P95 HTTP request latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
```

---

## 🔄 CI/CD Pipeline

1. **Continuous Integration (`ci.yml`):** Triggers on pull requests and non-`main` pushes to install dependencies, type-check TypeScript, and run production builds for both backend and frontend.
2. **Continuous Delivery (`cd.yml`):** Triggers on merges/pushes to `main`:
   * Builds multi-stage Docker images for `chat-backend` and `chat-frontend`.
   * Pushes images tagged with `:latest` and `:<git-sha>` to Docker Hub.
   * Fires `RENDER_DEPLOY_HOOK` to trigger a zero-downtime rolling update on Render.
   * Vercel automatically rebuilds and serves the updated frontend via its Edge CDN.

### Required GitHub Repository Secrets
* `DOCKERHUB_USERNAME`
* `DOCKERHUB_TOKEN`
* `RENDER_DEPLOY_HOOK`
* `PROD_DATABASE_URL` *(Neon PostgreSQL with `?sslmode=require`)*
* `PROD_REDIS_URL` *(Upstash Redis with `rediss://` TLS)*