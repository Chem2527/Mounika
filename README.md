# Server Patching Runbook

**Schedule:** Patch every **Monday** on a **4-week cycle** (public holiday → next working day; skip **5th Monday**).
* **Prod:** 4 weeks (`Week 1`–`Week 4`) | **Sandbox:** 2 weeks (`Week 1`–`Week 2`)

---

## Links

| System | URL |
|---|---|
| **GitLab** | `https://gitlab.com/cpicardgroup` |
| **Prod NOC Patching** | `https://us.cpigateway.com/login` → **Sysop Admin → NOC** *(Network Operations Center)* → **Inventory → Servers → Patching** (`https://us.cpigateway.com/dashboard/noc/servers/patching`) |
| **Sandbox NOC Patching** | `https://sandbox.cpigateway.com/dashboard/noc/servers/patching` |
| **AWS Access Portal** | `https://d-9067b3d809.awsapps.com/start/#/` (Okta + Duo Push) |
| **Jira (`Norwich Sysops`)** | `https://cpiservicedesk.atlassian.net/` |
| **ServiceNow** | `https://cpi.service-now.com/` (`Service Operations Workspace`) |
| **Deployment Notifications** | `https://cpiservicedesk.atlassian.net/wiki/spaces/PAY/pages/2504294401/Deployment+Notifications` |

---

## 0. First-Time Setup (From Scratch)

1. Go to **`https://gitlab.com/cpicardgroup`**, search for **`production_resources_infrastructure`** and **`sandbox_resources_infrastructure`**, and copy their clone URLs.
2. Clone and set up Python `venv` (and install **AWS CLI + AWS Session Manager plugin** so `ec2-session` and `fab` SSM connections work):

```bash
mkdir -p ~/src && cd ~/src
git clone <gitlab-url-for-production_resources_infrastructure>
git clone <gitlab-url-for-sandbox_resources_infrastructure>

cd ~/src/production_resources_infrastructure
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt    # install dependencies (check repo README if named differently)
```
*(Repeat `python3 -m venv venv && source venv/bin/activate && pip install -r requirements.txt` inside `sandbox_resources_infrastructure` for Sandbox. Note: `ec2-session` / `prod_venv` helper scripts/aliases can also be checked in the repo or copied from Eniola's `~/.zshrc`.)*

---

## 1. Before Sprint Planning (Jira)

1. Open **Jira (`Norwich Sysops`)** → verify the auto-created ticket exists (e.g., `NAAR-7400` Prod / `NAAR-7454` Sandbox).
2. Add the date to the summary: `Prod - Patching Week 1 [Mon 7th Dec]` / `Sandbox - Patching Week 1 [Mon 7th Dec]`.
3. Move the ticket to the **correct sprint** if automation put it in the wrong one.

## 2. Two Weeks Before Patching (NOC)

On the **NOC Patching** page, if an upcoming week shows *"Change ticket is due. Please create it and link it below."*, create the ServiceNow CR from template and click **`Link Ticket`** under that week.

---

## 3. Monday Execution Steps

### A. Check Due Servers (NOC)
1. Open **Prod NOC Patching** (`https://us.cpigateway.com/dashboard/noc/servers/patching`) or **Sandbox NOC Patching**.
2. Check **Unallocated Servers** at the top (`Allocate` new servers or `Ignore`).
3. Under **`Patching due!`** (red badge), patch **ONLY our team's services** (ignore `direct-card`, `cubic-*`, `partner-connect`, `gateway`, `nashville-reverse-proxy`, `noc`, `custom-card`, `disney`, `atlantis`):
   * **Push Provisioning** (`Digital Card` space): `prod-push-provisioning-server-1`, `-2`, `stage-push-provisioning-server-1`, `-2`
   * **Digital Card** (`Digital Card` space): `prod-digital-card-server-1`, `-2`
   * **USBank** (`Digital Card` space): `prod-usbank-workflow-server-1`, `-2`, `prod-usbank-workers-server-1`, `-2`
   * **Logstash** (`Sysops` space): `prod-logstash-master`, `prod-logstash-worker`
   * **Combo Reporting** (`Secure Card Services` space): `prod-combo-server-a`, `prod-combo-server-b`

### B. ServiceNow & Confluence
1. **ServiceNow (`CHG...`):** Create/open CR from template (Short Description: `Security Patching`, Risk: `3 - Low`, State: `Implement`) and include the **Jira ticket** reference.
2. **Confluence:** Copy the **previous patching page**, rename to `YYYY-MM-DD <Service> Patching`, and link both **Jira** + **ServiceNow CR** at the top:
   * **Prod (1 page per service):**
     * `Sysops` → `AWS` → `All Deployments` → `AWS-Prod (was cpi-live)` → `Deployments` → `Logstash`
     * `Secure Card Services` → `Switch Replacement Project 2022` → `Combo Reporting Deployments`
     * `Digital Card` → search `push` and `digital card`
   * **Sandbox (1 page for all):** `Sysops` → `Week 1 Test Patching YYYY-MM-DD` (or `Week 2`)

### C. Pre-Patch Email & Jira Status
1. Email the **`Deployment Notifications`** list—always include **`acskou@cpicardgroup.com`** for **Prod**, plus **Norwich Team** & **USBank Team** (for Digicard/USBank). Explicitly mention **Prod** or **Sandbox**.
2. Move the **Jira ticket** to **`In Progress`**.

### D. Connect Terminal & AWS Auth (Do Every New Terminal Tab)
```bash
cd ~/src/production_resources_infrastructure   # or sandbox_resources_infrastructure
source venv/bin/activate
```
1. Open **`https://d-9067b3d809.awsapps.com/start/#/`** → expand **`prod-digital` (`174221850087`) → `prod-digital-devops`** (or **`test-digital` → `test-digital-devops`** for Sandbox).
2. Click **`Access keys`** → **Option 1: Set AWS environment variables** → paste into terminal:
```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."
```

### E. Server Login & Patch Commands
* **Direct server login:**
  ```bash
  ec2-session <server-name>     # e.g. ec2-session prod-logstash-master
  sudo su ec2-user
  # run server commands, then exit twice
  ```
* **Run patch** (target files live in `targets/linux/*.yml`):
  ```bash
  fab -f targets/linux/<file>.yml server:patch
  ```
  * Prompt `type Yes [y/N]:` → type **`Yes`** | Browser **`botocore-client-cpi-sso`** popup → click **`Allow access`**.
  * Start **1 server at a time**; max **2 services in parallel** across terminal tabs.

---

## 4. Per-Service Commands

### Logstash (Prod) — `master`, then `worker`
```bash
# 1. Clear dead letter queue on server (prevents ElasticSearch log stalls)
ec2-session prod-logstash-master
sudo su ec2-user
sudo rm -rf /var/lib/logstash/dead_letter_queue/*
# (One-time if migrating rootful->rootless Docker: delete/recreate ~/resources, then:)
# chown -R ec2-user:ec2-user ~/resources
exit; exit

# 2. Patch (~7 mins)
fab -f targets/linux/logstash_master.yml server:patch

# 3. Verify ElasticSearch is receiving logs + tail log:
ec2-session prod-logstash-master
sudo su ec2-user
tail -f /var/log/logstash/logstash-plain.log    # Ctrl+C, exit twice

# 4. Check LB master instance is In-Service (~5 mins), then repeat 1-3 for worker:
#    ec2-session prod-logstash-worker -> clear dead_letter_queue -> fab -f targets/linux/logstash_worker.yml server:patch
```

### Combo Reporting (Prod) — One Node at a Time
```bash
# 1. AWS Console -> Target Groups: drain prod-combo-reporting-a (~5 mins)
# 2. (One-time rootful->rootless Docker fix if needed: delete/recreate ~/resources & chown -R ec2-user:ec2-user ~/resources)
fab -f targets/linux/prod-combo-reporting-a.yml server:patch
# 3. Register prod-combo-reporting-a back in Target Group & wait until healthy
# 4. Drain prod-combo-reporting-b -> patch -> re-register & wait until healthy:
fab -f targets/linux/prod-combo-reporting-b.yml server:patch
```

### Push Provisioning & USBank Digital Card (Prod)
Follow the cloned Confluence page checklist: drain node 1 in Target Group → `fab -f targets/linux/<file>.yml server:patch` → register back & wait until healthy → repeat for node 2.

### Sandbox / Test Patching
No Target Group draining needed. **Patch TeamCity before 10:00 AM** when no tests are running. **Start stopped TeamCity agents in AWS first.**
```bash
# TeamCity Master: (test site before & after; clear cookies if needed)
fab -f targets/linux/teamcity_master.yml server:patch
fab -f targets/linux/teamcity_master.yml server:deploy

# TeamCity Agent (start in AWS first; run chown ~/resources & filebeat:configure if listed):
fab -f targets/linux/teamcity-agent-k.yml server:patch
fab -f targets/linux/teamcity-agent-k.yml server:deploy
```
**Non-ECS Kernel Check (Sandbox):** If kernel didn't auto-update and a newer version exists:
```bash
ec2-session <server-name>
sudo su ec2-user
sudo apt-get install linux-image-<new_version_number>-aws
sudo reboot
```

---

## 5. Quick Fix & Wrap Up

* **Disk > 85% error:** `ec2-session <server>` → `sudo su ec2-user` → `df -h` → remove old logs/packages → `exit; exit` → re-run `fab`.
* **Healthy terminal finish:** Kernel updates, SSH/Swap/Docker/Rapid7/Filebeat pass, ends with `All done`.
* **Finish:** Verify Target Groups (`In-Service`/healthy) & ElasticSearch logs → send **completion email** → close **Jira** (subtasks + parent) & **ServiceNow CR**.
