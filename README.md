# GitOps with GitLab, FluxCD, and Kubernetes

This repository demonstrates how to implement **GitOps using GitLab, FluxCD, and Kubernetes**.

GitOps is a deployment methodology where **Git is the single source of truth**, and tools like Flux automatically ensure that your Kubernetes cluster matches the configuration stored in Git.

---

# Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Install FluxCD](#install-fluxcd)
- [Repository Structure](#repository-structure)
- [Create Kubernetes Manifests](#create-kubernetes-manifests)
- [Connect Flux to GitLab](#connect-flux-to-gitlab)
- [Create Flux Kustomization](#create-flux-kustomization)
- [Validate Deployment](#validate-deployment)
- [Access the Application](#access-the-application)
- [GitOps in Action](#gitops-in-action)
- [GitOps Reconciliation Demo](#gitops-reconciliation-demo)
- [Troubleshooting](#troubleshooting)
- [Useful Commands](#useful-commands)
- [Key Takeaway](#key-takeaway)
- [References](#references)

---

# Overview

This project shows how to:

- Use GitLab as the **source of truth**
- Deploy applications automatically using **FluxCD**
- Run workloads on **Kubernetes**
- Automatically sync cluster state with Git

Flux continuously monitors your Git repository and applies changes to the Kubernetes cluster.

---

# Prerequisites

You need:

- Kubernetes cluster access
- kubeconfig file configured
- GitLab repository
- GitLab Personal Access Token (PAT) or Deploy Token
- kubectl installed
- flux CLI installed

Recommended knowledge:

- Kubernetes concepts (pods, services, deployments)
- Git commit and push workflow
- YAML configuration basics

---

# Architecture

```
GitLab Repository
│
│  (source of truth)
│
▼
FluxCD (running inside Kubernetes)
│
│  (continuously syncs)
│
▼
Kubernetes Cluster
│
▼
Application Deployment
```

---

# Install FluxCD

Install Flux into your Kubernetes cluster:

```bash
flux install
```

Verify installation:

```bash
kubectl -n flux-system get pods
```

Expected components:

- source-controller
- kustomize-controller
- helm-controller
- notification-controller

All should be **Running**.

---

# Repository Structure

Create the following structure in your Git repository:

```
flux/
 ├── hello-deployment.yaml
 └── hello-service.yaml
```

Flux will monitor this folder and apply its contents automatically.

---

# Create Kubernetes Manifests

## Deployment

Create file: `flux/hello-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-kubernetes
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-kubernetes
  template:
    metadata:
      labels:
        app: hello-kubernetes
    spec:
      containers:
      - name: hello-kubernetes
        image: paulbouwer/hello-kubernetes:1.10
        ports:
        - containerPort: 8080
        env:
        - name: MESSAGE
          value: "Hello from Flux GitOps!"
```

---

## Service

Create file: `flux/hello-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-kubernetes
spec:
  selector:
    app: hello-kubernetes
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP
```

Commit and push these files to GitLab.

---

# Connect Flux to GitLab

Create Git source:

```bash
flux create source git ai-devops \
  --url=<REPO_URL> \
  --branch=<BRANCH> \
  --interval=30s \
  --username=<GITLAB_USERNAME> \
  --password=<GITLAB_TOKEN>
```

Verify:

```bash
flux get sources git
```

Expected output:

```
READY: True
```

---

# Create Flux Kustomization

This tells Flux to apply manifests from Git automatically.

```bash
flux create kustomization ai-devops-app \
  --target-namespace=default \
  --source=ai-devops \
  --path="./flux" \
  --prune=true \
  --interval=1m
```

Verify:

```bash
flux get kustomizations
```

Expected:

```
READY: True
```

---

# Validate Deployment

Check deployment status:

```bash
kubectl get pods,svc
```

Expected:

- hello-kubernetes pod Running
- hello-kubernetes service created

---

# Access the Application

Use port forwarding:

```bash
kubectl port-forward svc/hello-kubernetes 8080:80
```

Open browser:

```
http://localhost:8080
```

---

# GitOps in Action

Modify deployment file:

```yaml
value: "Hello from Flux GitOps!"
```

Change to:

```yaml
value: "Hello from GitOps!"
```

Commit and push.

Flux will automatically update the cluster.

Force sync manually if needed:

```bash
flux reconcile kustomization ai-devops-app
```

---

# GitOps Reconciliation Demo

Scale deployment manually:

```bash
kubectl scale deployment hello-kubernetes --replicas=3
```

Verify:

```bash
kubectl get deployment hello-kubernetes
```

After Flux sync:

```bash
kubectl get deployment hello-kubernetes
```

Replicas return to:

```
1
```

Flux restored the desired state from Git.

---

# Troubleshooting

Check cluster connectivity:

```bash
kubectl get nodes
```

Check Flux pods:

```bash
kubectl -n flux-system get pods
```

Check Git source:

```bash
flux get sources git
```

Check Kustomization:

```bash
flux get kustomizations
```

---

# Useful Commands

```bash
flux install

flux get sources git
flux get kustomizations

flux reconcile kustomization ai-devops-app

kubectl get pods
kubectl get svc
kubectl port-forward svc/hello-kubernetes 8080:80
```

---

# Key Takeaway

Git is the single source of truth.

Flux ensures:

- Cluster always matches Git
- Manual changes are reverted automatically
- Deployments are automated
- Infrastructure is reproducible

Benefits:

- Reliability
- Automation
- Version control
- Consistency

---

# References

FluxCD: https://fluxcd.io/docs/

GitLab: https://docs.gitlab.com/

Kubernetes: https://kubernetes.io/docs/

---
