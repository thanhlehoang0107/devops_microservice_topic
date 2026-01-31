# DevOps Learning Journey - Quick Reference 📋

## 📚 Tổng quan

**Mục đích**: Tra cứu nhanh các lệnh trong quá trình làm việc.
**Chi tiết đầy đủ**: Xem `/Users/elsa/DevOps/DevOps-Learning-guide.md`

---

## 🎯 Danh sách bài học

### ✅ Bài 0: Setup
```bash
# Git setup
git config --global user.name "Your Name"
git config --global user.email "email@domain.com"
ssh-keygen -t ed25519 -C "email@domain.com"
```

### ✅ Bài 1: CI/CD
```yaml
# .gitlab-ci.yml template
stages:
  - build
  - test
  - deploy
build-job:
  stage: build
  script: echo "Building..."
```

### ✅ Bài 2: Microservices
```bash
# Python Flask (Port 5000)
python3 -m venv venv && source venv/bin/activate
pip install flask requests
python app.py

# Go Service (Port 8080)
go mod init go-service
go get github.com/gorilla/mux
go run main.go
```

### ✅ Bài 3: Docker
```bash
# Build & Run
docker-compose up -d --build

# Logs
docker-compose logs -f

# Clean
docker-compose down -v
docker system prune -a
```

### ✅ Bài 4: Kubernetes
```bash
# Local Cluster
minikube start

# Deploy
kubectl apply -f k8s/

# Debug
kubectl get pods
kubectl logs <pod-name>
kubectl describe pod <pod-name>
kubectl port-forward svc/python-service 5000:5000
```

### ✅ Bài 5: Monitoring
```bash
# Install Stack
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/release-0.12/bundle.yaml

# Port Forward
kubectl port-forward svc/prometheus-k8s 9090:9090
kubectl port-forward svc/grafana 3000:3000
```

### ✅ Bài 6: IaC
```bash
# Terraform
terraform init
terraform plan
terraform apply
terraform destroy

# Ansible
ansible-playbook -i inventory.ini playbook.yml
```

### ✅ Bài 7: AWS Cloud ☁️
```bash
# Configure
aws configure

# EC2
aws ec2 run-instances --image-id ami-xxx --instance-type t2.micro
ssh -i key.pem ubuntu@<ip>

# S3
aws s3 ls
aws s3 cp file.txt s3://bucket/

# EKS
eksctl create cluster --name my-cluster --nodes 2
aws eks update-kubeconfig --name my-cluster
```

---

## 🚀 Common Workflows

### 1. New Feature Workflow
```bash
git checkout -b feature/new-api
# Code changes...
git add .
git commit -m "Add new API endpoint"
git push origin feature/new-api
# Create Merge Request -> CI runs -> Merge
```

### 2. Deployment Workflow
```bash
# 1. Build images
docker-compose build

# 2. Test locally
docker-compose up -d
./test.sh

# 3. Deploy to K8s
kubectl apply -f k8s/

# 4. Verify
kubectl get pods
curl http://localhost:5000/ping
```

### 3. Debugging Workflow
```bash
# 1. Check status
kubectl get all

# 2. Check logs
kubectl logs deploy/python-service

# 3. Shell into container
kubectl exec -it <pod-name> -- /bin/sh

# 4. Network check
curl -v http://go-service:8080/ping
```

---

## 🔗 Useful Links
- **GitLab CI**: https://docs.gitlab.com/ee/ci/
- **Kubernetes**: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- **Docker**: https://docs.docker.com/engine/reference/commandline/docker/
- **AWS CLI**: https://docs.aws.amazon.com/cli/latest/reference/
