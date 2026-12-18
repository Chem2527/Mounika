# Server Patching Runbook

This guide walks you through our server patching process from start to finish—covering sprint prep, Jira and ServiceNow tickets, Confluence pages, notifications, server login, and running the patch commands for both **Production** and **Sandbox**.

---

## Before Your First Patching Day (One-Time Check)

Make sure you have the following set up on your machine and accounts before you start:

* **Local repos:** `~/src/production_resources_infrastructure` and `sandbox_resources_infrastructure` cloned locally, with Python virtual environments set up (`prod_venv` alias configured) and `ec2-session` / AWS SSM plugin working.
* **Portal & SSO access:**
  * **CPI Gateway (Prod & Sandbox)** login (`<your-name>@cpicardgroup.com`) with NOC access
  * **AWS Access Portal** via Okta + Duo Push (`prod-digital-devops` and `test-digital-devops` roles)
  * **Jira**, **Confluence**, and **ServiceNow** (`Service Operations Workspace`) access

---

## 1. Patching Schedule & Cadence

* **When we patch:** Every **Monday** on a **4-week cycle**.
* **Exceptions:**
  * If Monday is a **public holiday**, defer patching to the **next working day** (usually Tuesday).
  * If a month has a **5th Monday**, skip patching on that Monday.
* **How environments are split:**
  * **Production:** Split across **4 weeks** (`Week 1`, `Week 2`, `Week 3`, `Week 4`).
  * **Sandbox:** Split across **2 weeks** (`Week 1`, `Week 2`).

---

## 2. Bookmarks & Quick Links

| Tool / Page | URL |
|---|---|
| **CPI Gateway Login (Prod)** | `https://us.cpigateway.com/login` |
| **NOC Patching Dashboard (Prod)** | `https://us.cpigateway.com/dashboard/noc/servers/patching` |
| **NOC Patching Dashboard (Sandbox)** | `https://sandbox.cpigateway.com/dashboard/noc/servers/patching` |
| **AWS Access Portal (SSO)** | `https://d-9067b3d809.awsapps.com/start/#/` |
| **ServiceNow** | `https://cpi.service-now.com/` |
| **Jira (`Norwich Sysops`)** | `https://cpiservicedesk.atlassian.net/` |
| **Deployment Notifications (Confluence)** | `https://cpiservicedesk.atlassian.net/wiki/spaces/PAY/pages/2504294401/Deployment+Notifications` |

---

## 3. Pre-Sprint & Pre-Patching Prep

### Before Sprint Planning (Jira Check)
Automation creates a patching ticket for each sprint (e.g., `Prod Patching - Week 1`, `Sandbox Patching - Week 2`). Before sprint planning:

1. Open the **`Norwich Sysops`** Jira board and confirm the auto-created ticket for the upcoming sprint exists (e.g., `NAAR-7400` for Prod, `NAAR-7454` for Sandbox).
2. **Add the patching date to the ticket summary** so it is clear at a glance:
   * Example: `Prod - Patching Week 1 [Mon 7th Dec]`
   * Example: `Sandbox - Patching Week 1 [Mon 7th Dec]`
3. **Check the sprint field**—sometimes automation puts the ticket in the wrong sprint. Move it into the correct sprint if needed.

### Two Weeks Ahead (Advance Change Request)
When checking the **NOC Patching** page, look at the upcoming weeks. Roughly two weeks ahead (for example, `Week 3` when `Week 1` is active), you will see a notice:
> *"Change ticket is due. Please create it and link it below."*

Create the ServiceNow Change Request ticket using the existing patching template, then click the blue **`Link Ticket`** button under that week's column to attach it.

---

## 4. Day-of-Patching Checklist (Quick Flow)

1. Check the **NOC Patching** page for the services due today (and confirm only our team's services).
2. Make sure the **ServiceNow Change Request** (`CHG...`) is open/in `Implement` state and references the **Jira ticket**.
3. Create the **Confluence patching pages** (one per service for Prod; one combined page for Sandbox) and link both the Jira ticket and ServiceNow CR.
4. Send the **pre-patching notification email** (check `Deployment Notifications`).
5. Move the **Jira ticket** to `In Progress`.
6. Open your terminal (`prod_venv`), export **AWS temporary credentials**, and patch each service (draining Target Groups first where redundant).
7. Verify health checks, logs, and kernel versions.
8. Send the **completion email**, then close the **Jira ticket (and subtasks)** and **ServiceNow Change Request**.

---

## 5. Finding What Needs to Be Patched (NOC Dashboard)

### How to Navigate
1. Go to **`https://us.cpigateway.com/login`** (or **`https://sandbox.cpigateway.com/dashboard/noc/servers/patching`** for Sandbox) and sign in.
2. On the dashboard, scroll down to **Sysop Admin** and click **NOC**.
3. In the left sidebar, go to **Inventory → Servers → Patching** (`https://us.cpigateway.com/dashboard/noc/servers/patching`).

### What to Check on the Page
* **Unallocated Servers table:** Check this every week before patching. New servers spun up recently appear here (`Allocate to group` → `Allocate`, or `Ignore`), and decommissioned services drop off over time.
* **Due Week Column:** Look for the column marked with the red **`Patching due!`** badge.

### Which Servers Belong to Our Team?
Because the org is split into two teams, **not every server listed under a Week column is ours**. Only patch our team's services.

For example, in **Week 1 (Prod)**, our team owns these **5 services**:
* **Push Provisioning** (`Digital Card` space):
  * `prod-push-provisioning-server-1`, `prod-push-provisioning-server-2`
  * `stage-push-provisioning-server-1`, `stage-push-provisioning-server-2`
* **Digital Card** (`Digital Card` space):
  * `prod-digital-card-server-1`, `prod-digital-card-server-2`
* **USBank Workflow & Workers** (`Digital Card` space):
  * `prod-usbank-workflow-server-1`, `prod-usbank-workflow-server-2`
  * `prod-usbank-workers-server-1`, `prod-usbank-workers-server-2`
* **Logstash** (`Sysops` space):
  * `prod-logstash-master`, `prod-logstash-worker`
* **Combo Reporting** (`Secure Card Services` space):
  * `prod-combo-server-a`, `prod-combo-server-b`

> [!NOTE]
> Services such as `direct-card`, `cubic-workflow`, `cubic-workers`, `cubic-cls`, `partner-connect`, `gateway`, `nashville-reverse-proxy`, `noc`, `custom-card`, `disney`, and `atlantis` belong to the other team—leave those unless asked otherwise.

---

## 6. ServiceNow, Confluence & Notification Emails

### ServiceNow Change Request
1. Open **`https://cpi.service-now.com/`** → **Service Operations Workspace**.
2. Create (or open) the patching Change Request from the existing template (Short Description: `Security Patching`, Risk: `3 - Low`).
3. Make sure the **Jira ticket ID/link** is referenced inside the Change Request, and verify the planned start/end schedule.
4. Link the ServiceNow CR URL back into:
   * **NOC Patching** (`Link Ticket` under that week)
   * **Jira ticket** (`Key details` → `ServiceNow`)
   * Each **Confluence patching page**

### Confluence Pages
Instead of building pages from scratch, go to the relevant Confluence space, open the **most recent patching page** for that service, copy/clone it, rename the title to today's date (`YYYY-MM-DD <Service> Patching`), and update the **Jira Ticket** and **Change Request Ticket** links at the top:

* **Logstash (Prod):** `Sysops` → `AWS` → `All Deployments` → `AWS-Prod (was cpi-live)` → `Deployments` → `Logstash` → `YYYY-MM-DD Logstash Patching`
* **Combo Reporting (Prod):** `Secure Card Services` → `Switch Replacement Project 2022` → `Combo Reporting Deployments` → `YYYY-MM-DD ComboReporting Patching`
* **Push Provisioning (Prod):** `Digital Card` space → search `push` → `YYYY-MM-DD Push Provisioning Patching`
* **USBank Digital Card (Prod):** `Digital Card` space → search `digital card` → `YYYY-MM-DD USBank Digital Card Prod Deployment`
* **Sandbox (All services on one page):** `Sysops` → `Week 1 Test Patching YYYY-MM-DD` (or `Week 2 Test Patching YYYY-MM-DD`)

### Who to Email (`Deployment Notifications`)
Always check **`https://cpiservicedesk.atlassian.net/wiki/spaces/PAY/pages/2504294401/Deployment+Notifications`** before sending:

* **All Production patching/deployments:** Always include **All Cskou** (IT Security): **`acskou@cpicardgroup.com`**
* **Digicard & USBank Workflow:** Include **Norwich Team** + **USBank Team** (+ **All Cskou** for Prod)
* **Be explicit in the email:** Always state clearly in the subject/body whether you are patching **Production** or **Sandbox**.

---

## 7. Connecting to Servers & Running Patch Commands

### Step 1: Open Your Terminal & Activate the Environment
Open a terminal tab and activate the environment for the target account:

```bash
# For Production (changes into ~/src/production_resources_infrastructure and activates venv)
prod_venv
```

*(For Sandbox, navigate to your `sandbox_resources_infrastructure` directory and activate its virtual environment.)*

If you want to browse all available target files (`targets/linux/*.yml`), open the repository in PyCharm:

```bash
pycharm .
```

### Step 2: Export Fresh AWS Credentials
Every time you open a **new `(venv)` terminal tab**, you must load fresh AWS temporary credentials—this is required for both `ec2-session` and `fab`.

1. Open **`https://d-9067b3d809.awsapps.com/start/#/`** (sign in with Okta + Duo Push).
2. Expand the account and role you need:
   * **Production Digital:** `prod-digital` (`174221850087`) → **`prod-digital-devops`**
   * **Sandbox / Test Digital:** `test-digital` (`305507650680`) → **`test-digital-devops`**
3. Click **`Access keys`** → **Option 1: Set AWS environment variables** → copy and paste them into your terminal:

```bash
export AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_SESSION_TOKEN="your-session-token"
```

### Step 3: Connect Directly to a Server (`ec2-session`)
Use `ec2-session` whenever a checklist requires running commands directly on a server (such as clearing Logstash queues, fixing `~/resources` permissions, or freeing disk space):

```bash
# 1. Start an SSM session to the server
ec2-session <server-name>
# Example:
ec2-session prod-logstash-master

# 2. Once connected (ssm-user@...), switch to ec2-user
sudo su ec2-user

# 3. Run your server-side commands here, then exit twice when finished
exit
exit
```

### Step 4: Run the Fabric Patch Command (`fab`)
Find the matching target file under `targets/linux/` and run:

```bash
fab -f targets/linux/<target_file>.yml server:patch
```

Common examples:

```bash
# Logstash
fab -f targets/linux/logstash_master.yml server:patch
fab -f targets/linux/logstash_worker.yml server:patch

# Combo Reporting
fab -f targets/linux/prod-combo-reporting-a.yml server:patch
fab -f targets/linux/prod-combo-reporting-b.yml server:patch

# Sandbox TeamCity
fab -f targets/linux/teamcity_master.yml server:patch
fab -f targets/linux/teamcity-agent-k.yml server:patch
```

**When prompted during `fab`:**
* `Do you want to continue - type Yes [y/N]:` → type **`Yes`** and press Enter.
* If a browser tab pops up for **`botocore-client-cpi-sso`**, click **`Allow access`**.

> [!TIP]
> **How many services can you patch at once?**
> Start with **1 server at a time** so you can watch the output closely. Once comfortable, you can run up to **2 services at once** in separate terminal tabs—never more than 2 at a time, so you don't miss an error.

---

## 8. Watching the Output & Common Fixes

Watch the terminal output until you see `All done` (around **5 minutes** for most servers, or **~7 minutes** for Logstash because it reinstalls Logstash plugins). Keep an eye on:

* **Disk space check (default 85% threshold):**
  * `server:patch` clears old Docker images and checks filesystem usage. If any partition is over **85%**, the script stops with an error.
  * **How to fix:**
    ```bash
    ec2-session <server-name>
    sudo su ec2-user
    df -h
    # Clean up redundant old logs, unused files, or old packages, then exit twice
    exit
    exit
    # Re-run the patch command
    fab -f targets/linux/<target_file>.yml server:patch
    ```
* **Kernel & package upgrades (`server:prep`):** Confirm the `kernel` package updates cleanly (`Installed: kernel-...` / `Removed: kernel-...`) with no package errors.
* **Service checks:** Confirm SSH config, Swapspace, Docker, **Rapid7**, and **Filebeat** (`Restarting filebeat (via systemctl): [ OK ]`) all pass cleanly.

---

## 9. Service-Specific Notes & Checklists

### Logstash (Prod)
* **Why we clear the dead letter queue:** Over the month, the dead letter queue can fill up and stall Logstash from sending logs to ElasticSearch.
* **Steps per node (`prod-logstash-master`, then `prod-logstash-worker`):**
  1. Connect via `ec2-session` → `sudo su ec2-user` and clear the queue:
     ```bash
     sudo rm -rf /var/lib/logstash/dead_letter_queue/*
     ```
  2. *(One-time fix if migrating a host from rootful to rootless Docker)* Delete `~/resources`, recreate it, and run:
     ```bash
     chown -R ec2-user:ec2-user ~/resources
     ```
  3. Exit back to `(venv)` and run `fab -f targets/linux/logstash_master.yml server:patch` (then `logstash_worker.yml`).
  4. Verify logs are still arriving in **ElasticSearch**.
  5. Tail the log on the server to confirm clean startup:
     ```bash
     tail -f /var/log/logstash/logstash-plain.log
     ```
  6. Check that the load balancer's master instance status is **`In-Service`** (can take up to 5 minutes).

### Combo Reporting (Prod)
Patch one node at a time so traffic stays up:
1. **Drain `prod-combo-reporting-a`** from the AWS Target Group and wait for it to finish draining (~5 minutes).
2. *(One-time rootful→rootless Docker fix if needed)* Delete/recreate `~/resources` and run `chown -R ec2-user:ec2-user ~/resources`.
3. Patch Node A:
   ```bash
   fab -f targets/linux/prod-combo-reporting-a.yml server:patch
   ```
4. **Register `prod-combo-reporting-a` back** into the Target Group and wait until it is **healthy**.
5. Repeat steps 1–4 for **`prod-combo-reporting-b`** (`fab -f targets/linux/prod-combo-reporting-b.yml server:patch`).
6. **If something breaks:** Diagnose whether it is quick to fix and roll forward, or roll back by downgrading the version and redeploying.

### Push Provisioning & USBank Digital Card (Prod)
Follow the cloned Confluence page checklist for each service—draining one node at a time in the Target Group, running `fab -f targets/linux/<target_file>.yml server:patch`, and confirming the node returns to **healthy** before moving to the next node.

### Sandbox / Test Patching
Sandbox uses **one single Confluence page** for all services due that week (`Week 1 Test Patching` or `Week 2 Test Patching` in `Sysops`), and you normally **do not** need to drain Target Groups because Sandbox has single-instance services.

* **TeamCity timing rule:** Patch TeamCity **only when nobody is running tests** (patching reboots TeamCity and breaks active runs—**aim for before 10:00 AM**).
* **TeamCity Agents prerequisite:** Start stopped TeamCity agent instances in AWS before running `server:patch` against them.
* **TeamCity Master & Agents commands:** Follow the Confluence checklist—for Master, test the site before and after (~5 mins; clear browser cookies if needed) and run `server:deploy` after `server:patch`; for Agents, run `chown -R ec2-user:ec2-user ~/resources`, `filebeat:configure`, `fab -f targets/linux/teamcity-agent-k.yml server:patch`, and `server:deploy`.
* **Non-ECS Kernel Version Check (Sandbox):** After patching finishes, check if the kernel version updated automatically. If not, compare against other servers; if a newer version is available, `ec2-session` into the server and run:
  ```bash
  sudo apt-get install linux-image-<new_version_number>-aws
  sudo reboot
  ```

---

## 10. Wrapping Up

1. Double-check all patched services are healthy (Target Groups `In-Service` / healthy, ElasticSearch receiving Logstash logs, TeamCity accessible in Sandbox, kernel versions verified).
2. Send a **patching completion email** to the same `Deployment Notifications` list (clearly stating **Production** or **Sandbox**).
3. Close all subtasks and the main **Jira ticket**, and close the **ServiceNow Change Request**.
