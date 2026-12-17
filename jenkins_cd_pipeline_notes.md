# 🚀 Jenkins CD Pipeline (`Jenkinsfile.cd`) — Complete Notes & Setup Guide

## 1. CI और CD को अलग रखने की Best Practice
रियल-वर्ल्ड DevOps में **CI (Continuous Integration)** और **CD (Continuous Deployment)** को अलग-अलग फ़ाइलों और अलग-अलग Jenkins जॉब्स में रखना एक स्टैंडर्ड बेस्ट प्रैक्टिस है:

* **CI Pipeline (`Jenkinsfile`):** केवल कोड चेकआउट, Docker इमेज बिल्ड, Trivy सिक्योरिटी स्कैन, और Docker Hub पर इमेज पुश (`docker push`) करने तक सीमित रहती है। इसमें `docker run` नहीं रखा जाता।
* **CD Pipeline (`Jenkinsfile.cd`):** केवल Docker Hub से लेटेस्ट इमेज पुल (`docker pull`) करने, पुराने कंटेनर्स हटाने, और VM पर नए कंटेनर्स डिप्लॉय (`docker run`) करने का काम करती है।
* **मुख्य फ़ायदे:**
  * **Separation of Concerns:** बिल्ड और डिप्लॉयमेंट की ज़िम्मेदारियाँ साफ़ अलग रहती हैं।
  * **Independent Re-run & Rollback:** बिना इमेज को दोबारा बिल्ड किए, सीधे CD पाइपलाइन चलाकर डिप्लॉयमेंट या रोलबैक किया जा सकता है।
  * **Future Scalability:** आगे चलकर जब हम `docker run` से **Kubernetes (Rolling Update / Rollback)** पर शिफ़्ट होंगे, तो सिर्फ़ CD पाइपलाइन अपडेट करनी होगी—CI पाइपलाइन को छूने की ज़रूरत नहीं पड़ेगी।

---

## 2. Complete `Jenkinsfile.cd` Code (As-Is)

इस फ़ाइल को रिपॉज़िटरी के **root फ़ोल्डर** में **`Jenkinsfile.cd`** नाम से सेव करें:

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

## 3. Pipeline Stages का Step-by-Step ब्रेकडाउन

### 🔹 `environment` Block
* `DOCKERHUB_USER`, `BACKEND_IMAGE`, और `FRONTEND_IMAGE`: Docker Hub से खींची जाने वाली इमेजेज़ के नाम और `:latest` टैग परिभाषित करता है।
* `DOCKER_NETWORK`: एक कस्टम ब्रिज नेटवर्क (`three-tier-net`) बनाता है ताकि `backend` और `frontend` कंटेनर्स आपस में कंटेनर-नाम से कम्युनिकेट कर सकें।
* `BACKEND_CONTAINER` / `FRONTEND_CONTAINER`: कंटेनर्स के नाम तय करता है ताकि हर डिप्लॉयमेंट में उन्हें आसानी से ट्रैक, स्टॉप और रिमूव किया जा सके।

### 🔹 Stage 1: `Pull Latest Images`
* Docker Hub से `backend` और `frontend` की नवीनतम इमेजेज़ को VM पर डाउनलोड (`docker pull`) करता है।
* क्योंकि पब्लिक रिपॉज़िटरी से इमेज पुल हो रही है, इसलिए यहाँ Docker Hub लॉगिन की ज़रूरत नहीं पड़ती (जबकि CI में `docker push` के लिए credentials ज़रूरी होते हैं)।

### 🔹 Stage 2: `Deploy Containers to VM`
1. **Network Setup:** `docker network create three-tier-net 2>/dev/null || true` — यदि नेटवर्क पहले से मौजूद है तो एरर इग्नोर करके आगे बढ़ता है।
2. **Cleanup Old Containers:**
   * `docker stop backend frontend 2>/dev/null || true`
   * `docker rm backend frontend 2>/dev/null || true`
   * **क्यों ज़रूरी है?** यदि पुराने कंटेनर्स न हटाए जाएँ, तो उसी नाम (`--name`) और उसी होस्ट पोर्ट (`-p 5000:5000` / `-p 80:80`) पर नया `docker run` चलाने पर **Name/Port Conflict Error** आ जाता है।
   * *(नोट: `--remove-orphans` सिर्फ़ `docker compose` की कमांड है; सीधे `docker run` में `docker stop` और `docker rm` का उपयोग होता है।)*
3. **Start Updated Containers:**
   * `--restart unless-stopped`: VM रीस्टार्ट होने पर कंटेनर्स अपने-आप वापस चालू हो जाते हैं।
   * अपनी एप्लिकेशन की ज़रूरत के अनुसार `-p` (ports) और `-e` (environment variables) फ़्लैग्स समायोजित किए जा सकते हैं।

### 🔹 Stage 3: `Verify Deployment`
* `docker ps --filter ...` चलाकर कन्फ़र्म करता है कि दोनों नए कंटेनर्स स्वस्थ रूप से `Up` स्टेटस में चल रहे हैं।

### 🔹 `post` Block
* डिप्लॉयमेंट सफल होने पर कन्फ़र्मेशन मैसेज और फ़ेल होने पर कंटेनर लॉग्स, पोर्ट्स व नेटवर्क चेक करने का निर्देश देता है।

---

## 4. Jenkins में CD Job कॉन्फ़िगर करने के स्टेप्स

1. Jenkins डैशबोर्ड पर **New Item** पर क्लिक करें।
2. जॉब का नाम दें (जैसे `three-tier-cd`), **Pipeline** सेलेक्ट करें, और **OK** दबाएँ।
3. **Triggers** सेक्शन में:
   * ✅ **GitHub hook trigger for GITScm polling** को चेक करें।
4. **Pipeline** सेक्शन में:
   * **Definition:** `Pipeline script from SCM` चुनें।
   * **SCM:** `Git` चुनें और अपना GitHub Repository URL पेस्ट करें।
   * **Credentials:** पब्लिक रेपो होने पर खाली (None) रहने दें।
   * **Branch Specifier:** `*/main` (या `main`) रखें।
   * **Script Path:** **`Jenkinsfile.cd`** लिखें।
5. **Save** पर क्लिक करें।

---

## 5. महत्त्वपूर्ण व्यावहारिक बातें (Key Takeaways)

* **पहली बार Webhook Sync:** नई CD जॉब बनाने के बाद Jenkins को पहली बार GitHub webhook इवेंट मैप करने के लिए कम से कम **एक मैन्युअल Build Now** (या Save + first run) की ज़रूरत होती है। उसके बाद हर `git push` पर CI और CD दोनों वेबहुक से ट्रिगर होने लगते हैं।
* **CI के बाद CD ऑटो-ट्रिगर (Optional):** यदि आप चाहते हैं कि CD तभी चले जब CI पूरी तरह सफल हो जाए, तो आप CI `Jenkinsfile` के अंत में `build job: 'three-tier-cd'` जोड़ सकते हैं या CD जॉब में **"Build after other projects are built"** सेट कर सकते हैं।
* **Downtime (Outage) vs. Kubernetes:**
  * सीधे `docker run` में पुराने कंटेनर हटाने और नए कंटेनर शुरू करने के बीच कुछ सेकंड का **brief downtime** आ सकता है—छोटी एप्लिकेशन और लैब सेटअप के लिए यह पूरी तरह सही है।
  * ज़ीरो-डाउनटाइम और मल्टी-पॉड स्केलिंग के लिए अगले चरण में हम इसे **Kubernetes (Rolling Update & Rollback)** पर माइग्रेट करेंगे।