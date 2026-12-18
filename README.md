# Server Patching Runbook

**Simple rule:** We patch every **Monday** on a **4-week cycle** (if Monday is a public holiday, patch Tuesday; skip any **5th Monday** of the month).
* **Production:** Split across **4 weeks** (`Week 1`–`Week 4`)
* **Sandbox:** Split across **2 weeks** (`Week 1`–`Week 2`)

---

## 1. Where the Code Lives & How to Start Terminal

The patching code lives in **GitLab** (not Bitbucket) under two repositories:
* **Production:** `production_resources_infrastructure` (usually cloned to `~/src/production_resources_infrastructure`)
* **Sandbox:** `sandbox_resources_infrastructure`

### Open Terminal & Activate Virtual Environment
Run these commands in your terminal before running any `ec2-session` or `fab` commands:

```bash
# 1. Go to the repo folder (Production)
cd ~/src/production_resources_infrastructure

# 2. Activate Python virtual environment
source venv/bin/activate        # (or .venv/bin/activate, depending on your folder name)
```
*(If you have Eniola's `prod_venv` shell shortcut set up, typing `prod_venv` does both steps automatically. For Sandbox, `cd` into `sandbox_resources_infrastructure` and activate its `venv`.)*

```bash
# Optional: open in PyCharm to browse all YAML files under targets/linux/
pycharm .
```

> **Note if setting up a brand-new laptop for the first time:** Clone `production_resources_infrastructure` and `sandbox_resources_infrastructure` from GitLab, create the Python `venv` and install dependencies (`pip install -r requirements.txt`), and make sure AWS CLI + AWS SSM Session Manager plugin (`ec2-session`) are installed.

---

## 2. Links You Need

| What | Link |
|---|---|
| **Prod CPI Gateway Login** | `https://us.cpigateway.com/login` |
| **Prod NOC Patching** | `https://us.cpigateway.com/dashboard/noc/servers/patching` |
| **Sandbox NOC Patching** | `https://sandbox.cpigateway.com/dashboard/noc/servers/patching` |
| **AWS Access Portal (SSO)** | `https://d-9067b3d809.awsapps.com/start/#/` |
| **Jira (`Norwich Sysops`)** | `https://cpiservicedesk.atlassian.net/` |
| **ServiceNow** | `https://cpi.service-now.com/` |
| **Who to Email (Confluence)** | `https://cpiservicedesk.atlassian.net/wiki/spaces/PAY/pages/2504294401/Deployment+Notifications` |

---

## 3. Exact Step-by-Step Workflow

### Step 1: Before Sprint Planning (Jira)
1. Open **Jira (`Norwich Sysops`)** and find the auto-created ticket (e.g., `NAAR-7400` for Prod, `NAAR-7454` for Sandbox).
2. Add the date to the title so it's clear:
   * `Prod - Patching Week 1 [Mon 7th Dec]`
   * `Sandbox - Patching Week 1 [Mon 7th Dec]`
3. Check the **Sprint** field—move it into the correct sprint if automation put it in the wrong one.

### Step 2: Two Weeks Before Patching (NOC → ServiceNow)
1. On the **NOC Patching** page, look two weeks ahead (e.g., `Week 3` when `Week 1` is active).
2. If it says *"Change ticket is due. Please create it and link it below."*, create the ServiceNow Change Request from the patching template and click **`Link Ticket`** under that week.

### Step 3: On Patching Day — Check What's Due (NOC)
1. Log in to **`https://us.cpigateway.com/login`** (or **`https://sandbox.cpigateway.com/dashboard/noc/servers/patching`** for Sandbox).
2. Scroll down to **Sysop Admin → NOC**.
3. Left sidebar: **Inventory → Servers → Patching**.
4. Check the **Unallocated Servers** table at the top (`Allocate` new servers to a group or `Ignore` if needed).
5. Find the column marked **`Patching due!`** (red badge).
6. **Pick ONLY our team's services** (skip the other team's servers like `direct-card`, `cubic-*`, `partner-connect`, `gateway`, `nashville-reverse-proxy`, `noc`, `custom-card`, `disney`, `atlantis`):

| Our Team's Week 1 Prod Services | Servers | Confluence Space |
|---|---|---|
| **Push Provisioning** | `prod-push-provisioning-server-1`, `-2`, `stage-push-provisioning-server-1`, `-2` | `Digital Card` |
| **Digital Card** | `prod-digital-card-server-1`, `-2` | `Digital Card` |
| **USBank** | `prod-usbank-workflow-server-1`, `-2`, `prod-usbank-workers-server-1`, `-2` | `Digital Card` |
| **Logstash** | `prod-logstash-master`, `prod-logstash-worker` | `Sysops` |
| **Combo Reporting** | `prod-combo-server-a`, `prod-combo-server-b` | `Secure Card Services` |

### Step 4: ServiceNow & Confluence Setup
1. **ServiceNow (`https://cpi.service-now.com/` → Service Operations Workspace):**
   * Open/create the CR (`CHG...`, Short Description: `Security Patching`, Risk: `3 - Low`, State: `Implement`).
   * Make sure the **Jira ticket** is linked/referenced inside the CR.
2. **Confluence:**
   * **Prod:** Create **one page per service** by copying the previous date's page and renaming to `YYYY-MM-DD <Service> Patching`:
     * `Sysops` → `AWS` → `All Deployments` → `AWS-Prod (was cpi-live)` → `Deployments` → `Logstash`
     * `Secure Card Services` → `Switch Replacement Project 2022` → `Combo Reporting Deployments`
     * `Digital Card` → search `push` (`Push Provisioning Patching`) and `digital card` (`USBank Digital Card Prod Deployment`)
   * **Sandbox:** Create **one single page** for all services: `Sysops` → `Week 1 Test Patching YYYY-MM-DD` (or `Week 2`).
   * Paste both the **Jira ticket** and **ServiceNow CR** links at the top of each page.

### Step 5: Send Pre-Patching Email
1. Check **`Deployment Notifications`** (`https://cpiservicedesk.atlassian.net/wiki/spaces/PAY/pages/2504294401/Deployment+Notifications`).
2. **For all Prod patching:** Always include **`acskou@cpicardgroup.com`** (`All Cskou`).
3. **For Digicard / USBank:** Include **Norwich Team** + **USBank Team** (+ `acskou@cpicardgroup.com` for Prod).
4. Clearly state **Production** or **Sandbox** in the email, then move the **Jira ticket** to `In Progress`.

---

## 4. How to Connect to AWS & Servers

### A. Export AWS Credentials (Do This Every New Terminal Tab)
1. Open **`https://d-9067b3d809.awsapps.com/start/#/`** (sign in via Okta + Duo Push).
2. Expand the account & role:
   * **Prod:** `prod-digital` (`174221850087`) → **`prod-digital-devops`**
   * **Sandbox:** `test-digital` (`305507650680`) → **`test-digital-devops`**
3. Click **`Access keys`** → **Option 1: Set AWS environment variables** → copy and paste into your `(venv)` terminal:

```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."
```

### B. Log Into a Server Directly (`ec2-session`)
Use this whenever a checklist asks you to run commands directly on the box:

```bash
ec2-session <server-name>
# Example:
ec2-session prod-logstash-master

# Switch to ec2-user once connected
sudo su ec2-user

# Run your commands, then type exit twice to return to your laptop terminal
exit
exit
```

### C. Run the Patch Command (`fab`)
```bash
fab -f targets/linux/<target_file>.yml server:patch
```
* When prompted `Do you want to continue - type Yes [y/N]:` → type **`Yes`**
* If a browser window pops up for **`botocore-client-cpi-sso`**, click **`Allow access`**.
* **Limit:** Patch **1 server at a time** at first; never run more than **2 services at once** in parallel tabs.

---

## 5. Commands by Service

### Logstash (Prod) — `prod-logstash-master`, then `prod-logstash-worker`
```bash
# 1. Log into master and clear dead letter queue
ec2-session prod-logstash-master
sudo su ec2-user
sudo rm -rf /var/lib/logstash/dead_letter_queue/*
# (One-time only if migrating rootful->rootless Docker: delete & recreate ~/resources, then:)
# chown -R ec2-user:ec2-user ~/resources
exit
exit

# 2. Patch master (~7 mins)
fab -f targets/linux/logstash_master.yml server:patch

# 3. Check logs are arriving in ElasticSearch, and tail the Logstash log on the server:
ec2-session prod-logstash-master
sudo su ec2-user
tail -f /var/log/logstash/logstash-plain.log
# Ctrl+C, then exit twice

# 4. Confirm Load Balancer master health is In-Service (takes up to 5 mins)
# 5. Repeat steps 1-3 for worker:
#    ec2-session prod-logstash-worker -> clear dead_letter_queue -> fab -f targets/linux/logstash_worker.yml server:patch
```

### Combo Reporting (Prod) — One Node at a Time
```bash
# 1. In AWS Console -> Target Groups: drain prod-combo-reporting-a (~5 mins)
# 2. (One-time only if migrating rootful->rootless Docker: delete/recreate ~/resources & chown -R ec2-user:ec2-user ~/resources)
# 3. Patch node A:
fab -f targets/linux/prod-combo-reporting-a.yml server:patch

# 4. Put prod-combo-reporting-a back into Target Group and wait until healthy
# 5. Drain prod-combo-reporting-b, then patch node B:
fab -f targets/linux/prod-combo-reporting-b.yml server:patch

# 6. Put prod-combo-reporting-b back into Target Group and wait until healthy
```
*(If an issue occurs: diagnose and either fix & roll forward, or downgrade version and redeploy.)*

### Push Provisioning & USBank Digital Card (Prod)
Follow the cloned Confluence page checklist for each service: drain node 1 in the Target Group → run `fab -f targets/linux/<file>.yml server:patch` → register node 1 back and wait until healthy → repeat for node 2.

### Sandbox / Test Patching
Sandbox uses **one Confluence page** for all services and normally **does not** need Target Group draining.

* **TeamCity timing:** Patch TeamCity **before 10:00 AM** when nobody is running tests (patching reboots TeamCity and breaks active test runs).
* **TeamCity Agents:** Start stopped TeamCity agent instances in AWS before patching them.

```bash
# TeamCity Master:
# (Only if Ryan reverted _pull_from_git in cookbooks/resources.py: move/delete/recreate ~/resources & chown -R ec2-user:ec2-user ~/resources)
fab -f targets/linux/teamcity_master.yml server:patch
fab -f targets/linux/teamcity_master.yml server:deploy
# Test TeamCity site after ~5 mins (clear browser cookies if needed)

# TeamCity Agents (e.g. teamcity-agent-k):
# 1. Start agent in AWS Console first
# 2. Run chown -R ec2-user:ec2-user ~/resources & filebeat:configure if listed on page
fab -f targets/linux/teamcity-agent-k.yml server:patch
fab -f targets/linux/teamcity-agent-k.yml server:deploy
```

**Sandbox Kernel Check (Non-ECS servers):** If the kernel didn't auto-update after `server:patch` and a newer version exists:
```bash
ec2-session <server-name>
sudo su ec2-user
sudo apt-get install linux-image-<new_version_number>-aws
sudo reboot
```

---

## 6. Troubleshooting During `server:patch`

* **Error: Disk usage over 85%:**
  ```bash
  ec2-session <server-name>
  sudo su ec2-user
  df -h
  # Clean up old logs / unused packages / files, then exit twice and re-run fab
  ```
* **What "success" looks like in terminal:** Kernel updates (`Installed: kernel-...`), SSH config, Swapspace, Docker, **Rapid7**, and **Filebeat** (`Restarting filebeat (via systemctl): [ OK ]`) finish cleanly with `All done`.

---

## 7. Wrap Up

1. Verify Target Groups are `In-Service` / healthy, ElasticSearch is receiving Logstash logs, and TeamCity loads (Sandbox).
2. Send the **completion email** to the `Deployment Notifications` list.
3. Close all **Jira** subtasks + parent ticket (`NAAR-...`) and close the **ServiceNow** Change Request (`CHG...`).
