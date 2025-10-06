# Next.js DevOps Assessment

---

## Overview

This project demonstrates a professional DevOps workflow for a Next.js application, featuring containerization with Docker, CI/CD automation via GitHub Actions, and deployment on Kubernetes (Minikube).

**Key Features:**
- Containerized Next.js application using Docker best practices
- Automated Docker image build and push to GitHub Container Registry (GHCR) via GitHub Actions
- Kubernetes manifests for Deployment (with replicas and health checks) and Service (NodePort)
- Comprehensive local and cluster deployment instructions

---

## Repository Structure

```
nextjs-devops-assessment/
│
├── app/                   # Next.js application code
├── k8s/                   # Kubernetes manifests
│   ├── deployment.yml
│   └── service.yml
├── .github/workflows/     # GitHub Actions workflow
│   └── docker-publish.yml
├── Dockerfile             # Dockerfile for containerization
├── package.json
├── README.md
└── ...
```

---

## 1️⃣ Prerequisites

- **Node.js** (v18+ recommended)
- **npm** (v9+ recommended)
- **Docker Desktop**
- **Minikube**
- **kubectl**
- **GitHub account** with Personal Access Token (for GHCR authentication if private)

---

## 2️⃣ Local Setup

1. **Clone the repository:**
    ```bash
    git clone https://github.com/aryakdube/nextjs-devops-assessment.git
    cd nextjs-devops-assessment
    ```

2. **Install dependencies:**
    ```bash
    npm install
    ```

3. **Run the application locally:**
    ```bash
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 3️⃣ Dockerization

The application is containerized using a multi-stage build for optimal image size. Node dependencies are installed in the builder stage, and only necessary files are copied to the final image. The container exposes port 3000.

- **Build Docker Image locally:**
    ```bash
    docker build -t nextjs-devops-assessment .
    ```

- **Run Docker Image:**
    ```bash
    docker run -p 3000:3000 nextjs-devops-assessment
    ```
    Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 4️⃣ GitHub Actions Workflow

- **Workflow File:** `.github/workflows/docker-publish.yml`
- **Actions:**
  - Triggered on push to the `main` branch
  - Builds Docker image
  - Pushes image to GitHub Container Registry (GHCR)
  - Tags images as `latest` and with the short commit SHA

**GHCR Image URLs:**
- `ghcr.io/aryakdube/nextjs-devops-assessment:latest`
- `ghcr.io/aryakdube/nextjs-devops-assessment:<short-sha>`

> **Note:** Ensure the repository is public to avoid creating `imagePullSecrets`.

---

## 5️⃣ Kubernetes Deployment (Minikube)

1. **Start Minikube:**
    ```bash
    minikube start --driver=docker
    ```

2. **Apply Deployment:**
    ```bash
    kubectl apply -f k8s/deployment.yml
    ```
    - Deployment includes 2 replicas for high availability
    - **Liveness Probe:** Ensures container restarts if unhealthy
    - **Readiness Probe:** Ensures traffic is sent only to ready pods

3. **Apply Service:**
    ```bash
    kubectl apply -f k8s/service.yml
    ```
    - NodePort service exposes the application outside the cluster
    - Service forwards traffic from host to pod on port 3000

4. **Verify Deployment:**
    ```bash
    kubectl get pods
    kubectl get svc
    ```

5. **Access the Application:**
    - Minikube automatically starts a tunnel for NodePort service:
        ```bash
        minikube service nextjs-service
        ```
      The browser opens automatically with the application.

    - Or access via Minikube IP + NodePort (advanced):
        ```bash
        minikube ip  # e.g., 192.168.49.2
        # URL: http://192.168.49.2:30001
        ```

    > **Note:** On Windows with Docker driver, the direct Minikube IP may not work due to NAT/firewall. Always use the tunnel URL (`127.0.0.1:<port>`).

---

## 6️⃣ Cleaning Up

To delete deployment and service:
```bash
kubectl delete deployment nextjs-deployment
kubectl delete service nextjs-service
minikube stop
```

---
