# Quick EKS Migration Guide

Minimal changes required to run Todo App on Amazon EKS instead of local K3s.

## What needs to change

### 1️⃣ Storage Class (1 line)
### 2️⃣ Docker images → Amazon ECR
### 3️⃣ Image Pull Policy (2 lines)
### 4️⃣ Create EKS cluster
### 5️⃣ Deploy

---

## Step 1: AWS Setup

### Install tools

```bash
# AWS CLI
brew install awscli  # macOS
# or curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install

# eksctl
brew install eksctl  # macOS
# or curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp && sudo mv /tmp/eksctl /usr/local/bin

# Configure AWS
aws configure
```

---

## Step 2: Create EKS Cluster

```bash
# Simple option (one command)
eksctl create cluster \
  --name todo-app \
  --region eu-central-1 \
  --nodes 2 \
  --node-type t3.medium \
  --with-oidc \
  --managed

# This takes ~15 minutes ☕
```

---

## Step 3: Install EBS CSI Driver

PostgreSQL needs persistent storage. In EKS, this requires the EBS CSI Driver:

```bash
# Create IAM role for EBS CSI
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster todo-app \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve

# Install addon
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster todo-app \
  --service-account-role-arn arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/AmazonEKS_EBS_CSI_DriverRole \
  --force
```

---

## Step 4: Create ECR Repositories and Push Images

### Create repositories

```bash
export AWS_REGION=eu-central-1

aws ecr create-repository --repository-name todo-backend --region $AWS_REGION
aws ecr create-repository --repository-name todo-frontend --region $AWS_REGION
```

### Push images

```bash
# Get parameters
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REGISTRY=${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

# Login to ECR
aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ECR_REGISTRY

# Build and push backend
docker build -t todo-backend:latest ./backend
docker tag todo-backend:latest $ECR_REGISTRY/todo-backend:latest
docker push $ECR_REGISTRY/todo-backend:latest

# Build and push frontend
docker build -t todo-frontend:latest ./frontend
docker tag todo-frontend:latest $ECR_REGISTRY/todo-frontend:latest
docker push $ECR_REGISTRY/todo-frontend:latest

echo "✓ Images pushed!"
echo "Backend: $ECR_REGISTRY/todo-backend:latest"
echo "Frontend: $ECR_REGISTRY/todo-frontend:latest"
```

---

## Step 5: Update Helm Values

Create `helm-chart/values-eks.yaml` (or edit existing `values.yaml`):

```yaml
# Global settings
global:
  namespace: todo-app

# PostgreSQL - only storage class changes!
postgresql:
  enabled: true
  image:
    repository: postgres
    tag: "15-alpine"
    pullPolicy: IfNotPresent

  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi

  persistence:
    enabled: true
    size: 10Gi
    storageClass: gp2  # ← CHANGE: was local-path

  auth:
    username: postgres
    password: postgres
    database: tododb

  service:
    type: ClusterIP
    port: 5432

# Backend
backend:
  enabled: true
  replicaCount: 2

  image:
    repository: YOUR_AWS_ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/todo-backend  # ← CHANGE
    tag: "latest"
    pullPolicy: IfNotPresent  # ← CHANGE: was Never

  resources:
    limits:
      cpu: 300m
      memory: 256Mi
    requests:
      cpu: 100m
      memory: 128Mi

  service:
    type: LoadBalancer  # ← CHANGE: was NodePort (AWS will create LB)
    port: 8000

  env:
    - name: DATABASE_URL
      value: "postgresql://postgres:postgres@todo-app-postgresql:5432/tododb"

  livenessProbe:
    enabled: true
    path: /health
    initialDelaySeconds: 30
    periodSeconds: 10
    timeoutSeconds: 5
    failureThreshold: 3

  readinessProbe:
    enabled: true
    path: /health
    initialDelaySeconds: 10
    periodSeconds: 5
    timeoutSeconds: 3
    failureThreshold: 3

# Frontend
frontend:
  enabled: true
  replicaCount: 1

  image:
    repository: YOUR_AWS_ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/todo-frontend  # ← CHANGE
    tag: "latest"
    pullPolicy: IfNotPresent  # ← CHANGE: was Never

  resources:
    limits:
      cpu: 100m
      memory: 64Mi
    requests:
      cpu: 50m
      memory: 32Mi

  service:
    type: LoadBalancer  # ← CHANGE: was NodePort
    port: 80

  livenessProbe:
    enabled: true
    path: /
    initialDelaySeconds: 10
    periodSeconds: 10

  readinessProbe:
    enabled: true
    path: /
    initialDelaySeconds: 5
    periodSeconds: 5
```

**Replace `YOUR_AWS_ACCOUNT_ID`** with your actual AWS Account ID:

```bash
# Automatic replacement
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
sed -i.bak "s/YOUR_AWS_ACCOUNT_ID/${AWS_ACCOUNT_ID}/g" helm-chart/values-eks.yaml
```

---

## Step 6: Deploy

```bash
# Create namespace
kubectl create namespace todo-app

# Deploy with Helm
helm install todo-app ./helm-chart \
  --namespace todo-app \
  --values helm-chart/values-eks.yaml \
  --wait

# Check status
kubectl get pods -n todo-app
kubectl get svc -n todo-app
```

---

## Step 7: Get Application URL

AWS will create Load Balancers. Get their URLs:

```bash
# Frontend URL
kubectl get svc todo-app-frontend -n todo-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Backend URL
kubectl get svc todo-app-backend -n todo-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Open the Frontend URL in your browser!

---

## Done! 🎉

Your app is now running on EKS.

---

## Useful Commands

```bash
# Pod status
kubectl get pods -n todo-app

# Backend logs
kubectl logs -f -l component=backend -n todo-app

# PostgreSQL logs
kubectl logs -f -l component=postgresql -n todo-app

# Delete app (keep data)
helm uninstall todo-app -n todo-app

# Delete with data
helm uninstall todo-app -n todo-app
kubectl delete pvc --all -n todo-app

# Delete entire cluster
eksctl delete cluster --name todo-app --region eu-central-1
```

---

## K3s vs EKS Differences

| Parameter | K3s | EKS |
|-----------|-----|-----|
| Storage Class | `local-path` | `gp2` or `gp3` |
| Image Registry | Local | Amazon ECR |
| Pull Policy | `Never` | `IfNotPresent` / `Always` |
| Service Type | `NodePort` | `LoadBalancer` |
| Access | `localhost:30000` | AWS Load Balancer URL |
| Cost | Free | ~$75/month (minimum) |

---

## Troubleshooting

### Pods won't start - ImagePullBackOff

```bash
# Check if images are in ECR
aws ecr describe-images --repository-name todo-backend --region eu-central-1

# Check IAM permissions for worker nodes
kubectl describe pod <pod-name> -n todo-app
```

### PVC stuck in Pending

```bash
# Check if EBS CSI Driver is installed
kubectl get pods -n kube-system | grep ebs-csi

# Check storage class
kubectl get storageclass
```

### Load Balancer not created

```bash
# Wait 2-3 minutes, AWS is creating it
kubectl describe svc todo-app-frontend -n todo-app

# Check events
kubectl get events -n todo-app --sort-by='.lastTimestamp'
```

---

## Cost Estimate

**Minimal configuration (~$75-100/month):**
- EKS Control Plane: $73/mo
- 2x t3.medium EC2: $60/mo
- 2x Load Balancers: $36/mo
- EBS volumes: $8/mo
- **Total: ~$177/mo**

**How to reduce:**
- Use 1 node instead of 2: -$30/mo
- Use t3.small: -$20/mo
- Use Ingress instead of 2 Load Balancers: -$18/mo
