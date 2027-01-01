# Kubernetes Mini Project – Nginx Web Application Deployment

## Project Overview

This project demonstrates how to deploy a containerized Nginx web application using Docker and Kubernetes.

The application is packaged into a Docker image and deployed on a Kubernetes cluster using Minikube. Kubernetes Deployment manages multiple replicas of the application, while a NodePort Service provides access to the application.

The main objective is to understand containerization, Kubernetes deployment, service exposure, scaling, rolling updates, and rollback.

## Project Architecture

```text
Developer
   |
   v
HTML Web Application
   |
   v
Dockerfile
   |
   v
Docker Image
   |
   v
Minikube Kubernetes Cluster
   |
   v
Kubernetes Deployment
   |
   +----------------+
   |        |       |
  Pod 1   Pod 2   Pod 3
   |        |       |
   +--------+-------+
            |
            v
      NodePort Service
            |
            v
       Web Browser
```

## Technologies Used

- Ubuntu Linux
- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx
- YAML
- Git
- GitHub

## Project Directory Structure

```text
kubernetes-mini-project/
│
├── app/
│   └── index.html
│
├── docker/
│   └── Dockerfile
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── screenshots/
│
├── .gitignore
└── README.md
```

## Prerequisites

Before starting this project, install:

1. Ubuntu 22.04 or 24.04
2. Docker
3. Minikube
4. kubectl
5. Git

## Step 1: Install Docker

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Docker:

```bash
sudo apt install docker.io -y
```

Start Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Check Docker:

```bash
docker --version
docker run hello-world
```

## Step 2: Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

rm minikube-linux-amd64
```

Check:

```bash
minikube version
```

## Step 3: Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

rm kubectl
```

Check:

```bash
kubectl version --client
```

## Step 4: Start Kubernetes Cluster

```bash
minikube start --driver=docker --cpus=2 --memory=3072
```

Check cluster:

```bash
minikube status
kubectl get nodes
kubectl get pods -A
```

## Step 5: Create Docker Image

Build the application image from the project root:

```bash
docker build -t kubernetes-mini-app:v1 -f docker/Dockerfile .
```

Check image:

```bash
docker images
```

Load/build the image inside Minikube:

```bash
minikube image build -t kubernetes-mini-app:v1 -f docker/Dockerfile .
```

## Step 6: Deploy Application on Kubernetes

Apply the deployment:

```bash
kubectl apply -f kubernetes/deployment.yaml
```

Check deployments:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods -o wide
```

The deployment is configured to run three replicas.

## Step 7: Create Kubernetes Service

```bash
kubectl apply -f kubernetes/service.yaml
```

Check service:

```bash
kubectl get services
```

The application uses a NodePort Service.

## Step 8: Access Application

Run:

```bash
kubectl port-forward --address 0.0.0.0 service/my-web-service 8080:80
```

Open in your browser:

```text
http://YOUR_SERVER_PUBLIC_IP:8080
```

For an AWS EC2 server, allow inbound TCP port 8080 from your own IP in the Security Group.

## Step 9: Scale Application

Increase replicas to five:

```bash
kubectl scale deployment my-web-app --replicas=5
```

Check:

```bash
kubectl get pods
```

Reduce replicas:

```bash
kubectl scale deployment my-web-app --replicas=2
```

## Step 10: Rolling Update and Rollback

Check deployment history:

```bash
kubectl rollout history deployment/my-web-app
```

Perform an image update:

```bash
kubectl set image deployment/my-web-app nginx-container=nginx:1.27-alpine
```

Check rollout:

```bash
kubectl rollout status deployment/my-web-app
```

Rollback:

```bash
kubectl rollout undo deployment/my-web-app
```

Note: This image update is for practising rollout and rollback. It replaces the custom website image with standard Nginx.

## Important Kubernetes Commands

| Command | Description |
|---|---|
| kubectl get nodes | List cluster nodes |
| kubectl get pods | List Pods |
| kubectl get deployments | List Deployments |
| kubectl get services | List Services |
| kubectl describe pod | Pod details |
| kubectl logs POD_NAME | View logs |
| kubectl get all | View common resources |
| kubectl scale deployment | Scale application |
| kubectl rollout undo | Rollback deployment |
| kubectl delete -f FILE | Delete resources |

## Screenshots

Add screenshots of your project execution here.

### 1. Docker Installation

![Docker Installation](screenshots/docker-installation.png)

### 2. Kubernetes Cluster

![Kubernetes Cluster](screenshots/kubernetes-cluster.png)

### 3. Kubernetes Pods

![Kubernetes Pods](screenshots/kubernetes-pods.png)

### 4. Kubernetes Deployment

![Kubernetes Deployment](screenshots/kubernetes-deployment.png)

### 5. Kubernetes Service

![Kubernetes Service](screenshots/kubernetes-service.png)

### 6. Application Running in Browser

![Web Application](screenshots/web-application.png)

## Advantages

- Helps understand Kubernetes fundamentals.
- Automates container deployment.
- Supports multiple application replicas.
- Allows application scaling.
- Supports rolling updates and rollback.
- Provides service-based application access.
- Improves practical Docker and Kubernetes knowledge.

## Learning Outcomes

Through this project, I learned:

- Docker image creation and container management.
- Kubernetes cluster setup using Minikube.
- Deployment and Pod management.
- Kubernetes Service configuration.
- Application scaling.
- Rolling updates and rollback.
- Git and GitHub project management.

## Author

**Aditya**

GitHub: https://github.com/Aditya-8899

Project: Kubernetes Nginx Web Application Deployment

---

⭐ If you find this project useful, feel free to star this repository!
