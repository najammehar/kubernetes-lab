# 🚀 Kubernetes Lab - React Application

A DevOps assignment demonstrating Docker containerization and Kubernetes deployment of a React application.

## 🎯 Quick Start

### 1. Build Docker Image
```bash
docker build -t kube-lab-app:v1 .
```

### 2. Test Locally with Docker
```bash
docker run -d -p 8080:8080 kube-lab-app:v1
```
Open: http://localhost:8080

### 3. Deploy to Kubernetes
```bash
# Enable Kubernetes in Docker Desktop first
kubectl apply -f k8s/
```

### 4. Access the App
Open: http://localhost:30080

## 📖 Complete Lab Guide

See **[KUBERNETES-LAB-GUIDE.md](./KUBERNETES-LAB-GUIDE.md)** for detailed step-by-step instructions covering all 10 tasks.

## 📁 Project Structure

```
assignment-project/
├── src/                    # React source code
├── k8s/                    # Kubernetes manifests
│   ├── deployment.yaml     # Working deployment
│   ├── service.yaml        # NodePort service
│   └── deployment-broken.yaml  # For debugging exercise
├── .github/workflows/      # CI/CD pipeline
├── Dockerfile              # Multi-stage Docker build
└── package.json            # Node.js dependencies
```

## 🛠️ Technologies

- **Frontend**: React + Vite
- **Container**: Docker (multi-stage build with nginx)
- **Orchestration**: Kubernetes (local cluster)
- **CI/CD**: GitHub Actions

## 🧹 Cleanup

```bash
kubectl delete -f k8s/
docker rmi kube-lab-app:v1
```

## 📚 Assignment Tasks

1. ✅ Clone/Setup starter app
2. ✅ Build and test Docker image
3. ✅ Push to GitHub
4. ✅ Create Kubernetes manifests
5. ✅ Enable local Kubernetes
6. ✅ Load Docker image
7. ✅ Deploy to Kubernetes
8. ✅ Access the application
9. ✅ Debug broken deployment
10. ✅ GitHub Actions CI pipeline

---

**For detailed instructions, see [KUBERNETES-LAB-GUIDE.md](./KUBERNETES-LAB-GUIDE.md)**
