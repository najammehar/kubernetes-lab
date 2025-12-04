# 🚀 Kubernetes Beginner Lab Challenge

A hands-on DevOps assignment to deploy a React application to a local Kubernetes cluster.

## 📋 Project Overview

This project demonstrates:
- Building and containerizing a React application with Docker
- Writing Kubernetes manifests (Deployment & Service)
- Deploying to a local Kubernetes cluster (Docker Desktop or Minikube)
- GitHub version control and CI/CD with GitHub Actions
- Troubleshooting Kubernetes deployments

## 🎯 Learning Objectives

✔ Work with local Kubernetes clusters  
✔ Build and tag Docker images  
✔ Understand Deployments and Services  
✔ Apply Kubernetes manifests  
✔ Use GitHub for version control and CI  
✔ Troubleshoot basic Kubernetes issues  

---

## 📚 Lab Tasks Walkthrough

### **Task 1 — Project Setup** ✅

This is a React + Vite application ready for Kubernetes deployment.

**Folder structure:**
```
assignment-project/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── assets/
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── deployment-broken.yaml (for Task 9)
├── .github/
│   └── workflows/
│       └── ci.yml
├── Dockerfile
├── .dockerignore
├── package.json
└── README.md
```

---

### **Task 2 — Build and Test Docker Image** 🐳

#### Build the Docker image:
```bash
docker build -t kube-lab-app:v1 .
```

This uses a multi-stage build:
- **Stage 1**: Builds the React app using Node.js
- **Stage 2**: Serves the static files using nginx on port 8080

#### Test locally:
```bash
docker run -d -p 8080:8080 --name kube-lab-test kube-lab-app:v1
```

#### Verify in browser:
Open http://localhost:8080

You should see: **"Hello from Kubernetes! 🚀"**

#### Stop the test container:
```bash
docker stop kube-lab-test
docker rm kube-lab-test
```

---

### **Task 3 — Push to GitHub** 📤

#### Initialize Git (if not already done):
```bash
git init
git add .
git commit -m "Initial commit: Kubernetes lab setup"
```

#### Create a GitHub repository and push:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

#### Verify `.gitignore` includes:
- `node_modules/`
- `dist/`
- `.env`

---

### **Task 4 — Kubernetes Manifests** ☸️

Already created in the `k8s/` folder:

#### `deployment.yaml`:
- **Deployment name**: `kube-lab-deployment`
- **Replicas**: 2
- **Image**: `kube-lab-app:v1` (local)
- **Container port**: 8080
- **ImagePullPolicy**: `Never` (uses local image)

#### `service.yaml`:
- **Service name**: `kube-lab-service`
- **Type**: `NodePort`
- **Port**: 8080
- **NodePort**: 30080

---

### **Task 5 — Enable Local Kubernetes** ⚙️

Choose one option:

#### **Option A: Docker Desktop Kubernetes** (Recommended for Windows/Mac)

1. Open Docker Desktop
2. Go to **Settings** → **Kubernetes**
3. Check **"Enable Kubernetes"**
4. Click **"Apply & Restart"**
5. Wait for Kubernetes to start (green indicator)

#### **Option B: Minikube**

```bash
# Install Minikube (if not installed)
# Windows: choco install minikube
# Mac: brew install minikube
# Linux: See https://minikube.sigs.k8s.io/docs/start/

# Start Minikube
minikube start
```

#### Verify Kubernetes is running:
```bash
kubectl cluster-info
kubectl get nodes
```

---

### **Task 6 — Load Docker Image into Kubernetes** 📦

#### For Docker Desktop:
**No action needed!** Docker Desktop shares the same Docker daemon with Kubernetes.

#### For Minikube:
```bash
minikube image load kube-lab-app:v1
```

---

### **Task 7 — Deploy to Kubernetes** 🚀

#### Apply the manifests:
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Or apply all at once:
```bash
kubectl apply -f k8s/
```

#### Check the deployment:
```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Expected output:
```
NAME                   READY   STATUS    RESTARTS   AGE
kube-lab-deployment    2/2     Running   0          30s
```

---

### **Task 8 — Access the Application** 🌐

#### For Docker Desktop:
Open browser to: **http://localhost:30080**

#### For Minikube:
```bash
minikube service kube-lab-service
```
This will automatically open the browser to the correct URL.

#### Expected result:
You should see the React app with: **"Hello from Kubernetes! 🚀"**

---

### **Task 9 — Debug a Broken Deployment** 🐛

#### Introduce the error:
Replace the working deployment with the broken one:
```bash
kubectl apply -f k8s/deployment-broken.yaml
```

#### Symptoms:
The app won't be accessible at http://localhost:30080

#### Debug commands:
```bash
# Check pod status
kubectl get pods

# Get detailed pod information
kubectl describe pod <pod-name>

# Check pod logs
kubectl logs <pod-name>

# Check service endpoints
kubectl get endpoints kube-lab-service
```

#### The Problem:
The `deployment-broken.yaml` has **containerPort: 9090** instead of **8080**.

The container is listening on port 8080 (nginx config), but Kubernetes is trying to route traffic to port 9090!

#### Fix the issue:
1. Open `k8s/deployment-broken.yaml`
2. Change `containerPort: 9090` to `containerPort: 8080`
3. Reapply:
```bash
kubectl apply -f k8s/deployment-broken.yaml
```

#### Or use the correct deployment:
```bash
kubectl apply -f k8s/deployment.yaml
```

#### Verify the fix:
```bash
kubectl get pods
# Wait for pods to restart
# Then access http://localhost:30080 again
```

---

### **Task 10 — GitHub Actions CI Pipeline** 🔄

A CI workflow is already configured in `.github/workflows/ci.yml`

#### What it does:
✔ Runs on every push to `main`/`master`  
✔ Installs Node.js dependencies  
✔ Runs ESLint (linter)  
✔ Builds the React app  
✔ Optionally builds the Docker image  

#### Trigger the workflow:
```bash
git add .
git commit -m "Add Kubernetes manifests and CI"
git push origin main
```

#### View the workflow:
Go to your GitHub repository → **Actions** tab

**Note**: This CI pipeline does NOT deploy to Kubernetes (since we're using a local cluster).

---

## 🧹 Cleanup Commands

```bash
# Delete Kubernetes resources
kubectl delete -f k8s/

# Stop Minikube (if using Minikube)
minikube stop

# Remove Docker image
docker rmi kube-lab-app:v1
```

---

## 📖 Useful Kubernetes Commands

```bash
# View all resources
kubectl get all

# Describe a resource
kubectl describe deployment kube-lab-deployment
kubectl describe service kube-lab-service

# View logs
kubectl logs -f <pod-name>

# Execute command in pod
kubectl exec -it <pod-name> -- /bin/sh

# Scale deployment
kubectl scale deployment kube-lab-deployment --replicas=3

# Delete resources
kubectl delete deployment kube-lab-deployment
kubectl delete service kube-lab-service
```

---

## 🎓 Key Concepts Learned

1. **Containerization**: Multi-stage Docker builds for optimized images
2. **Kubernetes Deployments**: Managing replicated pods
3. **Kubernetes Services**: Exposing applications with NodePort
4. **Local Development**: Testing K8s locally before cloud deployment
5. **Debugging**: Using `kubectl logs`, `describe`, and `get` commands
6. **CI/CD**: Automating tests and builds with GitHub Actions

---

## 🐛 Common Issues & Solutions

### Issue 1: Pods stuck in `ImagePullBackOff`
**Solution**: Ensure `imagePullPolicy: Never` is set in deployment.yaml (for local images)

### Issue 2: Can't access http://localhost:30080
**Solutions**:
- Check if Kubernetes is running: `kubectl get nodes`
- Verify service: `kubectl get svc`
- For Minikube, use: `minikube service kube-lab-service`

### Issue 3: Port already in use (8080 or 30080)
**Solution**: 
```bash
# Find and kill the process using the port
# Windows:
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# Mac/Linux:
lsof -i :8080
kill -9 <PID>
```

### Issue 4: Docker build fails
**Solution**: Make sure Docker Desktop is running and you're in the project root directory

---

## 📚 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Vite Documentation](https://vitejs.dev/)

---

## ✅ Assignment Completion Checklist

- [ ] Built Docker image successfully
- [ ] Tested Docker container locally
- [ ] Created and pushed to GitHub repository
- [ ] Created Kubernetes manifests (deployment.yaml, service.yaml)
- [ ] Deployed to local Kubernetes cluster
- [ ] Accessed the app via NodePort (http://localhost:30080)
- [ ] Debugged and fixed the broken deployment
- [ ] GitHub Actions CI pipeline is running
- [ ] Can explain the difference between a Pod, Deployment, and Service
- [ ] Cleaned up resources after completion

---

## 👨‍💻 Author

DevOps Lab Assignment - Semester 7

---

**Happy Kubernetes Learning! 🚀☸️**
