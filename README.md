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

   ```text
+-------------------+        1. Clone (main)        +--------------------------+
|   GitHub Repo     | -----------------------------> |  AWS EC2 (Jenkins/Docker |
| - ci-Jenkinsfile  |                                |   Host)                  |
| - cd-Jenkinsfile  |                                | - Pull nginx:alpine      |
+-------------------+                                | - Generate Dockerfile    |
                                                     | - Build custom image     |
                                                     +------------+-------------+
                                                                  |
                                                                  | 2. Trigger CD job
                                                                  v
+-------------------+        3. Apply manifests        +--------------------------+
|  Amazon EKS       | <----------------------------- |  Jenkins CD Pipeline     |
| - Deployment      |       (with kubeconfig-cred)   | - deployment.yaml        |
|   (2 replicas)    |                                | - service.yaml           |
| - LoadBalancer    |                                | - kubectl apply & verify |
|   Service (80)    |                                +--------------------------+
+-------------------+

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
