<div align="center">

# 🚀 Docker Project AWS
### Deploying a Highly Available Containerized Web Application on Amazon ECS (EC2 Launch Type)

[![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)]()
[![Docker](https://img.shields.io/badge/Docker-Container-blue?logo=docker)]()
[![Amazon ECS](https://img.shields.io/badge/Amazon-ECS-orange)]()
[![Amazon ECR](https://img.shields.io/badge/Amazon-ECR-orange)]()
[![Application Load Balancer](https://img.shields.io/badge/Application-Load%20Balancer-red)]()
[![EC2](https://img.shields.io/badge/Amazon-EC2-orange)]()

A real-world AWS Cloud project demonstrating how to containerize a web application using Docker and deploy it on Amazon ECS (EC2 Launch Type) with High Availability, Application Load Balancer, Auto Scaling, Amazon ECR, and secure AWS networking.

</div>

---

# 📖 Project Overview

This project demonstrates a production-style deployment of a Dockerized web application on Amazon Elastic Container Service (Amazon ECS) using the EC2 Launch Type.

The application image was built locally using Docker, pushed to Amazon Elastic Container Registry (Amazon ECR), and deployed through Amazon ECS using a Task Definition and ECS Service.

Traffic is securely distributed through an Application Load Balancer (ALB), while Amazon EC2 instances host the Docker containers inside an Amazon VPC.

The deployment follows AWS best practices by integrating IAM Roles, Security Groups, Systems Manager (SSM), and Auto Scaling to provide a scalable and highly available architecture.

---

# 🏗️ Solution Architecture

<p align="center">

![Architecture](architecture-diagram/Architecture-Diagram.png)

</p>

---

# 🎯 Project Objectives

- Build a Docker image from a web application
- Push Docker images to Amazon Elastic Container Registry (ECR)
- Deploy containers using Amazon ECS (EC2 Launch Type)
- Configure ECS Task Definitions
- Create an ECS Service
- Configure an Application Load Balancer (ALB)
- Enable High Availability
- Configure Auto Scaling
- Secure resources using IAM Roles and Security Groups
- Manage EC2 instances using AWS Systems Manager (SSM)

---

# ☁️ AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon ECS | Container orchestration |
| Amazon ECR | Docker image registry |
| Amazon EC2 | ECS Container Instances |
| Application Load Balancer | Traffic distribution |
| Amazon VPC | Network isolation |
| IAM | Secure permissions |
| Security Groups | Network security |
| Auto Scaling | High availability |
| AWS Systems Manager (SSM) | Secure EC2 management |

---

# 🐳 Docker Workflow

Developer

⬇

Docker Build

⬇

Docker Image

⬇

Amazon Elastic Container Registry (ECR)

⬇

Amazon ECS Task Definition

⬇

Amazon ECS Service

⬇

Application Load Balancer

⬇

Users

---

# 📂 Repository Structure

```text
Docker-project-AWS/

│

├── README.md

├── architecture/
│      architecture-diagram.png

├── screenshots/
│      ALB.png
│      Domain ALB.png
│      Docker-commands.png
│      EC2-instance.png
│      ECR-registry.png
│      ECS-cluster.png
│      ECS-cluster-tasks.png
│      ECS-task definitions.png
│      hello message.png
│      IAM role-docker.png
│      SSM-session-Docker commands.png
│
└── Dockerfile
```

---

# ⚙️ Deployment Workflow

### 1️⃣ Containerize the Application

- Build Docker Image
- Verify Docker Image
- Test the application locally

---

### 2️⃣ Push Image to Amazon ECR

- Create Amazon ECR Repository
- Authenticate Docker
- Push Docker Image

---

### 3️⃣ Configure Amazon ECS

- Create ECS Cluster
- Register Task Definition
- Create ECS Service
- Associate Application Load Balancer

---

### 4️⃣ Deploy the Application

Amazon ECS pulls the Docker image directly from Amazon ECR and deploys containers on Amazon EC2 instances.

The Application Load Balancer routes incoming traffic to healthy ECS Tasks.

---

### 5️⃣ High Availability

Auto Scaling ensures that the desired number of ECS Tasks remains available while the Application Load Balancer continuously routes traffic to healthy containers.

---

# 📸 Project Screenshots

## 🐳 Docker Commands

![Docker Commands](screenshots/Docker-commands.png)

---

## 💻 Amazon EC2 Instance

![EC2](screenshots/EC2-instance.png)

---

## 📦 Amazon ECR Repository

![ECR](screenshots/ECR-registry.png)

---

## ☁️ Amazon ECS Cluster

![Cluster](screenshots/ECS-cluster.png)

---

## 📋 ECS Task Definition

![Task Definition](screenshots/ECS-task%20definitions.png)

---

## 📊 ECS Cluster Tasks

![Tasks](screenshots/ECS-cluster-tasks.png)

---

## 🌐 Application Load Balancer

![ALB](screenshots/ALB.png)

---

## 🌍 Application Endpoint

![Domain](screenshots/Domain%20ALB.png)

---

## 🔑 IAM Role

![IAM](screenshots/IAM%20role-docker.png)

---

## 💻 AWS Systems Manager Session

![SSM](screenshots/SSM-session-Docker%20commands.png)

---

## ✅ Successful Deployment

![Hello](screenshots/hello%20message.png)

---

# 🔒 Security Configuration

- IAM Roles configured using least-privilege permissions.
- Security Groups restrict inbound and outbound traffic.
- EC2 instances managed securely through AWS Systems Manager (SSM).
- Docker images stored securely in Amazon Elastic Container Registry (ECR).

---

# 📈 High Availability Features

- Application Load Balancer
- ECS Service
- ECS Task Definition
- Amazon EC2 Launch Type
- Auto Scaling
- Multi-AZ Ready Architecture
- Health Checks
- Elastic Container Registry

---

# 🎓 Key Learning Outcomes

Through this project, I gained practical experience with:

- Docker containerization
- Docker image lifecycle
- Amazon ECS
- Amazon Elastic Container Registry
- ECS Task Definitions
- ECS Services
- Application Load Balancer
- Auto Scaling
- IAM Roles
- Security Groups
- AWS Systems Manager
- High Availability architecture
- Deploying production-style containerized workloads on AWS

---

# 👨‍💻 Author

**Asem Al-Omari**

AWS Certified Solutions Architect – Associate

AWS Certified Cloud Practitioner

Computer Science Graduate

Passionate about Cloud Computing, AWS, Infrastructure as Code (IaC), and Cloud Architecture.

LinkedIn:

https://www.linkedin.com/in/asem-al-omari

---

# ⭐ If you found this project useful, consider giving it a Star.
