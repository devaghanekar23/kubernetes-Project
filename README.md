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
https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

kubectl version --client
```

### 7. Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

minikube start --driver=docker

kubectl get nodes

minikube status
```

---

## 🔧 Jenkins Configuration

Jenkins was configured to automate the application deployment process.

### Required Plugins

- Git Plugin
- GitHub Plugin
- Pipeline Plugin

### Docker Hub Credentials

Docker Hub credentials were configured in:

```text
Manage Jenkins → Credentials
```

Credential ID:

```text
dockerhub-creds
```

The Jenkins user was added to the Docker group to allow Docker commands.

```bash
sudo systemctl restart jenkins

sudo -u jenkins docker ps

sudo -u jenkins kubectl get nodes
```

---

## ☸️ Kubernetes Configuration

Two Kubernetes YAML files were created.

### 1. deployment.yaml

The Deployment manages application pods and maintains two replicas.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: quizmaster-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: quizmaster

  template:
    metadata:
      labels:
        app: quizmaster

    spec:
      containers:
        - name: quizmaster
          image: quiz-img:latest
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 3000

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"

            limits:
              cpu: "500m"
              memory: "256Mi"

          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 20
```

### 2. service.yaml

The Service exposes the application through Kubernetes networking.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: quizmaster-service

spec:
  type: LoadBalancer

  selector:
    app: quizmaster

  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

---

## 🔄 Jenkins CI/CD Pipeline

A Jenkins Pipeline job was created using the Jenkinsfile stored in the source code repository.

### Pipeline Stages

1. Checkout Source Code
2. Build Docker Image
3. Push Image to Docker Hub
4. Deploy to Kubernetes
5. Verify Deployment

### Jenkinsfile

```groovy
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'devaghanekar/quiz-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_CRED_ID = 'docker-hub-credentials'
    }

    stages {

        stage('Checkout Master Branch') {
            steps {
                git branch: 'master',
                    url: 'https://devaghanekar-admin@bitbucket.org/devaghanekar/quiz-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CRED_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" |
                        docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/deployment.yml

                    kubectl apply -f k8s/service.yml

                    kubectl set image \
                    deployment/quizmaster-deployment \
                    quizmaster=${DOCKER_IMAGE}:${IMAGE_TAG}

                    kubectl rollout status \
                    deployment/quizmaster-deployment \
                    --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments

                    kubectl get pods -o wide

                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'Quiz app deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            sh '''
                docker image rm ${DOCKER_IMAGE}:${IMAGE_TAG} || true

                docker logout || true
            '''
        }
    }
}
```

**Important:** Update the repository URL, credentials ID, Kubernetes manifest paths, and image names to match your actual repository configuration before running this Jenkinsfile.

---

## 🔔 GitHub Webhook Configuration

A webhook was configured to trigger Jenkins automatically whenever code changes are pushed.

### Configuration Steps

1. Open the GitHub repository.
2. Navigate to Settings.
3. Open Webhooks.
4. Click Add Webhook.
5. Configure the Payload URL.

Webhook URL:

```text
http://EC2-PUBLIC-IP:8080/github-webhook/
```

Content Type:

```text
application/json
```

Event:

```text
Just the push event
```

In Jenkins:

```text
Job → Configure → Build Triggers
```

Enable:

```text
GitHub hook trigger for GITScm polling
```

Now, whenever a developer pushes code, Jenkins can automatically start the pipeline.

---

## 🐳 Docker Image Build and Push

Docker images are created using the Dockerfile.

Build the image:

```bash
docker build -t devaghanekar/quiz-app:v1 .
```

Push the image:

```bash
docker push devaghanekar/quiz-app:v1
```

The Jenkins pipeline uses a unique build number as the image tag.

Example:

```text
devaghanekar/quiz-app:12
```

This helps identify different application versions and supports rollback.

---

## 🚀 Kubernetes Deployment

Deploy the application:

```bash
kubectl apply -f deployment.yaml

kubectl apply -f service.yaml
```

Update the application image:

```bash
kubectl set image deployment/quizmaster-deployment \
quizmaster=devaghanekar/quiz-app:12
```

Verify the rollout:

```bash
kubectl rollout status deployment/quizmaster-deployment
```

Check pods:

```bash
kubectl get pods
```

Check deployments:

```bash
kubectl get deployments
```

Check services:

```bash
kubectl get svc
```

---

## 🔍 Monitoring and Troubleshooting

The following commands help identify and troubleshoot deployment issues.

| Issue / Area | Command |
|---|---|
| Jenkins status | `systemctl status jenkins` |
| Docker images | `docker images` |
| Kubernetes pods | `kubectl get pods` |
| Pod details | `kubectl describe pod <pod-name>` |
| Application logs | `kubectl logs <pod-name>` |
| Deployment status | `kubectl rollout status deployment/quizmaster-deployment` |
| Minikube status | `minikube status` |
| Cluster nodes | `kubectl get nodes` |

### Challenges Faced

**1. Docker Permission Denied**

Jenkins could not execute Docker commands.

Solution: Added the Jenkins user to the Docker group and restarted Jenkins.

**2. Kubernetes Connection Issue**

Jenkins could not access the Minikube cluster.

Solution: Made the Kubernetes configuration and Minikube certificates available to the Jenkins user.

**3. Webhook Not Triggering**

The Jenkins pipeline was not starting automatically.

Solution: Checked the security group port configuration and webhook URL.

**4. ImagePullBackOff**

Kubernetes could not pull the Docker image.

Solution: Checked the Docker image name, tag, and Docker Hub repository.

---

## 🔐 Security Considerations

- Never store passwords directly inside the Jenkinsfile.
- Use Jenkins Credentials for sensitive information.
- Never push `.pem` files or secrets to GitHub.
- Configure `.gitignore` properly.
- Restrict SSH access to trusted IP addresses.
- Open only the required security group ports.
- Use IAM roles with least privilege.
- Use trusted Docker base images.
- Scan container images before production deployment.

---

## 📈 Future Improvements

The project can be improved further by implementing:

- Amazon EKS instead of Minikube for production Kubernetes.
- Automated application testing.
- Docker image vulnerability scanning.
- Helm charts for Kubernetes deployments.
- Kubernetes Ingress Controller.
- HTTPS configuration.
- Horizontal Pod Autoscaler (HPA).
- Email and Slack notifications.
- Advanced monitoring using Prometheus and Grafana.

---

## 📂 Repository Structure

```text
Kubernetes-Jenkins-Project/
│
├── README.md
│
├── Quiz-app/
│   │
│   ├── k8s/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   ├── node_modules/
│   │
│   ├── public/
│   │   └── index.html
│   │
│   ├── Dockerfile
│   ├── Jenkinsfile
│   ├── README.txt
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── screenshots/
│   ├── ec2-instance.png
│   ├── tools-installed.png
│   ├── jenkins-dashboard.png
│   ├── pipeline-stages.png
│   ├── github-webhook.png
│   ├── dockerhub-image.png
│   ├── kubectl-pods.png
│   └── application-running.png
│
└── documentation/
    └── Project_Report.pdf
```

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- AWS EC2 instance management.
- Linux administration.
- Jenkins installation and configuration.
- CI/CD pipeline creation.
- Docker image building and management.
- Docker Hub integration.
- Kubernetes Deployment and Service configuration.
- GitHub webhook integration.
- Automated application deployment.
- Deployment verification and troubleshooting.

---

## 🏁 Conclusion

This project provided practical experience in automating application deployment using Jenkins, Docker, and Kubernetes.

I successfully created a CI/CD workflow that connects source code management with automated Docker image building and Kubernetes deployment.

The project helped me understand how DevOps tools work together in real-world application deployment and strengthened my technical skills in AWS, Linux, Docker, Jenkins, and Kubernetes.

**Author:** Devendra Ghanekar

**Course:** DevOps With AWS

**Institute:** IT Vedant
