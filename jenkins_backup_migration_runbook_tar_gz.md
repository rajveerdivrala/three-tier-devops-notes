# Jenkins Backup & Migration Runbook (`.tar.gz` Archive Method)

This runbook documents the exact step-by-step process and commands used to back up Jenkins data (`three-tier-ci`, `three-tier-cd`, plugins, credentials, and user configs) from an old AWS Ubuntu VM using a `.tar.gz` archive (`-czvf`), transfer it via `scp` to a local laptop, upload it to a new Ubuntu VM, and extract/restore it (`-xzvf`).

---

## Context
* **Source:** Old AWS Ubuntu VM running Jenkins (`/var/lib/jenkins`)
* **Destination:** New AWS Ubuntu VM running Jenkins (port `8080`)
* **Key Data Preserved:** Jobs (`three-tier-ci`, `three-tier-cd`), Credentials (`dockerhub-creds`), plugins, and users.

---

## Phase 1: Create Backup Archive on the Old VM

**Use Case:** Stop Jenkins cleanly to avoid corrupted build states or locked files, then compress the entire `/var/lib/jenkins` directory into a single `.tar.gz` file with verbose output (`-czvf`) so you can see every file being archived.

```bash
# 1. Stop Jenkins to ensure a consistent backup
sudo systemctl stop jenkins

# 2. Create a compressed backup of JENKINS_HOME (verbose output with -czvf)
sudo tar -czvf /home/ubuntu/jenkins_backup_$(date +%F).tar.gz -C /var/lib jenkins

# 3. Change ownership so ubuntu user can download it via scp
sudo chown ubuntu:ubuntu /home/ubuntu/jenkins_backup_*.tar.gz

# 4. Verify the backup file size and integrity
ls -lh /home/ubuntu/jenkins_backup_*.tar.gz
tar -tzvf /home/ubuntu/jenkins_backup_*.tar.gz | head -n 20

# 5. (Optional) Start Jenkins back up on the old VM if still needed
sudo systemctl start jenkins
```

> **Tip (Smaller Archive):** If the backup is too large, you can exclude workspaces and build caches while keeping verbose output:
> ```bash
> sudo tar --exclude='jenkins/workspace' --exclude='jenkins/caches' \
>   -czvf /home/ubuntu/jenkins_backup_lite_$(date +%F).tar.gz -C /var/lib jenkins
> ```

---

## Phase 2: Download Backup to Local Laptop (`scp`)

**Use Case:** Transfer the `.tar.gz` archive from the old VM to your Windows/Mac/Linux laptop using `scp`.

```bash
# Run this on your LOCAL laptop (PowerShell / Git Bash / Terminal)
scp -i /path/to/old-vm-key.pem ubuntu@<OLD-VM-PUBLIC-IP>:/home/ubuntu/jenkins_backup_*.tar.gz ./
```

* Verify that the file downloaded completely on your laptop before shutting down or terminating the old VM.

---

## Phase 3: Upload Backup from Local Laptop to the New VM (`scp`)

**Use Case:** Push the `.tar.gz` archive from your local terminal to the new AWS Ubuntu VM.

```bash
# Run this on your LOCAL laptop (PowerShell / Git Bash / Terminal)
scp -i /path/to/new-vm-key.pem ./jenkins_backup_*.tar.gz ubuntu@<NEW-VM-PUBLIC-IP>:/home/ubuntu/
```

---

## Phase 4: Extract & Restore Jenkins Data on the New VM

**Use Case:** Replace the fresh default `/var/lib/jenkins` directory on the new VM with your migrated backup using verbose extraction (`-xzvf`) and fix file ownership.

```bash
# 1. Stop Jenkins on the new VM
sudo systemctl stop jenkins

# 2. (Safety) Rename the fresh default directory instead of deleting it immediately
sudo mv /var/lib/jenkins /var/lib/jenkins_fresh_bak

# 3. Extract the backup archive into /var/lib/ (verbose output with -xzvf)
sudo tar -xzvf /home/ubuntu/jenkins_backup_*.tar.gz -C /var/lib/

# 4. Fix ownership so the jenkins user can read/write all files
sudo chown -R jenkins:jenkins /var/lib/jenkins

# 5. Start Jenkins and check service status
sudo systemctl start jenkins
sudo systemctl status jenkins --no-pager
```

---

## Phase 5: Post-Migration Checks & Fixes (Must Do)

After restoring a `.tar.gz` backup onto a brand-new VM, these common issues usually need to be fixed right away:

### 1. Docker Permission Error (`permission denied ... unix:///var/run/docker.sock`)
The new VM does not automatically have the `jenkins` user inside the `docker` group.
```bash
sudo usermod -aG docker jenkins
id jenkins
ls -la /var/run/docker.sock
sudo systemctl restart jenkins
```

### 2. GitHub Webhook Payload URL Update
Because the new VM has a new public IP, update your GitHub repo's Webhook Payload URL to:
```text
http://<NEW-VM-PUBLIC-IP>:8080/github-webhook/
```
*(Or use an AWS Elastic IP / DuckDNS so the URL does not break on stop/start.)*

### 3. Verify Jobs, Credentials & Security
* Log in to `http://<NEW-VM-PUBLIC-IP>:8080`.
* Confirm `three-tier-ci` and `three-tier-cd` jobs are present.
* Confirm `dockerhub-creds` exists under **Manage Jenkins → Credentials**.
* Confirm **Anonymous Read Access** is disabled under **Manage Jenkins → Security**.

### 4. Clean Up Temporary Files
Once everything is verified and running smoothly:
```bash
# Remove the fresh default backup and uploaded tar file (after keeping a safe copy on your laptop)
sudo rm -rf /var/lib/jenkins_fresh_bak
rm -f /home/ubuntu/jenkins_backup_*.tar.gz
```