# 🚀 Kubernetes Lab - Command Cheat Sheet

## 📦 Docker Commands

### Build
```bash
docker build -t kube-lab-app:v1 .
```

### Run Locally
```bash
docker run -d -p 8080:8080 --name test-container kube-lab-app:v1
```

### Stop and Remove
```bash
docker stop test-container
docker rm test-container
```

### List Images
```bash
docker images | grep kube-lab
```

### Remove Image
```bash
docker rmi kube-lab-app:v1
```

---

## ☸️ Kubernetes Commands

### Cluster Info
```bash
kubectl cluster-info
kubectl get nodes
```

### Deploy Application
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Or all at once
kubectl apply -f k8s/
```

### Check Status
```bash
# View all resources
kubectl get all

# View pods
kubectl get pods
kubectl get pods -l app=kube-lab-app

# View deployments
kubectl get deployments

# View services
kubectl get services
kubectl get svc
```

### Describe Resources
```bash
kubectl describe pod <pod-name>
kubectl describe deployment kube-lab-deployment
kubectl describe service kube-lab-service
```

### View Logs
```bash
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
kubectl logs <pod-name> --tail=50  # Last 50 lines
```

### Execute Commands in Pod
```bash
kubectl exec -it <pod-name> -- /bin/sh
```

### Scale Deployment
```bash
kubectl scale deployment kube-lab-deployment --replicas=3
```

### Delete Resources
```bash
kubectl delete -f k8s/deployment.yaml
kubectl delete -f k8s/service.yaml

# Or all at once
kubectl delete -f k8s/

# Delete specific resources
kubectl delete deployment kube-lab-deployment
kubectl delete service kube-lab-service
```

### Restart Deployment
```bash
kubectl rollout restart deployment kube-lab-deployment
```

### Check Endpoints
```bash
kubectl get endpoints
kubectl get endpoints kube-lab-service
```

---

## 🐛 Debugging Commands

### Pod is not starting
```bash
# Check pod status
kubectl get pods

# Get detailed information
kubectl describe pod <pod-name>

# Check logs
kubectl logs <pod-name>

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Can't access application
```bash
# Check service
kubectl get svc kube-lab-service

# Check endpoints
kubectl get endpoints kube-lab-service

# Check if pods are ready
kubectl get pods -l app=kube-lab-app

# Port forward for testing
kubectl port-forward service/kube-lab-service 8080:8080
```

### Image issues
```bash
# Check if image exists (Docker Desktop)
docker images | grep kube-lab-app

# For Minikube - load image
minikube image load kube-lab-app:v1

# Check pod events
kubectl describe pod <pod-name> | grep -A 10 Events
```

---

## 🔄 Minikube Specific Commands

### Start/Stop
```bash
minikube start
minikube stop
minikube delete
```

### Load Local Image
```bash
minikube image load kube-lab-app:v1
```

### Access Service
```bash
minikube service kube-lab-service
minikube service kube-lab-service --url
```

### SSH into Minikube
```bash
minikube ssh
```

### Dashboard
```bash
minikube dashboard
```

---

## 📝 Git Commands

### Initialize and Commit
```bash
git init
git add .
git commit -m "Initial commit: Kubernetes lab setup"
```

### Add Remote and Push
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

### Check Status
```bash
git status
git log --oneline
```

---

## 🧪 Testing Commands

### Run Tests
```bash
npm test
```

### Run Linter
```bash
npm run lint
```

### Build Application
```bash
npm run build
```

### Preview Build
```bash
npm run preview
```

---

## 🚀 Quick Deployment (PowerShell)

### Deploy Everything
```powershell
.\deploy.ps1
```

### Cleanup Everything
```powershell
.\cleanup.ps1
```

---

## 🌐 Access URLs

- **Local Docker**: http://localhost:8080
- **Kubernetes (Docker Desktop)**: http://localhost:30080
- **Kubernetes (Minikube)**: Run `minikube service kube-lab-service`

---

## 📊 Useful One-Liners

### Watch pod status
```bash
kubectl get pods -w
```

### Get pod names
```bash
kubectl get pods -l app=kube-lab-app -o name
```

### Get logs from all pods
```bash
kubectl logs -l app=kube-lab-app --all-containers=true
```

### Delete all pods (they will restart)
```bash
kubectl delete pods -l app=kube-lab-app
```

### Check resource usage
```bash
kubectl top nodes  # Requires metrics-server
kubectl top pods
```

### Get YAML of running resources
```bash
kubectl get deployment kube-lab-deployment -o yaml
kubectl get service kube-lab-service -o yaml
```

---

## 🔍 Troubleshooting Checklist

### App not accessible:
1. ✅ Check if Kubernetes is running: `kubectl cluster-info`
2. ✅ Check if pods are running: `kubectl get pods`
3. ✅ Check if service exists: `kubectl get svc`
4. ✅ Check service endpoints: `kubectl get endpoints kube-lab-service`
5. ✅ Try port-forward: `kubectl port-forward svc/kube-lab-service 8080:8080`
6. ✅ Check logs: `kubectl logs <pod-name>`

### Image pull issues:
1. ✅ Verify image exists: `docker images | grep kube-lab-app`
2. ✅ Check imagePullPolicy: Should be `Never` for local images
3. ✅ For Minikube, load image: `minikube image load kube-lab-app:v1`

### Pod crashes:
1. ✅ Check logs: `kubectl logs <pod-name>`
2. ✅ Check previous logs: `kubectl logs <pod-name> --previous`
3. ✅ Describe pod: `kubectl describe pod <pod-name>`
4. ✅ Check events: `kubectl get events`

---

## 💡 Pro Tips

- Use `kubectl get all` to see everything at once
- Use `-w` flag to watch resources in real-time
- Use `-o wide` for more detailed output
- Use `--dry-run=client -o yaml` to preview YAML before applying
- Use `kubectl explain <resource>` for documentation (e.g., `kubectl explain deployment`)

---

**Happy Kubernetes Learning! 🚀☸️**
