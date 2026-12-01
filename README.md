# Kanban Dashboard — Automated CI/CD Deployment with Docker & Jenkins

A React + Vite Kanban task management web application containerized with a multi-stage, non-root Docker image and automatically deployed to AWS EC2 via a Jenkins CI/CD pipeline with GitHub webhooks, health checks, automatic rollback, and Blue-Green zero-downtime switching.

---

## Live Links & Repositories
* **GitHub Repository:** `https://github.com`
* **Docker Hub Registry:** `https://docker.com`
* **Live Application (AWS EC2):** `http://15.206.62.154/`

---

## Architecture & CI/CD Workflow

```text
Developer Push (GitHub main)
        │
        ▼  (GitHub Webhook → Elastic IP:8080/github-webhook/)
Jenkins Pipeline (AWS EC2 - Amazon Linux 2023)
  ├── 1. Checkout Source Code
  ├── 2. Multi-Stage Docker Build & Tag (:<BUILD_NUMBER> & :<GIT_SHA>)
  ├── 3. Push Immutable Tags to Docker Hub
  ├── 4. Blue-Green Deploy to Inactive Slot (8081 / 8082)
  └── 5. Health Check (Docker HEALTHCHECK + HTTP 200 Probe)
          ├── PASS ──▶ Reload Nginx Upstream & Stop Old Container
          └── FAIL ──▶ Automatic Rollback to Last Healthy Image
```

---

## Repository Structure

```text
├── src/                  # React + Vite application source code
├── public/               # Static assets
├── Dockerfile            # Multi-stage build (Node builder → non-root Nginx runtime)
├── .dockerignore         # Excludes node_modules, .git, and .env files from build context
├── Jenkinsfile           # Declarative CI/CD pipeline with health checks & rollback
├── package.json          # Project dependencies and build scripts
└── README.md             # Project documentation
```

---

## Local Development Setup

### Prerequisites
* Node.js (v18+ recommended) and `npm`
* Docker (optional, for local container testing)

### Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com.git
   cd kanban-dashboard
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser. *(No `.env` configuration is required; board state is stored locally in the browser.)*

---

## Docker Containerization & Security

The `Dockerfile` uses a multi-stage build to compile static assets and serve them via a lightweight, hardened Nginx container:
* **Non-Root Execution:** Runs under the unprivileged `nginx` user (`uid=101`, `gid=101`).
* **Minimal Image Footprint:** Final runtime image is ~91.5 MB with build tools stripped out.
* **Secret Hygiene:** `.dockerignore` blocks sensitive files, verified with `aquasec/trivy` secret scanning and `docker history`.
* **Built-in Health Check:** Probes `http://localhost:8080/` every 30s to verify container health.

### Build & Run Locally with Docker
```bash
# Build the image
docker build -t kanban:local .

# Run with resource limits on port 3000
docker run -d --name kanban-app \
  --memory="256m" --cpus="0.5" \
  -p 3000:8080 kanban:local

# Verify container health and HTTP response
docker ps
curl -I http://localhost:3000
```

---

## CI/CD Pipeline & Deployment Features

1. **Automated Webhook Triggers:** Pushing to the `main` branch sends a payload to the EC2 instance's static Elastic IP (`http://15.206.62.154/`), triggering a new Jenkins build automatically.
2. **Immutable Versioning:** Every build pushes two traceable tags to Docker Hub (`manjusriarjunan/kanban:<BUILD_NUMBER>` and `manjusriarjunan/kanban:<SHORT_SHA>`), avoiding mutable `:latest` tags.
3. **Resource Constraints:** Production containers run with strict CPU (`--cpus="0.5"`) and memory (`--memory="256m"`) limits to protect host stability.
4. **Blue-Green Zero-Downtime Deployment:** An Nginx reverse proxy routes port `80` traffic to the active slot (`kanban-blue` on `8081` or `kanban-green` on `8082`). New builds start on the inactive slot, pass health checks, reload Nginx seamlessly, and tear down the old container.
5. **Automated Rollback:** If a newly deployed container fails Docker's `HEALTHCHECK` or returns a non-`200` HTTP status, the `post { failure }` stage automatically restores the previous healthy release.