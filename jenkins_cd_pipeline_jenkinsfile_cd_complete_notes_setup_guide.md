# 🚀 Jenkins CD Pipeline (`Jenkinsfile.cd`) — Complete Notes & Setup Guide

## 1. Best Practice: Separating CI and CD
In real-world DevOps, keeping **CI (Continuous Integration)** and **CD (Continuous Deployment)** in separate files and separate Jenkins jobs is a standard best practice:

* **CI Pipeline (`Jenkinsfile`):** Scoped strictly to code checkout, Docker image builds, Trivy security scanning, and pushing images to Docker Hub (`docker push`). It does not include `docker run`.
* **CD Pipeline (`Jenkinsfile.cd`):** Scoped strictly to pulling the latest images from Docker Hub (`docker pull`), removing old containers, and deploying updated containers to the VM (`docker run`).
* **Key Benefits:**
  * **Separation of Concerns:** Build and deployment responsibilities remain cleanly decoupled.
  * **Independent Re-run & Rollback:** Deployments or rollbacks can be executed directly via the CD pipeline without rebuilding images.
  * **Future Scalability:** When migrating from `docker run` to **Kubernetes (Rolling Update / Rollback)**, only the CD pipeline needs to be updated—the CI pipeline remains untouched.

---

## 2. Complete `Jenkinsfile.cd` Code (As-Is)

Save this file in the **root directory** of your repository as **`Jenkinsfile.cd`**:

```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_USER     = 'rajveerdivrala'
        BACKEND_IMAGE      = "${DOCKERHUB_USER}/three-tier-backend:latest"
        FRONTEND_IMAGE     = "${DOCKERHUB_USER}/three-tier-frontend:latest"
        DOCKER_NETWORK     = 'three-tier-net'
        BACKEND_CONTAINER  = 'backend'
        FRONTEND_CONTAINER = 'frontend'
    }

    stages {
        stage('Pull Latest Images') {
            steps {
                sh '''
                    docker pull ${BACKEND_IMAGE}
                    docker pull ${FRONTEND_IMAGE}
                '''
            }
        }

        stage('Deploy Containers to VM') {
            steps {
                sh '''
                    # Ensure the Docker network exists
                    docker network create ${DOCKER_NETWORK} 2>/dev/null || true

                    # Stop and remove existing containers if they exist
                    docker stop ${BACKEND_CONTAINER} ${FRONTEND_CONTAINER} 2>/dev/null || true
                    docker rm ${BACKEND_CONTAINER} ${FRONTEND_CONTAINER} 2>/dev/null || true

                    # Run updated containers (adjust -p and -e flags as needed)
                    docker run -d \
                      --name ${BACKEND_CONTAINER} \
                      --network ${DOCKER_NETWORK} \
                      --restart unless-stopped \
                      -p 5000:5000 \
                      ${BACKEND_IMAGE}

                    docker run -d \
                      --name ${FRONTEND_CONTAINER} \
                      --network ${DOCKER_NETWORK} \
                      --restart unless-stopped \
                      -p 80:80 \
                      ${FRONTEND_IMAGE}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps --filter "name=${BACKEND_CONTAINER}" --filter "name=${FRONTEND_CONTAINER}"
                '''
            }
        }
    }

    post {
        success {
            echo "CD deployment succeeded! Backend and frontend containers are updated and running."
        }
        failure {
            echo "CD deployment failed! Check container logs, ports, and network settings."
        }
    }
}
```

---

## 3. Step-by-Step Breakdown of Pipeline Stages

### 🔹 `environment` Block
* `DOCKERHUB_USER`, `BACKEND_IMAGE`, and `FRONTEND_IMAGE`: Define the image names and `:latest` tags to pull from Docker Hub.
* `DOCKER_NETWORK`: Creates a custom bridge network (`three-tier-net`) so the `backend` and `frontend` containers can communicate using container names.
* `BACKEND_CONTAINER` / `FRONTEND_CONTAINER`: Define consistent container names so they can be easily tracked, stopped, and removed on every deployment.

### 🔹 Stage 1: `Pull Latest Images`
* Downloads (`docker pull`) the latest `backend` and `frontend` images from Docker Hub onto the VM.
* Because images are pulled from a public repository, Docker Hub login is not required here (unlike `docker push` in CI, which requires credentials).

### 🔹 Stage 2: `Deploy Containers to VM`
1. **Network Setup:** `docker network create three-tier-net 2>/dev/null || true` — Ignores the error and proceeds if the network already exists.
2. **Cleanup Old Containers:**
   * `docker stop backend frontend 2>/dev/null || true`
   * `docker rm backend frontend 2>/dev/null || true`
   * **Why is this required?** Without removing the old containers, running `docker run` with the same name (`--name`) and host port (`-p 5000:5000` / `-p 80:80`) causes a **Name/Port Conflict Error**.
   * *(Note: `--remove-orphans` applies only to `docker compose`; direct `docker run` workflows use `docker stop` and `docker rm`.)*
3. **Start Updated Containers:**
   * `--restart unless-stopped`: Automatically restarts containers when the VM reboots.
   * Adjust `-p` (ports) and `-e` (environment variables) flags as needed for your application.

### 🔹 Stage 3: `Verify Deployment`
* Runs `docker ps --filter ...` to confirm both updated containers are running cleanly in the `Up` state.

### 🔹 `post` Block
* Prints a confirmation message on success and instructs you to check container logs, ports, and network settings on failure.

---

## 4. Steps to Configure the CD Job in Jenkins

1. On the Jenkins dashboard, click **New Item**.
2. Enter a job name (e.g., `three-tier-cd`), select **Pipeline**, and click **OK**.
3. Under the **Triggers** section:
   * ✅ Check **GitHub hook trigger for GITScm polling**.
4. Under the **Pipeline** section:
   * **Definition:** Select `Pipeline script from SCM`.
   * **SCM:** Select `Git` and paste your GitHub Repository URL.
   * **Credentials:** Leave empty (None) for a public repository.
   * **Branch Specifier:** Set to `*/main` (or `main`).
   * **Script Path:** Enter **`Jenkinsfile.cd`**.
5. Click **Save**.

---

## 5. Important Practical Notes (Key Takeaways)

* **First-Time Webhook Sync:** After creating a new CD job, Jenkins requires at least **one manual Build Now** (or Save + initial run) to register the GitHub webhook event mapping. After that, every `git push` triggers both CI and CD via webhook.
* **Auto-Triggering CD After CI (Optional):** If you want CD to run only after CI succeeds, add `build job: 'three-tier-cd'` at the end of your CI `Jenkinsfile`, or enable **"Build after other projects are built"** in the CD job configuration.
* **Downtime (Outage) vs. Kubernetes:**
  * With direct `docker run`, stopping the old container and starting the new one introduces a few seconds of **brief downtime**—completely acceptable for small apps and lab setups.
  * For zero-downtime deployments and multi-pod scaling, the next step is migrating to **Kubernetes (Rolling Update & Rollback)**.