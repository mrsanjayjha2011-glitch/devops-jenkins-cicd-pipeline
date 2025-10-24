# devops-jenkins-cicd-pipeline
A simple Jenkins CI/CD pipeline configured to automatically build, test, Dockerize, and deploy an application as part of a DevOps internship task.

# CI/CD with Jenkins — DevOps Internship Task

## Objective
Implement a basic CI/CD pipeline using Jenkins and Docker to automate build, test, containerization, and deployment.

## Tools Used
- Jenkins
- Docker
- GitHub
- Maven (for build) — replaceable

## Pipeline Stages
1. **Checkout** — Pull code from Git
2. **Build** — Compile the application
3. **Test** — Run automated tests
4. **Docker Build & Push** — Create and upload Docker image
5. **Deploy** — Run container on server

## How to Run Locally
```bash
mvn clean package
docker build -t my-app .
docker run -d -p 80:80 my-app
