# Three-Tier DevOps Project — Complete Lab Notes

## 1. Project Overview & Architecture

यह एक **Three-Tier Web Application** है जिसे कंटेनराइज़ करके Docker और Docker Compose के माध्यम से डिप्लॉय किया जा रहा है:

1. **Frontend Tier (`nginx:alpine`):** स्टैटिक HTML/UI सर्व करने और `/api/` रिक्वेस्ट्स को Backend पर प्रॉक्सी करने के लिए हल्का वेब सर्वर (Port `80`).

2. **Backend Tier (`python:3.12-slim` + Uvicorn):** REST API और बिज़नेस लॉजिक के लिए (Port `8000`).

3. **Database Tier (`postgres:16-alpine`):** डेटा स्टोरेज के लिए रिलेशनल डेटाबेस (Port `5432`).

### Project Directory Structure

```
three-tier-devops/
├── backend/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── database/
│   └── init.sql
└── docker-compose.yml

```

## 2. Dockerfiles & Nginx Configuration

### 2.1 Backend `Dockerfile` (`backend/Dockerfile`)

Python 3.12-slim बेस इमेज का उपयोग करके dependencies इंस्टॉल की गईं और Uvicorn सर्वर कॉन्फ़िगर किया गया:

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]

```

### 2.2 Frontend Nginx Configuration (`frontend/nginx.conf`)

Nginx को रिवर्स प्रॉक्सी (Reverse Proxy) के रूप में सेट किया गया ताकि `/api/` पर आने वाली रिक्वेस्ट्स `backend:8000` पर फ़ॉरवर्ड हो सकें:

```
server {
    listen 80;
    server_name _;

    # Frontend static files (index.html)
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy /api/* requests to FastAPI backend container on port 8000
    location /api/ {
        proxy_pass http://backend:8000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

#### फ़ॉर्मेट के मुख्य हिस्से

* **`listen 80;`:** Nginx को पोर्ट 80 पर ब्राउज़र की रिक्वेस्ट सुनने के लिए सेट करता है।

* **`location /`:** सामान्य रिक्वेस्ट्स पर `/usr/share/nginx/html` से `index.html` सर्व करता है।

* **`location /api/` और `proxy_pass http://backend:8000/;`:** `/api/...` वाली सभी कॉल्स को Docker नेटवर्क के भीतर `backend` कंटेनर के पोर्ट `8000` पर फ़ॉरवर्ड करता है (अंत के `/` के कारण `/api/health` → `http://backend:8000/health` और `/api/items` → `http://backend:8000/items` बनता है)।

* **`proxy_set_header ...`:** मूल क्लाइंट/होस्ट की जानकारी बैकएंड तक पहुँचाता है।

### 2.3 Frontend `Dockerfile` (`frontend/Dockerfile`)

Trivy सुरक्षा स्कैन के बाद Alpine पैकेजेज को अपग्रेड करने (`apk update && apk upgrade --no-cache`), डिफ़ॉल्ट फ़ाइलों को हटाने और कस्टम `index.html` व `nginx.conf` पैक करने के लिए अपडेटेड `Dockerfile`:

```
FROM nginx:alpine

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

## 3. Architectural Q&A & Key Concepts

### 3.1 Why We Don't Create a Separate `Dockerfile` for the Database

* **Pre-built Official Images:** PostgreSQL (`postgres:16-alpine`) जैसी ऑफिशियल इमेजेज पहले से ऑप्टिमाइज़्ड, सिक्योर और प्रोडक्शन-रेडी होती हैं।

* **No Custom Application Code:** डेटाबेस में हमें अपना कोई कोड कम्पाइल नहीं करना होता; केवल environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`) पास करने होते हैं।

* **Data Persistence via Volumes:** कंटेनर स्टेटलेस होते हैं, इसलिए डेटा सुरक्षित रखने के लिए कस्टम इमेज की जगह **Docker Volumes** (`pgdata`) का उपयोग किया जाता है।

* **When Needed:** कस्टम `Dockerfile` की ज़रूरत केवल तभी पड़ती है जब किसी विशेष कस्टम प्लगइन या प्री-लोडेड कॉन्फ़िगरेशन को इमेज के अंदर स्थायी रूप से बेक करना हो।

### 3.2 Why Separate `Dockerfile`s for Backend & Frontend (And No Single Combined Image)

* Python या Nginx की ऑफिशियल इमेज में केवल खाली रनटाइम/सर्वर होता है, हमारा सोर्स कोड (`app.py`, `index.html`) नहीं। इसलिए कोड पैक करने के लिए दोनों की अलग `Dockerfile` बनती है।

* पूरे ऐप को मिलाकर **एक सिंगल कंबाइंड `Dockerfile` या एक इमेज नहीं बनाई जाती**। हर सर्विस की अपनी अलग इमेज बनती है और अलग-अलग रजिस्ट्री (Docker Hub) पर पुश होती है।

* तीनों अलग-अलग कंटेनरों को एक साथ जोड़ने के लिए `docker-compose.yml` का उपयोग किया जाता है।

### 3.3 3-Tier Architecture: Nginx Reverse Proxy, `/api/health` और `/api/items` Flow

#### 1. Request Flow कैसे काम करता है?

1. यूज़र ब्राउज़र में `http://<VM_PUBLIC_IP>` (Port `80`) खोलता है, जिससे Nginx से `index.html` लोड होता है।

2. `index.html` के अंदर लिखा JavaScript क्रम से दो API कॉल्स भेजता है:

   * **पहली कॉल (`/api/health`):** यह जाँचने के लिए कि Backend सेवा चालू है या नहीं।

   * **दूसरी कॉल (`/api/items`):** Backend के ज़रिए PostgreSQL डेटाबेस से `items` की सूची लाने के लिए।

#### 2. `"Backend unreachable"` एरर क्यों आ रहा था?

* ब्राउज़र सीधे `backend:8000` को नहीं पहचान सकता, इसलिए वह उसी डोमेन/IP के `/api/health` पर रिक्वेस्ट भेजता है।

* बिना `proxy_pass` नियम के Nginx `/api/health` को अपने लोकल स्टैटिक फ़ोल्डर (`/usr/share/nginx/html/api/health`) में खोजता है और फ़ाइल न मिलने पर **`404 Not Found`** दे देता है।

* पहली कॉल (`/api/health`) फेल होते ही JavaScript का `catch` ब्लॉक चल जाता है, नीचे की `/api/items` कॉल चल ही नहीं पाती, और स्क्रीन पर **`Backend unreachable`** दिखने लगता है।

#### 3. पहले अलग-अलग टेस्ट क्यों किया गया? (Best Practice)

* **Independent Verification:** पहले तीनों tiers को स्वतंत्र रूप से चलाकर जाँचा गया कि हर कंटेनर अकेले सही काम कर रहा है या नहीं:

  * `curl http://localhost:8000/health` और `curl http://localhost:8000/items` → Backend और PostgreSQL कनेक्शन (`status: ok`) सत्यापित।

  * `curl http://localhost` → Nginx से `index.html` सर्व होना सत्यापित।

* **Integration via Reverse Proxy:** जब दोनों tiers अलग से सही चल गए, तब उन्हें `nginx.conf` में `proxy_pass` जोड़कर एक साथ जोड़ा जाता है ताकि ब्राउज़र को एक ही एंट्री पॉइंट (Port `80`) से पूरा 3-Tier डेटा मिल सके।

#### 4. समाधान: `nginx.conf` में Reverse Proxy सेटअप

`frontend/nginx.conf` फ़ाइल बनाकर `/api/` ट्रैफ़िक को `backend:8000` पर फ़ॉरवर्ड करना होगा:

```
server {
    listen 80;
    server_name _;

    # Frontend static files (index.html)
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy /api/* requests to FastAPI backend container on port 8000
    location /api/ {
        proxy_pass http://backend:8000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

#### फ़ॉर्मेट के मुख्य हिस्से

* **`listen 80;`:** Nginx को पोर्ट 80 पर ब्राउज़र की रिक्वेस्ट सुनने के लिए सेट करता है।

* **`location /`:** सामान्य रिक्वेस्ट्स पर `/usr/share/nginx/html` से `index.html` सर्व करता है।

* **`location /api/` और `proxy_pass http://backend:8000/;`:** `/api/...` वाली सभी कॉल्स को Docker नेटवर्क के भीतर `backend` कंटेनर के पोर्ट `8000` पर फ़ॉरवर्ड करता है (अंत के `/` के कारण `/api/health` → `http://backend:8000/health` और `/api/items` → `http://backend:8000/items` बनता है)।

* **`proxy_set_header ...`:** मूल क्लाइंट/होस्ट की जानकारी बैकएंड तक पहुँचाता है।

## 4. Building & Verifying Docker Images

### 4.1 Build Commands

संबंधित फ़ोल्डर के अंदर जाकर (या `-f` और context पाथ देकर) इमेजेज बिल्ड की गईं:

```
# Backend Image Build
cd ~/three-tier-devops/backend
docker build -t my-backend:1.0 .

# Frontend Image Build
cd ~/three-tier-devops/frontend
docker build -t my-frontend:1.0 .

```

* **`-t <name>:<tag>`:** इमेज का नाम और वर्शन टैग सेट करता है।

* **`.` (Dot):** Current directory को **build context** के रूप में सेट करता है और वहीं मौजूद `Dockerfile` को पिक करता है।

### 4.2 Verification Commands & Output Understanding

```
docker images
docker image inspect my-backend:1.0
docker history my-backend:1.0

```

* `docker images` चलाने पर `my-backend:1.0` और `my-frontend:1.0` के साथ `python:3.12-slim` और `nginx:alpine` भी दिखते हैं क्योंकि Docker पहले Base Images को लोकल कैश में Pull करता है और उन्हीं के ऊपर नई लेयर्स बनाकर कस्टम इमेज तैयार करता है।

* `pip install` के दौरान दिखने वाली `Running pip as the 'root' user` चेतावनी (`WARNING`) कंटेनर के अंदर सामान्य है और बिल्ड को प्रभावित नहीं करती।

## 5. Orchestrating Three-Tier Application (`docker-compose.yml`)

तीनों सर्विसेज़ (`db`, `backend`, और `frontend`) को एक ही ब्रिज नेटवर्क (`app-net`) पर जोड़ने, डेटा परसिस्टेंस (`pgdata` volume) देने और हेल्थचेक के साथ चलाने के लिए प्रोजेक्ट के रूट फ़ोल्डर में `docker-compose.yml` तैयार की गई:

```
services:
  db:
    image: postgres:16-alpine
    container_name: three-tier-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppassword
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - app-net

  backend:
    image: three-tier-backend:local
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: three-tier-backend
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: postgresql://appuser:apppassword@db:5432/appdb
    ports:
      - "8000:8000"
    networks:
      - app-net

  frontend:
    image: three-tier-frontend:local
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: three-tier-frontend
    restart: unless-stopped
    depends_on:
      - backend
    ports:
      - "80:80"
    networks:
      - app-net

volumes:
  pgdata:

networks:
  app-net:
    driver: bridge

```

### Key Compose Commands

```
cd ~/three-tier-devops
docker compose up -d --build
docker compose ps

```

* **`-d` (Detached Mode):** कंटेनर्स को बैकग्राउंड में चलाता है ताकि टर्मिनल फ़्री रहे।

* **`--build`:** स्टार्ट करने से पहले Dockerfiles से इमेजेज को रीबिल्ड करता है ताकि नए बदलाव लागू हों।

## 6. Issues & Troubleshooting Log

### Issue 1: `E212: Can't open file for writing` in Vi/Vim

* **Cause:** `backend/` डायरेक्टरी मौजूद न होना या फ़ाइल पाथ/परमिशन की कमी।

* **Fix:** पहले `mkdir -p backend` चलाकर डायरेक्टरी बनाई और फिर `vi backend/Dockerfile` में फ़ाइल सेव की।

### Issue 2: `permission denied` on `/var/run/docker.sock` During `docker build`

* **Error Message:**

  ```
  time="2026-12-16T14:45:15Z" level=error msg="Can't add file /home/ubuntu/three-tier-devops/backend/Dockerfile to tar: io: read/write on closed pipe"
  permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
  
  ```

* **Root Cause:** यूज़र को `docker` ग्रुप में जोड़ने (`usermod`) के बाद भी पुराने सक्रिय SSH सेशन में ग्रुप परमिशन लागू नहीं हुई थी (और Ubuntu EC2 पर डिफ़ॉल्ट पासवर्ड न होने से `newgrp docker` पासवर्ड माँग रहा था)।

* **Resolution:**

  ```
  sudo usermod -aG docker $USER
  sudo su - $USER
  groups
  
  ```

  *`sudo su - $USER` बिना पासवर्ड के नया लॉगिन सेशन शुरू करता है, जिससे `docker` ग्रुप की परमिशन तुरंत एक्टिव हो जाती है।*

### Issue 3: `unknown shorthand flag: 'd' in -d` / `docker-compose: command not found`

* **Cause:** सिस्टम पर Docker Compose प्लगइन इंस्टॉल नहीं था।

* **Resolution:**

  ```
  sudo apt-get update
  sudo apt-get install -y docker-compose-plugin
  docker compose version
  
  ```

### Issue 4: UI Showing `3-Tier DevOps Hands-On Application — Backend unreachable`

* **Symptom & Root Cause:**
  VM के Public IP (`http://<VM_PUBLIC_IP>`) को ब्राउज़र में खोलने पर Frontend (`index.html`) पोर्ट 80 से खुल रहा था, लेकिन उसके अंदर का JavaScript `http://<VM_PUBLIC_IP>/api/health` पर कॉल भेज रहा था। Nginx को यह नहीं पता था कि `/api/` वाली रिक्वेस्ट को `backend:8000` कंटेनर पर भेजना है, इसलिए रिक्वेस्ट backend तक नहीं पहुँच पा रही थी और पेज पर `"Backend unreachable"` दिख रहा था।

* **Resolution (Nginx में `/api/` Reverse Proxy जोड़कर):**

  1. **`frontend/nginx.conf` फ़ाइल बनाई:**

     ```
     server {
         listen 80;
         server_name _;
     
         # Frontend static files (index.html)
         location / {
             root /usr/share/nginx/html;
             index index.html;
             try_files $uri $uri/ /index.html;
         }
     
         # Reverse proxy /api/* requests to FastAPI backend container on port 8000
         location /api/ {
             proxy_pass http://backend:8000/;
             proxy_http_version 1.1;
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_set_header X-Forwarded-Proto $scheme;
         }
     }
     
     ```

     *(ध्यान दें: `proxy_pass http://backend:8000/;` के अंत में `/` होने से `/api/health` आगे `backend:8000/health` पर जाता है।)*

  2. **`frontend/Dockerfile` को अपडेट किया ताकि वह `nginx.conf` इस्तेमाल करे:**

     ```
     FROM nginx:alpine
     
     # Remove default static assets and default config
     RUN rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf
     
     # Copy frontend files and custom Nginx reverse-proxy configuration
     COPY index.html /usr/share/nginx/html/index.html
     COPY nginx.conf /etc/nginx/conf.d/default.conf
     
     EXPOSE 80
     
     CMD ["nginx", "-g", "daemon off;"]
     
     ```

  3. **कंटेनर्स को रीबिल्ड करके चलाया:**

     ```
     docker compose up -d --build
     
     ```

### Issue 5: `KeyError: 'ContainerConfig'` & `E: Unable to locate package docker-compose-plugin`

* **Symptom & Error Messages:**

  1. दोबारा `docker-compose` से बिल्ड/अप चलाने पर एरर आया:

     ```
     KeyError: 'ContainerConfig'
     
     ```

  2. प्लगइन इंस्टॉल करने की कोशिश करने पर एरर आया:

     ```
     sudo apt-get update
     sudo apt-get install -y docker-compose-plugin
     # Output:
     # E: Unable to locate package docker-compose-plugin
     
     ```

* **Root Cause:**

  1. सिस्टम में `/usr/bin/docker-compose` पर पुराना **v1 (`1.29.2`)** वर्जन चल रहा था, जो नए Docker Engine के साथ इनकम्पैटिबल होने के कारण `KeyError: 'ContainerConfig'` देता है।

  2. Ubuntu के डिफ़ॉल्ट `apt` रिपॉज़िटरी में Docker की आधिकारिक repository के बिना `docker-compose-plugin` उपलब्ध नहीं होता (और पुरानी `docker-compose` v1 ही `apt` से आई थी)।

* **Resolution (Added Official Docker APT Repository & Installed `docker-compose-plugin`):**

  ```
  sudo apt-get update
  sudo apt-get install -y ca-certificates curl gnupg
  sudo install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  
  echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
  sudo apt-get update
  sudo apt-get install -y docker-compose-plugin
  
  ```

* **Verification:**

  ```
  docker compose version
  # Output:
  # Docker Compose version v5.8.1
  
  ```

## 7. Security Scanning with Trivy

### 7.1 Installing Trivy on VM

Ubuntu की डिफ़ॉल्ट `apt` रिपॉज़िटरी में `trivy` उपलब्ध न होने के कारण ऑफिशियल Aqua Security इंस्टॉल स्क्रिप्ट का उपयोग करके बाइनरी को सीधे `/usr/local/bin` में इंस्टॉल किया गया:

```
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
trivy --version

```

### 7.2 Frontend Image Trivy Scan & Vulnerability Remediation

* **Findings:**
  Trivy से जब फ्रंटएंड इमेज को स्कैन किया गया, तो वहाँ पर:

  1. **`busybox`** में **HIGH severity** vulnerability मिली (फ़िक्स्ड वर्ज़न उपलब्ध था)।

  2. **`zlib`** में **MEDIUM severity** vulnerability मिली (फ़िक्स्ड वर्ज़न उपलब्ध था)।

* **Root Cause & Fix:**
  चूँकि `nginx`, `busybox`, और `zlib` तीनों `nginx:alpine` बेस इमेज का ही हिस्सा हैं, इसलिए:

  1. सबसे पहले `docker pull nginx:alpine` चलाकर `nginx:alpine` की लेटेस्ट इमेज पुल की गई।

  2. इसके बाद `frontend/Dockerfile` को अपडेट किया गया ताकि बिल्ड के समय `apk update && apk upgrade --no-cache` चलकर सभी पैकेजेज (जैसे `busybox` और `zlib`) लेटेस्ट सिक्योर वर्ज़न पर अपग्रेड हो जाएँ:

```
FROM nginx:alpine

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

* **Rebuilding Stack & Verification:**

  * अपडेटेड `Dockerfile` से नई फ्रंटएंड इमेज बनाने के लिए पुराने कंटेनर्स को हटाकर (`docker compose down --remove-orphans`) दोबारा `docker compose up -d --build` चलाया जाएगा।

### 7.3 Backend Image Trivy Scan & Filtering Fixable High Vulnerabilities

* **Initial Scan Findings (`three-tier-backend:local`):**
  जब `three-tier-backend:local` इमेज को Trivy से स्कैन किया गया, तो OS पैकेजेज और Python पैकेजेज में निम्नलिखित इशूज़ सामने आए:

  ```
  # OS Packages (Debian)
  (UNKNOWN: 49, LOW: 669, MEDIUM: 171, HIGH: 54, CRITICAL: 0)
  
  # Python (python-pkg)
  Total: 10 (UNKNOWN: 0, LOW: 2, MEDIUM: 4, HIGH: 4, CRITICAL: 0)
  
  ```

* **Fast Triage Approach (Filtering Only Fixable `HIGH` Vulnerabilities):**
  इतने सारे इशूज़ को तेज़ी से हल करने के लिए पहले केवल उन्हीं **HIGH severity** vulnerabilities को फ़िल्टर करके स्कैन किया गया जिनका **fixed version** उपलब्ध है:

  ```
  trivy image --severity HIGH --ignore-unfixed three-tier-backend:local
  
  ```