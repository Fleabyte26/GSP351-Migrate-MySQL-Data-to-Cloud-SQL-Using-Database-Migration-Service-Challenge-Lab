# Google Cloud Skills Boost: GSP351 Troubleshooting & Survival Guide
### Migrate MySQL Data to Cloud SQL Using Database Migration Service (Challenge Lab)

If you have attempted **GSP351** repeatedly only to hit endless spinners, grayed-out buttons, or vague connection failures, you are not alone. This lab is notorious for UI validation race conditions and background service handshake delays.

This guide documents the exact workarounds, timing quirks, and tips needed to complete the lab 100% reliably.

I recommend Cloudwallah video as most helpful step by step video
https://www.youtube.com/watch?v=_8YB5vFDvws&t=435s
---

## 🔑 The Golden Rules of GSP351

1. **Be Patient with "Saving Destination" (4–5 minutes):** When choosing an *Existing Instance* in the destination step, the Cloud Console often appears frozen. **Do not refresh.** It takes up to 5 minutes for Google's control plane to bind the managed Cloud SQL instance to the DMS tenant project.
2. **Work Around the UI Validation Glitch:** The `Create & start job` button frequently stays grayed out even after a green test run. To unstick it, click back to step **5 (Configure migration databases)**, then return to step **6 (Test and create migration job)**, and run the test a second time.
3. **Avoid Localhost Denial on the Source VM:** Running standard `mysql -u admin -p` from the VM shell often fails with `Access denied for user 'admin'@'localhost'`. Always connect using the VM's **External IP**: `mysql -h <EXTERNAL_IP> -u admin -p`.

---

## 📋 Step-by-Step Walkthrough

### Task 1: Create the Source Connection Profile
1. Navigate to **Database Migration** > **Connection profiles**.
2. Click **Create Profile** and select **MySQL**.
3. Fill in the parameters:
   * **Connection profile name:** `mysql-cp`
   * **Host / IP:** The external IP of your Compute Engine instance (`prd-mkt-...` or `tst-...`).
   * **Port:** `3306`
   * **Username:** `admin`
   * **Password:** `changeme`
   * **Region:** Your assigned lab region (e.g., `us-west1`).
4. Click **Create** and wait until the status shows **READY**. Check progress on Task 1.

---

### Task 2: One-Time Migration Job (Public IP Allowlist)
1. Navigate to **Migration jobs** > **Create Migration Job**.
2. **Get started:**
   * **Job Name:** Same as your destination instance ID (e.g., `mysql-mkt-9xx` / `mysql-pln-...`).
   * **Source Engine:** MySQL.
   * **Destination Engine:** Cloud SQL for MySQL.
   * **Job Type:** **One-time**.
3. **Source:** Select `mysql-cp`.
4. **Destination:**
   * Choose **Existing instance**.
   * Select your assigned non-continuous instance (e.g., `mysql-pln-b6q`).
   * **Password:** `changeme` (or root default).
   * Click **Save & Continue** and **WAIT 3–5 MINUTES**. The console will look stuck—let it finish.
5. **Connectivity:** Choose **IP allowlist**.
6. **Configure databases:** Leave as **All databases**.
7. **Test & Create:**
   * Click **Test Job**.
   * *If `Create & start job` is grayed out:* Click step 5 on the left menu, come back to step 6, and click **Retest job**.
   * Click **Create & start job**.
8. Once the status shows **Completed**, check progress on Task 2.

---

### Task 3: Continuous Migration Job (VPC Peering)
*(Tip: You can open this wizard in a second browser tab while waiting on Task 2.)*

1. Click **Create Migration Job**.
2. **Get started:**
   * **Job Name:** Same as your continuous instance (e.g., `mysql-pln-b6q-cont`).
   * **Source Engine:** MySQL.
   * **Destination Engine:** Cloud SQL for MySQL.
   * **Job Type:** **Continuous**.
3. **Source:** Select `mysql-cp`.
4. **Destination:**
   * Choose **Existing instance**.
   * Select the continuous instance (`...-cont`).
   * Enter the password, click continue, and wait out the background handshake.
5. **Connectivity:** Select **VPC peering** and choose the **`default`** network.
6. **Test & Create:**
   * Run the test. If grayed out, toggle back to step 5 and re-test.
   * Click **Create & start job**.
7. Wait until the job enters the **Running** state (phase: `CDC` / `Continuous`). Check progress on Task 3.

---

### Task 4: Replicate Updated Source Data
1. Go to **Compute Engine** > **VM Instances** and click **SSH** on your source VM.
2. Connect to MySQL using the external IP:
   ```bash
   mysql -h <SOURCE_VM_EXTERNAL_IP> -u admin -p
   # Password: changeme
