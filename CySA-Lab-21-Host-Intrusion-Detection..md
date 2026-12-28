# CySA+ Lab 21: Host Intrusion Detection with AlienVault OSSIM

**Cybersecurity lab walkthrough | Host-based intrusion detection | SIEM monitoring | Incident investigation**

> **Portfolio note:** This is an educational walkthrough based on the NDG CySA+ Lab 21 training guide. The events described as *expected* are lab outcomes, not claims that I personally observed them. Add your own screenshots, timestamps, and findings after completing the exercise.

## 1. Project overview

This lab demonstrates how to deploy and monitor **host-based intrusion detection system (HIDS)** agents on Windows Server and Linux Mint, collect their security events in **AlienVault OSSIM**, correlate suspicious activity into alarms, and produce an investigation report.

### Learning objectives

- Register networks and endpoint assets in a SIEM.
- Build a real-time security monitoring dashboard.
- Deploy and verify OSSEC HIDS agents on Windows and Linux.
- Detect file integrity changes, repeated login failures, and account creation.
- Configure Windows AppLocker audit policies and forward events to OSSIM.
- Investigate alerts and export an alarms report.

### Key concepts

| Term | Explanation |
|---|---|
| **HIDS** | Software that monitors events and changes on an individual host, such as authentication failures or modifications to important files. |
| **NIDS** | A network intrusion detection system that examines network traffic rather than relying primarily on host logs. |
| **SIEM** | Security Information and Event Management: central collection, analysis, correlation and investigation of security events. |
| **OSSEC** | The host intrusion detection agent used by this training environment. |
| **File integrity monitoring (FIM)** | Detects changes to monitored files by comparing attributes such as checksums. |
| **Correlation rule** | Logic that combines events or conditions to identify suspicious activity and potentially trigger an alarm. |
| **AppLocker** | Windows application-control technology that can audit or enforce application execution rules. |

## 2. Lab environment

The guide uses an isolated virtual network with the following systems:

| System | IP address | Role |
|---|---|---|
| AlienVault OSSIM | `172.16.1.2` | SIEM and HIDS management server |
| Windows Server 2019 (WinOS) | `192.168.0.50` | Monitored Windows endpoint |
| Linux Mint (MintOS) | `192.168.0.60` | Monitored Linux endpoint and browser workstation |
| Ubuntu Server | `172.16.1.10` | Additional lab host |
| Kali Linux | `203.0.113.2` | Additional security testing host |
| pfSense | `203.0.113.1`, `172.16.1.1`, `192.168.0.1` | Network firewall and router |

**Network segments:** Internal `192.168.0.0/24`; DMZ `172.16.1.0/28`.

The original guide provides shared training credentials. They are deliberately **not reproduced here**. Use the credentials provided by your own authorized lab environment. Do not commit real passwords, authentication keys, or confidential screenshots to GitHub.

## 3. Task 1: Access OSSIM and configure assets

### 3.1 Connect to the web console

1. Boot the OSSIM appliance and wait for its login prompt.
2. Log in to the Linux Mint workstation.
3. Open Firefox and navigate to `https://172.16.1.2`.
4. If the isolated lab appliance uses a self-signed certificate, follow the training instructions to proceed **only after verifying that this is your expected lab host**. Never routinely bypass certificate warnings in production.
5. Sign in to the OSSIM web interface with the lab-provided administrator credentials.

**Why:** OSSIM is the central location where assets, incoming events, alarms and reports are managed.

### 3.2 Add the internal network

1. Open **Environment > Assets & Groups > Networks**.
2. Choose **Add Network**.
3. Enter the name `Internal_192_168_0_0_24`.
4. Enter CIDR `192.168.0.0/24`.
5. Save.

**Explanation:** `/24` describes a network with 256 IPv4 addresses, typically 254 usable host addresses. Both WinOS and MintOS are within this subnet. Registering the subnet tells OSSIM which internal network should be included in asset management.

### 3.3 Discover assets

1. Select **Assets > Add Assets > Scan for New Assets**.
2. Choose the internal `192.168.0.0/24` network.
3. Disable **Enable reverse DNS Resolution** as directed by the lab.
4. Start the scan and wait for it to finish.
5. Follow the guide's appliance reboot step, then reconnect to OSSIM.

**Why disable reverse DNS?** It avoids delays or failed hostname lookups when reverse DNS is unavailable in the training environment.

**Expected result:** Linux Mint appears in the asset list. Windows may not be discovered because of its firewall configuration.

### 3.4 Register Windows Server manually

Open **Assets > Add Assets > Add Host** and enter:

| Field | Value |
|---|---|
| Name | `Host-192-168-0-50` |
| IP address | `192.168.0.50` |
| Asset value | `5` |
| Operating system | Microsoft Windows Server 2019 |
| Device type | General Purpose |

Save and confirm the host appears in the inventory.

**Why asset value 5 matters:** In this exercise it represents a high-value system. OSSIM uses asset importance when assessing event risk, so suspicious activity against this host may receive a higher risk score.

**Verification:** Both Windows Server and Linux Mint should be listed as assets.

## 4. Task 2.1: Create a real-time HIDS dashboard

1. Navigate to **Dashboards > Overview**.
2. Select the pencil icon to enter edit mode.
3. Add a new tab named **HIDS Events** with **1 column**.
4. Choose **Add Widget > Real Time**.
5. Keep the default widget settings, select **Next**, then **Save Widget**.
6. Return to view mode.

**Why:** SOC analysts need a central view of incoming security activity. This widget shows general real-time SIEM events on a tab labeled HIDS Events; the tab name alone does not filter every event to HIDS.

**Verification:** The new tab contains the real-time event widget.

## 5. Task 2.2: Deploy HIDS agents

### 5.1 Windows: permit lab management traffic

On WinOS, sign in as Administrator and run PowerShell with administrative privileges:

```powershell
New-NetFirewallRule -DisplayName "Allow Access from OSSIM" -Name "OSSIM_Access" -Direction Inbound -Action Allow -RemoteAddress "172.16.1.2" -Enabled True
```

| Parameter | Purpose |
|---|---|
| `New-NetFirewallRule` | Creates a Windows Firewall rule. |
| `-Direction Inbound` | Applies to incoming connections. |
| `-Action Allow` | Permits matching connections. |
| `-RemoteAddress` | Restricts the remote source to the OSSIM appliance. |
| `-Enabled True` | Enables the rule. |

**Security consideration:** The lab command does not specify a protocol or port. It is broader than an ideal production rule. In a real deployment, restrict access to documented required ports and protocols.

### 5.2 Windows: deploy and verify OSSEC

1. On MintOS, open **Environment > Assets & Groups**.
2. Open details for `Host-192-168-0-50`.
3. Select **Actions > Deploy HIDS Agent**.
4. Leave the domain blank and enter the lab Windows administrator credentials.
5. Deploy the agent.
6. Navigate to **Environment > Detection > HIDS Control** and restart the HIDS service.
7. Open **Agents** and confirm the Windows agent is **ACTIVE**.

**Why:** The endpoint agent collects local security events and sends them to the central monitoring system. An installed but disconnected agent cannot provide dependable telemetry.

### 5.3 Linux: register the agent

The lab image already has OSSEC installed on MintOS.

1. In OSSIM, open **Environment > Detection > Agents**.
2. Select **Add Agent** and choose `192.168.0.60`.
3. Save the agent entry.
4. Use the key icon for the Linux host to display its authentication key.
5. Copy the key securely; **never add it to this repository**.

On MintOS, open a terminal:

```bash
sudo /var/ossec/bin/manage_agents
```

Select `I` to import, paste the authentication key, confirm the agent details, answer `y`, and quit with `Q`.

Restart and verify:

```bash
sudo /var/ossec/bin/ossec-control stop
sudo /var/ossec/bin/ossec-control start
sudo /var/ossec/bin/ossec-control status
cat /var/ossec/logs/ossec.log | more
```

Look for a successful connection to `172.16.1.2`. Restart HIDS in OSSIM and verify the Linux agent is **Active**.

**Why the key matters:** It identifies and authorizes the agent when it communicates with the OSSEC server.

## 6. Task 2.3: Generate and investigate HIDS events

### 6.1 File integrity change

On WinOS:

1. Open **OSSEC > Manage Agent**.
2. Verify that the agent is running and points to `172.16.1.2`.
3. Select **View > View Config**.
4. Find the integrity-check frequency value `72000` and change it to `360`.
5. Save the configuration and restart the agent.

**Explanation:** `72000` seconds equals 20 hours; `360` seconds equals 6 minutes. Reducing the interval makes the lab's integrity-check behavior easier to observe.

In OSSIM, navigate to **Analysis > Security Events (SIEM)** and filter:

- Time: **Last Hour**
- Data source: **AlienVault HIDS**
- Search: `192.168.0.50`
- Search field: **Src or Dst IP**

**Expected event:** `Integrity Checksum Changed`.

**Analyst interpretation:** A monitored file's checksum changed. This might be an authorized configuration update or unauthorized tampering. Review the file, change time, responsible user and change approval before deciding whether it is malicious.

### 6.2 Simulate failed Windows logins

**Only perform this test on the authorized training VM.**

1. Restart the Windows OSSEC agent.
2. Lock WinOS and return to its sign-in screen.
3. Attempt an Administrator login using an incorrect password **six times within 30 seconds**, as the lab directs.
4. Return to OSSIM, refresh the SIEM page, and filter **Last Hour > AlienVault HIDS > 192.168.0.50 > Src or Dst IP**.
5. Select **Grouped** to inspect the Windows logon failure events.
6. Clear filters, choose **Last Day**, select the `Directive_alert` data source, and search again.
7. Open **Analysis > Alarms**.

**Expected results:** Windows logon failures, a brute-force correlation directive and a medium-risk alarm in this lab configuration.

**Why:** One failed password may be a mistake. Repeated failures in a short time can indicate password guessing. OSSIM correlates events according to its configured directives.

**SOC investigation questions:**

- Which account was targeted?
- What source address or host initiated the attempts?
- Were the attempts concentrated in a short time?
- Did a successful authentication follow?
- Was this an approved test, a user mistake, or suspicious activity?
- Does the host's importance change the response priority?

**Event vs. alarm:** An event records activity. An alarm is raised when detection or correlation logic determines that the activity warrants attention.

### 6.3 Detect Linux account creation

On MintOS, create the lab's test account:

```bash
sudo useradd Fred
sudo passwd Fred
```

Enter a temporary password when prompted. Do not publish it.

In OSSIM, filter **Last Day > AlienVault HIDS > 192.168.0.60 > Src or Dst IP**, then select **Grouped**.

**Expected events:**

- `New user added to the system`
- `User changed password`

**Why:** Unauthorized accounts can provide persistence after a compromise. Account creation is not automatically malicious, but it should be checked against approved administration activity.

## 7. Task 2.4: Monitor applications with Windows AppLocker

### 7.1 Enable OSSIM's AppLocker detection rule

1. In OSSIM, open **Environment > Detection > Config**.
2. Find `alienvault-windows-applocker_rules.xml` in disabled rules.
3. Enable the rule and save.
4. Restart the HIDS service.

**Why:** OSSIM requires suitable rules to interpret collected AppLocker events and generate the intended detections.

### 7.2 Configure AppLocker auditing on WinOS

1. Open **Services** as Administrator.
2. Find **Application Identity**, start it and confirm it is running.
3. Open **Local Security Policy > Application Control Policies > AppLocker**.
4. Select **Configure Rule Enforcement**.
5. Set both **Executable Rules** and **Windows Installer Rules** to **Configured > Audit Only**.
6. Save the policy.

**Why Audit Only?** It records rule outcomes without enforcing blocks. This allows administrators to assess an application policy before deploying enforcement.

### 7.3 Create application rules

For **Executable Rules**:

1. Right-click the rule list and select **Automatically Generate Rules**.
2. Keep the folder as `C:\Program Files`.
3. Accept the default preferences for publisher and hash rules.
4. Review and create the rules.
5. Add the default rules if prompted.

For **Windows Installer Rules**, select **Create Default Rules**.

**Rule types:**

- **Publisher:** Identifies digitally signed software according to publisher-related attributes.
- **Path:** Matches software at specified file locations.
- **Hash:** Matches a specific file's hash and may need updating when the file changes.

**Analyst note:** A signed application is not automatically safe. Rules should reflect the organization's software policy and risk tolerance.

### 7.4 Forward AppLocker channels through OSSEC

On WinOS, open the OSSEC agent configuration and add these entries within the existing `ossec_config` structure:

```xml
<localfile>
  <location>Microsoft-Windows-AppLocker/EXE and DLL</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Microsoft-Windows-AppLocker/MSI and Script</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Save the file, restart OSSEC, and verify that the agent is running.

**Explanation:** The first event channel covers executable and DLL activity; the second covers MSI and script activity. `eventchannel` tells OSSEC to collect from Windows Event Log channels.

### 7.5 Test application execution

1. On WinOS, open Notepad++ and close it.
2. On MintOS, open OSSIM's **Analysis > Security Events (SIEM)**.
3. Filter **Last Day > AlienVault HIDS > 192.168.0.50 > Src or Dst IP**.
4. Select **Grouped** and open the relevant AppLocker event.

**Expected event:** `AppLocker allowed a program to execute`.

Inspect the application, user and host details. In the training configuration, the event may contribute to a medium-risk alarm. **An allowed execution is not itself evidence of an attack.**

### 7.6 Test software installation monitoring

1. On WinOS, open the lab **Toolbox** folder.
2. Run the supplied `open-jre_x86-32_windows_8u302b08` installer.
3. Complete the installation wizard using the lab's instructions.
4. Return to OSSIM and search recent HIDS events for `192.168.0.50`.
5. Open **Analysis > Alarms** to inspect any related alarm.

**Expected events:**

- `Application Installed`
- `AppLocker allowed an MSI or Script to execute`

**Why:** Monitoring installations can help identify unauthorized software or changes that introduce risk. Investigators should check the installer source, signer, approving change request and endpoint context.

## 8. Task 2.5: Export the alarms report

1. On MintOS, open **Reports > Overview** in OSSIM.
2. Locate **Alarms Report**.
3. Include all required report sections and set a date range covering the lab session.
4. Click **Download PDF** and save the result.
5. Open the downloaded file from the Linux user's **Downloads** folder.

**Purpose:** The report provides a record of the generated alarms for further investigation, documentation and risk-mitigation decisions.

### Suggested investigation report structure

For each significant alarm, record:

1. **Summary:** What happened and why it matters.
2. **Affected asset:** Hostname, IP address and business importance.
3. **Timeline:** Event times and sequence.
4. **Evidence:** Event names, relevant logs, rule names and screenshots.
5. **Assessment:** Authorized activity, suspicious activity or unresolved.
6. **Recommended action:** Validate the change, investigate authentication, review accounts or strengthen controls.
7. **Outcome:** Confirmed findings and any follow-up needed.

## 9. Expected event summary

| Lab action | Expected event or alarm | Analyst interpretation |
|---|---|---|
| Modify OSSEC configuration | Integrity Checksum Changed | A monitored file was modified. |
| Submit six incorrect Windows passwords | Windows Logon Failure | Repeated authentication failures occurred. |
| Match the brute-force directive | Brute-force-related alarm | Correlation identifies possible password guessing. |
| Create Linux user `Fred` | New user added to the system | A new account was created. |
| Set the new account password | User changed password | An account password was changed. |
| Launch Notepad++ | AppLocker allowed a program to execute | Application execution was logged. |
| Install OpenJRE | Application Installed | A software installation was recorded. |
| Run an MSI installer | AppLocker allowed an MSI or Script to execute | Installer activity was logged. |

These are **expected** outcomes from the lab guide. Actual events depend on configuration, rule matching and successful agent communication.

## 10. SOC analyst lessons

### Detection is not confirmation

A failed login, new account or modified file may be legitimate. Analysts need supporting evidence and context before classifying an event as malicious.

### Correlation improves visibility

Several related events can be more meaningful than one isolated log entry. Repeated authentication failures over a short interval are a good example.

### Endpoint visibility complements network monitoring

A network sensor may observe traffic patterns, while a HIDS agent can report local user activity, file changes and application events.

### Asset criticality affects prioritization

A suspicious event involving a high-value server may require more urgent investigation than a similar event on a low-impact test device.

### Reporting closes the investigation loop

A useful report captures evidence, assessment, decisions and recommended follow-up rather than merely listing alert names.

## 11. Completion checklist

- [ ] Register the internal network and endpoint assets.
- [ ] Create the HIDS Events dashboard.
- [ ] Deploy and verify the Windows HIDS agent.
- [ ] Register and verify the Linux HIDS agent.
- [ ] Observe the file integrity event.
- [ ] Observe repeated Windows login failures.
- [ ] Inspect the brute-force correlation and alarm.
- [ ] Observe Linux user creation and password-change events.
- [ ] Enable AppLocker rules in OSSIM.
- [ ] Configure Windows AppLocker in Audit Only mode.
- [ ] Configure OSSEC AppLocker event channels.
- [ ] Observe executable and installer activity.
- [ ] Export and review the alarms report.
- [ ] Add personally captured, sanitized evidence to the portfolio.

## 12. Evidence to add after completing the lab

For a stronger GitHub portfolio, add your own **sanitized** screenshots of:

- OSSIM asset inventory with both monitored hosts.
- Active Windows and Linux HIDS agents.
- The real-time dashboard.
- The file integrity event.
- Grouped Windows logon failures and the correlated alarm.
- Linux account creation events.
- AppLocker application execution and installation events.
- The final alarms report, with sensitive information redacted.

Do not publish raw credentials, agent authentication keys, private organizational data or unnecessary personal information.

## 13. Reference and attribution

- **Primary lab guide:** Network Development Group (NDG), *CySA+ Lab Series, Lab 21: Host Intrusion Detection with OSSIM*, document version 2022-10-10, copyright 2022.
- The guide references **CompTIA CySA+ CS0-002** objectives. Its interface steps and screenshots describe the training environment used in that edition; newer versions may differ.
- This README is an independently written explanatory walkthrough of the provided lab guide, not a reproduction of its screenshots or full text.

---

**Portfolio focus:** Host intrusion detection, security monitoring, log analysis, SIEM correlation, application control and security reporting.
