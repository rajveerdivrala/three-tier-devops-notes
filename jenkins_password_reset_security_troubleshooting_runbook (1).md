# Jenkins Password Reset & Security Troubleshooting Runbook

This runbook covers the complete troubleshooting process, commands, scripts, and use cases for recovering a lost Admin password and re-enabling security during a Jenkins migration on an AWS Ubuntu VM (port `8080`, Jobs: `three-tier-ci`, `three-tier-cd`).

---

## Context
- **Environment:** AWS Ubuntu VM (Jenkins port `8080`, systemd managed)
- **Problem:** After restoring Jenkins data from the old VM, the admin username (`rajveerdivrala`) was known, but the password was lost.
- **Goal:** Regain Admin access without losing any jobs (`three-tier-ci`, `three-tier-cd`) or credentials (`dockerhub-creds`), and properly lock down security.

---

## Step 1: Temporarily Disable Security (`config.xml`)

**Use Case:** When the password is forgotten, set `<useSecurity>` to `false` in `config.xml` to open the Jenkins dashboard without logging in.

```bash
sudo systemctl stop jenkins
sudo cp /var/lib/jenkins/config.xml /var/lib/jenkins/config.xml.bak
sudo sed -i 's/<useSecurity>true<\/useSecurity>/<useSecurity>false<\/useSecurity>/' /var/lib/jenkins/config.xml
sudo systemctl start jenkins
```

### Issues Encountered After This Step:
- **Issue 1.1:** The **Users** and **Script Console** options were missing under `Manage Jenkins`.
  - **Reason:** When `<useSecurity>false</useSecurity>` is set, the Security Realm (`HudsonPrivateSecurityRealm`) is disabled, so Jenkins hides the user management menu.
- **Fix:** Access the Script Console directly via the URL `http://<NEW-VM-PUBLIC-IP>:8080/script` or enable the user database under **Manage Jenkins → Security**.

---

## Step 2: Password Reset & Creating a New Admin via Groovy Script Console

### 2.1 Script to Update an Existing User's Password
**Use Case:** Change the password of an existing user directly through the Script Console.

```groovy
import hudson.model.*
import jenkins.model.*
import hudson.security.*

def userId = "<admin-username>"
def newPass = "<new-password>"

def user = User.get(userId, false)
if (user != null) {
    def realm = Jenkins.get().getSecurityRealm()
    if (realm instanceof HudsonPrivateSecurityRealm) {
        def details = HudsonPrivateSecurityRealm.Details.fromPlainPassword(newPass)
        user.addProperty(details)
        user.save()
        println "Password updated for: " + userId
    } else {
        println "SecurityRealm is not HudsonPrivateSecurityRealm: " + realm.getClass()
    }
} else {
    println "User not found: " + userId
}
```

* **Error Encountered:** `SecurityRealm is not HudsonPrivateSecurityRealm: class hudson.security.SecurityRealm$None`
* **Reason:** Because security was turned off, the active Realm was `None`.

### 2.2 Creating a New `HudsonPrivateSecurityRealm` and `admin` Account
**Use Case:** When the Realm is `None`, set up a new database and `admin` account from the Script Console.

```groovy
import jenkins.model.*
import hudson.security.*

def instance = Jenkins.get()

// 1. Set Jenkins user database (signup off)
def realm = new HudsonPrivateSecurityRealm(false)
realm.createAccount("admin", "StrongAdminPass123!")
instance.setSecurityRealm(realm)

// 2. Give full access to logged-in users
def strategy = new FullControlOnceLoggedInAuthorizationStrategy()
strategy.setAllowAnonymousRead(false)
instance.setAuthorizationStrategy(strategy)

instance.save()
println "Created 'admin' and enabled HudsonPrivateSecurityRealm."
```

* **Error Encountered:** `Oops! A problem occurred while processing the request (Logging ID=cae3c195-26b5-416c-ab8a-baa4c5407759)`
* **Side Effect:** Although the UI showed an `Oops!` error, the `/var/lib/jenkins/users/admin_...` account had already been created and saved in the background!

---

## Step 3: Logs and Error Tracing (`journalctl`)

**Use Case:** Find the exact cause of the `Oops!` error using its Logging ID.

```bash
# First checked /var/log/jenkins/jenkins.log
sudo grep -C 15 "cae3c195-26b5-416c-ab8a-baa4c5407759" /var/log/jenkins/jenkins.log
```
* **Error:** `grep: /var/log/jenkins/jenkins.log: No such file or directory`
* **Reason:** On Ubuntu/systemd setups, Jenkins logs go to **`journald`** instead of a log file.

```bash
# View Logging ID and recent logs using journalctl
sudo journalctl -u jenkins -n 120 --no-pager | grep -C 15 "cae3c195-26b5-416c-ab8a-baa4c5407759"
sudo journalctl -u jenkins -n 80 --no-pager
sudo systemctl status jenkins --no-pager

# Filter only Exception / Caused by lines within a time window (excluding noisy Jetty QueuedThreadPool lines)
sudo journalctl -u jenkins --since "16:38:00" --until "16:43:00" --no-pager | grep -E "Exception|Error|Caused by|cae3c195-26b5-416c-ab8a-baa4c5407759" -A 3 -B 8
```

---

## Step 4: Safety Backup and Config Recovery

**Use Case:** Take a safe backup of the `users` folder and `config.xml` before making any changes, or restore them if something goes wrong.

```bash
# Timestamped backup of the users folder and config.xml
sudo cp -r /var/lib/jenkins/users /home/ubuntu/jenkins_users_bak_$(date +%F-%H%M)
sudo cp /var/lib/jenkins/config.xml /home/ubuntu/config.xml.before_recovery

# Recover from config.xml.bak
sudo systemctl stop jenkins
sudo cp /var/lib/jenkins/config.xml.bak /var/lib/jenkins/config.xml
sudo chown -R jenkins:jenkins /var/lib/jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins --no-pager
```

### One-Liner Emergency Escape (Whenever You Get Locked Out)
**Use Case:** Stop Jenkins, disable security, fix ownership, and restart in a single command.

```bash
sudo systemctl stop jenkins && sudo sed -i 's/<useSecurity>true<\/useSecurity>/<useSecurity>false<\/useSecurity>/' /var/lib/jenkins/config.xml && sudo chown -R jenkins:jenkins /var/lib/jenkins && sudo systemctl start jenkins
```

---

## Step 5: Exact State Verification Commands

**Use Case:** Check what security tags are actually set in `config.xml`, inspect the `users/` directory, and verify `<passwordHash>` inside the user XML file.

```bash
# 1. Check security tags in config.xml
sudo grep -nE "useSecurity|securityRealm|authorizationStrategy" /var/lib/jenkins/config.xml

# 2. List all existing user folders
sudo ls -la /var/lib/jenkins/users

# 3. Inspect password hash and ID for a specific user (rajveerdivrala)
sudo grep -n "HudsonPrivateSecurityRealm\|passwordHash\|id>" /var/lib/jenkins/users/rajveerdivrala*/config.xml

# 4. Check only the passwordHash or bcrypt line
sudo grep -rn "passwordHash\|bcrypt" /var/lib/jenkins/users/rajveerdivrala*/config.xml
```

**Findings from this check:**
- The `users/` directory contained two folders: `admin_7161ea...` and `rajveerdivrala_484f76...`.
- `config.xml` had `<useSecurity>true</useSecurity>` and `HudsonPrivateSecurityRealm` properly configured.

---

## Step 6: BCrypt Hash Generation & Direct Password Reset in XML

### 6.1 Generate a BCrypt Hash with Python
```bash
# Using '!' inside double quotes causes a bash error: -bash: !',: event not found
# Fix: Use set +H and single quotes
set +H
python3 -c 'import bcrypt; print("#jbcrypt:" + bcrypt.hashpw(b"NewPass123!", bcrypt.gensalt(10)).decode())'
```

### 6.2 Update the Hash in `config.xml` with `sed`
```bash
# Fallback / Pre-generated $2a$ hash (Password: admin123)
#jbcrypt:###hashvalue

sudo systemctl stop jenkins
sudo sed -i 's|<passwordHash>.*</passwordHash>|<passwordHash>#jbcrypt:###hashvalue</passwordHash>|' /var/lib/jenkins/users/rajveerdivrala*/config.xml
sudo sed -i 's/<useSecurity>false<\/useSecurity>/<useSecurity>true<\/useSecurity>/' /var/lib/jenkins/config.xml
sudo chown -R jenkins:jenkins /var/lib/jenkins
sudo systemctl start jenkins
```

### 6.3 Multiline-Safe XML Verification & Update with Python
**Use Case:** When `<passwordHash>` spans multiple lines or `sed` fails to match, update it safely using Python's `re.sub`. (If `bcrypt` is missing, install it first with `sudo apt-get install -y python3-bcrypt`).

```bash
sudo systemctl stop jenkins
set +H
sudo python3 -c '
import glob, re
try:
    import bcrypt
except ImportError:
    raise SystemExit("bcrypt missing: sudo apt-get install -y python3-bcrypt")

h = "#jbcrypt:" + bcrypt.hashpw(b"NewPass123!", bcrypt.gensalt(10)).decode()
files = glob.glob("/var/lib/jenkins/users/rajveerdivrala*/config.xml")
print("Files:", files)
for f in files:
    data = open(f, encoding="utf-8").read()
    if re.search(r"<passwordHash>.*?</passwordHash>", data, flags=re.S):
        data = re.sub(r"<passwordHash>.*?</passwordHash>", f"<passwordHash>{h}</passwordHash>", data, flags=re.S)
    else:
        data = data.replace("</hudson.security.HudsonPrivateSecurityRealm_-Details>", f"<passwordHash>{h}</passwordHash>\n    </hudson.security.HudsonPrivateSecurityRealm_-Details>")
    open(f, "w", encoding="utf-8").write(data)
    print("Updated:", f)
'
sudo chown -R jenkins:jenkins /var/lib/jenkins
sudo systemctl start jenkins
```

### 6.4 `$2b$` vs. `$2a$` Issue (Very Important!)
* **Problem:** Python `bcrypt` generated `#jbcrypt:$2b$10$...`, and even after saving it to the file and restarting the service, logging in with `rajveerdivrala` + `NewPass123!` returned `Invalid username or password`.
* **Reason:** Jenkins' Java `jBCrypt` expects the `$2a$` prefix by default.
* **Alternative Solution:**
  1. Either use a `$2a$` hash (`#jbcrypt:###hashvalue` -> Password: `admin123`).
  2. Or log in with the **`admin`** account created in Step 2.2 (`StrongAdminPass123!`) and set the new password via the UI under **Manage Jenkins → Users → rajveerdivrala → Configure** (this proved to be the fastest and safest method).

---

## Step 7: Common Mistakes & Lessons Learned
1. **Pasting the Hash into the Login UI:** In the login page's Password box, you must enter the plain-text password (e.g., `NewPass123!` or `admin123`), not the `#jbcrypt:...` hash.
2. **Bash History Expansion:** Including `!` inside double quotes (`"..."`) triggers `-bash: !',: event not found`; always use `set +H` and single quotes (`'...'`).
3. **File Ownership:** After editing `config.xml` or `users/` with `sudo`, always run `sudo chown -R jenkins:jenkins /var/lib/jenkins`.
4. **Hidden `admin` User:** Even if the Script Console throws an `Oops!` error, the `admin` account may still be saved in the background—always check with `ls -la /var/lib/jenkins/users`.

---

## Step 8: Builds / History Still Visible After Sign Out (Final Security Lock)

**Problem:** Even after resetting the password and signing out, the `three-tier-ci` and `three-tier-cd` jobs remained visible on the dashboard.
**Reason:** **Anonymous Read Access** was enabled in the Authorization settings.

**Fix:**
1. Log in as **`rajveerdivrala`** or **`admin`**.
2. Go to **Manage Jenkins → Security**.
3. Under **Authorization**:
   - If *Logged-in users can do anything* is selected, **uncheck** **Allow anonymous read access**.
   - Or select **Matrix-based security** and remove all checkboxes for `Anonymous`.
4. Click **Save**. Signing out will now redirect directly to the Login page.