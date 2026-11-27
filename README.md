# Jenkins CI/CD Pipeline: Automated Nginx Deployment & Dockerfile Generation

A hands-on DevOps practice project demonstrating automated CI/CD pipeline orchestration using **Jenkins**, **GitHub**, and **Docker**. 

This project focuses strictly on pipeline mechanics—source control integration, multi-stage execution, container lifecycle management, and dynamic artifact generation—using a lightweight `nginx:alpine` base image to avoid unnecessary application-level overhead.

## 🛠️ Tech Stack
* **CI/CD Server:** Jenkins (Declarative Pipeline)
* **Version Control:** Git & GitHub
* **Containerization:** Docker (`nginx:alpine`)

## ⚙️ Pipeline Architecture & Stages
The declarative `Jenkinsfile` automates the workflow across four structured stages:

1. **Git Clone:** Connects to the GitHub repository and checks out the `main` branch into the Jenkins workspace.
2. **Pull Nginx Image:** Fetches the official, lightweight `nginx:alpine` image directly from Docker Hub.
3. **Run Container:** Cleans up any conflicting existing container instances, deploys the Nginx container in detached mode (`-d`) with port mapping (`8080:80`), and verifies its running status.
4. **Generate Dockerfile:** Dynamically constructs a `Dockerfile` inside the Jenkins workspace using environment variables (`writeFile`) and validates the generated artifact via console logs.

```mermaid
flowchart LR
    A["GitHub Repo<br/>ci-Jenkinsfile, cd-Jenkinsfile"] -->|"1. Clone main"| B["AWS EC2 Host<br/>Jenkins + Docker"]
    B -->|"2. Pull and Build"| C["Custom Nginx Image<br/>nginx:alpine"]
    C -->|"3. Trigger CD"| D["Jenkins CD Job<br/>deployment.yaml, service.yaml"]
    D -->|"4. kubectl apply<br/>kubeconfig-cred"| E["Amazon EKS Cluster<br/>2 Replicas + LoadBalancer"]
```

# CI Pipeline (ci-Jenkinsfile)
Git Clone: Connects to the GitHub repository and checks out the main branch into the Jenkins workspace.

Pull Docker Image: Fetches the official, lightweight nginx:alpine base image.

Build Custom Nginx Image: Dynamically writes a Dockerfile (writeFile) exposing port 80 and running Nginx in foreground mode (nginx -g "daemon off;"), then builds the custom Docker image.

CD Trigger: Triggers the downstream CD Pipeline job once the CI stages finish.

# CD Pipeline (cd-Jenkinsfile)
Generate Kubernetes Manifests: Creates deployment.yaml (nginx-deployment with 2 replicas on port 80) and service.yaml (nginx-service of type LoadBalancer exposing port 80).

Authenticate to EKS: Uses Jenkins withCredentials with file credential ID kubeconfig-cred to inject KUBECONFIG securely at runtime.

Deploy & Verify on Kubernetes: Runs kubectl cluster-info, applies deployment.yaml and service.yaml, and verifies rollout and service status via kubectl get deployment nginx-deployment and kubectl get svc nginx-service.

## 🚀 Prerequisites
* Jenkins installed and running with the **Pipeline** and **Git** plugins enabled.
* Docker installed on the Jenkins agent/host machine, with permissions configured for the `jenkins` user to execute Docker commands.
* Port `8080` (or your configured `HOST_PORT`) available on the host machine.

## 📋 How to Run
1. Create a new **Pipeline** job in Jenkins.
2. Point the pipeline definition to this repository (or paste the declarative pipeline script directly into the Jenkins job configuration).
3. Update the `url` in the `Git Clone` stage to match this repository's HTTPS URL.
4. Click **Build Now** and monitor the **Console Output** to verify each stage completes successfully.
5. Once the `Run Container` stage finishes, open `http://localhost:8080` in a browser to confirm Nginx is serving traffic.

## 🧹 Cleanup
To stop and remove the practice container after testing:
```bash
docker rm -f practice-nginx-container
