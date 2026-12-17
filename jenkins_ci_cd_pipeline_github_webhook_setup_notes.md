# Jenkins CI/CD Pipeline & GitHub Webhook Setup Notes

This document records the complete step-by-step process for our 3-Tier DevOps Hands-On project, including the `Jenkinsfile`, pushing to GitHub, configuring the Jenkins Pipeline and GitHub Webhook, extracting GitHub Webhook IP ranges, and adding Inbound Rules in the AWS EC2 Security Group.

---

## 1. Creating the `Jenkinsfile` in the Repository Root

We created the following `Jenkinsfile` in the root folder of our local project repository (where the backend `Dockerfile` is located in `./backend` and the frontend `Dockerfile` is located in `./frontend`):

```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'rajveerdivrala'
        DOCKERHUB_CREDS_ID = 'dockerhub-creds'
        BACKEND_IMAGE = "${DOCKERHUB_USER}/three-tier-backend"
        FRONTEND_IMAGE = "${DOCKERHUB_USER}/three-tier-frontend"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh """
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} -t ${BACKEND_IMAGE}:latest ./backend
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} -t ${FRONTEND_IMAGE}:latest ./frontend
                """
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh """
                    trivy image --exit-code 0 --severity HIGH,CRITICAL ${BACKEND_IMAGE}:${IMAGE_TAG}
                    trivy image --exit-code 0 --severity HIGH,CRITICAL ${FRONTEND_IMAGE}:${IMAGE_TAG}
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKERHUB_CREDS_ID}", usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh """
                        echo "\$DH_PASS" | docker login -u "\$DH_USER" --password-stdin
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:latest
                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${FRONTEND_IMAGE}:latest
                    """
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
```

### Key Point:
* **`DOCKERHUB_CREDS_ID = 'dockerhub-creds'`**: Instead of hardcoding a token (PAT) or password directly in the file, we reference the Credential `ID` configured in Jenkins Credentials.

---

## 2. Pushing `Jenkinsfile` to GitHub

After saving `Jenkinsfile` in the project root directory, we staged, committed, and pushed it to GitHub from the local terminal (Git Bash):

```bash
git add .
git commit -m "Add Jenkinsfile for CI/CD pipeline"
git push
```
*(Note: On Windows, you may see a normal `LF will be replaced by CRLF` warning during `git add .`, which is not an error.)*

---

## 3. Setting Up Credentials and Pipeline Job in Jenkins (Step-by-Step)

### A. Adding Docker Hub Credentials (`Manage Jenkins`)
1. On the Jenkins dashboard, go to **Manage Jenkins → Credentials**.
2. Click **System → Global credentials (unrestricted) → Add Credentials**.
3. **Kind:** Select `Username with password`.
4. **Username:** Enter your Docker Hub username.
5. **Password:** Enter your Docker Hub Personal Access Token (PAT).
6. **ID:** Enter `dockerhub-creds` (this matches `DOCKERHUB_CREDS_ID` in the `Jenkinsfile`) and click **Create**.

### B. Configuring the Jenkins Pipeline Job
1. On the Jenkins dashboard, click **New Item**.
2. Enter a job name (e.g., `three-tier-cicd`), select **Pipeline**, and click **OK**.
3. Under **Build Triggers**, check (enable) **GitHub hook trigger for GITScm polling** so the job automatically triggers on incoming GitHub webhook events.
4. Under **Pipeline**:
   * **Definition:** Select `Pipeline script from SCM`.
   * **SCM:** Select `Git`.
   * **Repository URL:** Enter your GitHub repository URL.
   * **Branch Specifier:** Set to `*/main` (or your main branch).
   * **Script Path:** Enter `Jenkinsfile`.
5. Click **Save**.

---

## 4. Adding the Webhook in the GitHub Repository

1. Go to your GitHub repository's **Settings → Webhooks → Add webhook**.
2. **Payload URL:** Enter `http://<VM-PUBLIC-IP>:8080/github-webhook/`.
3. **Content type:** Select `application/json`.
4. **Which events would you like to trigger this webhook?:** Keep `Just the push event` selected.
5. Keep the **Active** checkbox enabled and click **Add webhook**.

---

## 5. Extracting Official GitHub Webhook IP Ranges

Because port `8080` in the AWS EC2 Security Group was initially open only to **My IP** (our laptop's IP), we fetched a clean list of GitHub's official webhook (`hooks`) IP ranges from the GitHub Meta API to allow webhook traffic:

```bash
curl -s https://api.github.com/meta | python3 -c "import sys, json; print('\n'.join(json.load(sys.stdin)['hooks']))"
```

### Retrieved Webhook `hooks` IPs / CIDR Ranges:
```text
9.234.106.48/28
9.234.98.160/28
9.234.98.176/28
192.30.252.0/22
185.199.108.0/22
140.82.112.0/20
143.55.64.0/20
2a0a:a440::/29
2606:50c0::/32
```

---

## 6. Adding Inbound Rules in the AWS EC2 Security Group

To allow incoming GitHub Webhook traffic on port `8080`, we added rules to the EC2 Security Group using the following steps:

1. In the AWS EC2 Console, open your VM's **Security Group → Inbound rules → Edit inbound rules**.
2. Keep the existing **Port `8080` (`My IP`)** rule intact so you can continue accessing the Jenkins UI from your laptop.
3. For each **IPv4 CIDR range** retrieved above, click **Add rule** and create a separate Inbound Rule:
   * **Type:** `Custom TCP`
   * **Port range:** `8080`
   * **Source:** `Custom` (each IPv4 CIDR range in its own rule):
     1. `9.234.106.48/28`
     2. `9.234.98.160/28`
     3. `9.234.98.176/28`
     4. `192.30.252.0/22`
     5. `185.199.108.0/22`
     6. `140.82.112.0/20`
     7. `143.55.64.0/20`
   *(Note: The last two entries, `2a0a:a440::/29` and `2606:50c0::/32`, are IPv6 CIDR ranges.)*
4. After adding all rules, click **Save rules**.