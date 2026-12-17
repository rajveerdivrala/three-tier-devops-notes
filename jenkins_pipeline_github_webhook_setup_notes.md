# Jenkins CI/CD Pipeline & GitHub Webhook Setup Notes

इस डॉक्यूमेंट में हमारे 3-Tier DevOps Hands-On प्रोजेक्ट के लिए तैयार की गई `Jenkinsfile`, GitHub पर पुश करने के चरण, Jenkins Pipeline व Webhook कॉन्फ़िगरेशन, GitHub Webhook IP रेंज निकालने की कमांड और AWS EC2 Security Group में Inbound Rules जोड़ने की पूरी स्टेप-बाय-स्टेप प्रक्रिया दर्ज है।

---

## 1. रिपॉज़िटरी रूट में `Jenkinsfile` बनाना

हमने अपने लोकल प्रोजेक्ट रिपॉज़िटरी के रूट फ़ोल्डर में नीचे दी गई `Jenkinsfile` तैयार की (जहाँ `backend` की `Dockerfile` `./backend` में और `frontend` की `Dockerfile` `./frontend` में स्थित है):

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

### मुख्य बिंदु:
* **`DOCKERHUB_CREDS_ID = 'dockerhub-creds'`**: यहाँ सीधा टोकन (PAT) या पासवर्ड लिखने के बजाय Jenkins Credentials में सेट की गई Credential `ID` का उपयोग किया गया है।

---

## 2. `Jenkinsfile` को GitHub पर पुश करना

`Jenkinsfile` को प्रोजेक्ट के रूट डायरेक्टरी में सेव करने के बाद हमने लोकल टर्मिनल (Git Bash) से इसे स्टेज, कमिट और GitHub पर पुश किया:

```bash
git add .
git commit -m "Add Jenkinsfile for CI/CD pipeline"
git push
```
*(नोट: Windows पर `git add .` के समय `LF will be replaced by CRLF` की सामान्य चेतावनी आ सकती है, जो कोई एरर नहीं है।)*

---

## 3. Jenkins में Credentials और Pipeline Job सेटअप (Step-by-Step)

### A. Docker Hub Credentials जोड़ना (`Manage Jenkins`)
1. Jenkins डैशबोर्ड पर **Manage Jenkins → Credentials** में जाएँ।
2. **System → Global credentials (unrestricted) → Add Credentials** पर क्लिक करें।
3. **Kind:** `Username with password` चुनें।
4. **Username:** अपना Docker Hub यूज़रनेम डालें।
5. **Password:** अपना Docker Hub Personal Access Token (PAT) डालें।
6. **ID:** `dockerhub-creds` लिखें (यही ID `Jenkinsfile` में `DOCKERHUB_CREDS_ID` में दी गई है) और **Create** पर क्लिक करें।

### B. Jenkins Pipeline Job कॉन्फ़िगर करना
1. Jenkins डैशबोर्ड पर **New Item** पर क्लिक करें।
2. जॉब का नाम दें (जैसे `three-tier-cicd`), **Pipeline** चुनें और **OK** पर क्लिक करें।
3. **Build Triggers** सेक्शन में **GitHub hook trigger for GITScm polling** को चेक (enable) करें—ताकि GitHub से आने वाले webhook इवेंट पर जॉब अपने-आप ट्रिगर हो सके।
4. **Pipeline** सेक्शन में:
   * **Definition:** `Pipeline script from SCM` चुनें।
   * **SCM:** `Git` चुनें।
   * **Repository URL:** अपनी GitHub रिपॉज़िटरी का URL दें।
   * **Branch Specifier:** `*/main` (या अपनी मुख्य ब्रांच) सेट करें।
   * **Script Path:** `Jenkinsfile` रखें।
5. **Save** पर क्लिक करें।

---

## 4. GitHub Repository में Webhook जोड़ना

1. अपनी GitHub रिपॉज़िटरी के **Settings → Webhooks → Add webhook** पर जाएँ।
2. **Payload URL:** `http://<VM-PUBLIC-IP>:8080/github-webhook/` डालें।
3. **Content type:** `application/json` चुनें।
4. **Which events would you like to trigger this webhook?:** `Just the push event` चुने रखें।
5. **Active** चेकबॉक्स ऑन रखकर **Add webhook** पर क्लिक करें।

---

## 5. GitHub Webhook की आधिकारिक IP रेंजेस निकालना

चूँकि AWS EC2 Security Group में पोर्ट `8080` पहले केवल **My IP** (लैपटॉप के IP) के लिए खुला था, इसलिए GitHub Webhook को अनुमति देने के लिए हमने GitHub की आधिकारिक Meta API से `hooks` IP रेंजेस की साफ़-सुथरी लिस्ट निकाली:

```bash
curl -s https://api.github.com/meta | python3 -c "import sys, json; print('\n'.join(json.load(sys.stdin)['hooks']))"
```

### प्राप्त हुई Webhook `hooks` IPs / CIDR रेंजेस:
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

## 6. AWS EC2 Security Group में Inbound Rules जोड़ना

GitHub Webhook से आने वाले ट्रैफ़िक को पोर्ट `8080` पर अनुमति देने के लिए हमने EC2 Security Group में नीचे दिए गए चरणों से rules जोड़े:

1. AWS EC2 Console में अपने VM के **Security Group → Inbound rules → Edit inbound rules** खोलें।
2. Jenkins UI को अपने लैपटॉप से एक्सेस करने के लिए मौजूदा **Port `8080` (`My IP`)** वाला rule सुरक्षित रखा।
3. ऊपर निकाली गई प्रत्येक **IPv4 CIDR रेंज** के लिए **Add rule** पर क्लिक करते हुए एक-एक करके अलग-अलग नए Inbound Rules बनाए:
   * **Type:** `Custom TCP`
   * **Port range:** `8080`
   * **Source:** `Custom` (प्रत्येक IPv4 CIDR रेंज अलग rule में):
     1. `9.234.106.48/28`
     2. `9.234.98.160/28`
     3. `9.234.98.176/28`
     4. `192.30.252.0/22`
     5. `185.199.108.0/22`
     6. `140.82.112.0/20`
     7. `143.55.64.0/20`
   *(नोट: अंतिम दो `2a0a:a440::/29` और `2606:50c0::/32` IPv6 CIDR रेंजेस हैं।)*
4. सभी rules जोड़ने के बाद **Save rules** पर क्लिक किया।