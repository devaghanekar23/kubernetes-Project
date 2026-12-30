# 🚀 Automating Application Deployment Using Kubernetes and Jenkins CI/CD Pipeline

## 📌 Project Overview

This project demonstrates the automation of application deployment using **Jenkins, Docker, Docker Hub, Kubernetes, and AWS EC2**.

The main objective is to automate the complete application deployment process using a Jenkins CI/CD pipeline.

Whenever a developer pushes new code to the Git repository, Jenkins automatically fetches the latest code, builds a Docker image, pushes it to Docker Hub, deploys the application to Kubernetes, and verifies the deployment.

This project simulates the real-world responsibilities of a Junior DevOps Engineer.

---

## 👨‍💻 Project Information

| Details | Information |
|---|---|
| Project Name | Automating Application Deployment Using Kubernetes and Jenkins CI/CD Pipeline |
| Student Name | Devendra Ghanekar |
| Institute | IT Vedant |
| Course | DevOps With AWS |
| Batch Code | Jun2026-A529 |
| Cloud Platform | AWS |
| Project Type | DevOps Mini Project |

---

## 🎯 Project Objectives

- Understand CI/CD and deployment automation.
- Launch and configure an Ubuntu EC2 instance.
- Install Jenkins, Docker, AWS CLI, kubectl, and Minikube.
- Configure Jenkins for automated CI/CD.
- Integrate Git repository with Jenkins using webhooks.
- Build and push Docker images to Docker Hub.
- Deploy applications on Kubernetes.
- Configure Kubernetes Deployment and Service.
- Verify application deployment and troubleshoot errors.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the DevOps environment |
| Ubuntu Linux | Operating system |
| GitHub | Source code management |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes command-line tool |
| AWS CLI | AWS management through terminal |
| YAML | Kubernetes configuration |

---

## 🏗️ Project Architecture

```text
           Developer
               |
               |
        Push Code Changes
               |
               v
            GitHub
               |
               |
           Webhook
               |
               v
            Jenkins
               |
               |
         CI/CD Pipeline
               |
               v
        Checkout Source Code
               |
               v
        Build Docker Image
               |
               v
          Docker Hub
               |
               |
        Push Docker Image
               |
               v
        Kubernetes Cluster
            (Minikube)
               |
               v
          Deployment
               |
               v
             Pods
               |
               v
            Service
               |
               v
          Application
```

---

## ☁️ AWS Infrastructure Setup

An Ubuntu EC2 instance was launched on AWS.

The EC2 instance was used to install and configure all the required DevOps tools.

### Security Group Configuration

| Port | Purpose |
|---|---|
| 22 | SSH |
| 8080 | Jenkins |
| Application NodePort | Application access |

**Note:** Only required ports should be opened. SSH access should be restricted to the administrator's IP address.

---

## ⚙️ Installation and Configuration

### 1. Update Ubuntu Server

```bash
sudo apt update -y
sudo apt upgrade -y
```

### 2. Install Docker

```bash
sudo apt install docker.io -y

sudo usermod -aG docker ubuntu

sudo usermod -aG docker jenkins

newgrp docker

docker --version
```

### 3. Install Java

```bash
sudo apt install fontconfig openjdk-17-jre -y
```

### 4. Install Jenkins

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update -y

sudo apt install jenkins -y

sudo systemctl enable --now jenkins

sudo systemctl status jenkins
```

Access Jenkins:

```text
http://EC2-PUBLIC-IP:8080
```

Get the initial admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### 5. Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
-o "awscliv2.zip"

sudo apt install unzip -y

unzip awscliv2.zip

sudo ./aws/install

aws --version
```

### 6. Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s \
https://dl.k8s.io
