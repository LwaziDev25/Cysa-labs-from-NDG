# host intrusion detection with ossim

**Course:** NDG CySA+ Lab Series  
**Lab:** 21 - Host Intrusion Detection with OSSIM  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Practical guide and cybersecurity investigation report  
**Status:** Learner reports performing the practical exercises; personal screenshots, logs and reports were not supplied for independent verification.

## 1. Executive Summary

This lab demonstrates host-based intrusion detection (HIDS) using AlienVault OSSIM and OSSEC agents on Windows Server and Linux Mint. It covers asset discovery, agent deployment, file-integrity monitoring, failed-login detection, Linux user-account monitoring, Windows AppLocker audit events, SIEM investigation, alarm correlation and reporting.

The supplied NDG manual illustrates expected HIDS events for configuration changes, repeated unsuccessful Windows logins, new Linux user accounts, password changes, application execution and software installation. These are **training-manual demonstrations**, not independently verified observations from the learner's own lab session.

## 2. Scope and Objectives

- Configure internal network assets in OSSIM.
- Create a real-time HIDS monitoring dashboard.
- Deploy and verify OSSEC HIDS agents on Windows and Linux hosts.
- Generate controlled file-integrity and authentication events.
- Review user-account creation and password-change events.
- Configure Windows AppLocker in audit-only mode and forward events to OSSIM.
- Investigate SIEM events, correlation alarms and risk classifications.
- Produce an alarms report and document security recommendations.

## 3. Lab Environment

| Component | Lab IP address | Role |
|---|---|---|
| AlienVault OSSIM | 172.16.1.2 | Central HIDS management, SIEM and reporting |
| WinOS (Windows Server 2019) | 192.168.0.50 | Windows OSSEC agent and AppLocker test host |
| MintOS (Linux Mint) | 192.168.0.60 | Linux OSSEC agent and OSSIM browser workstation |
| pfSense | 192.168.0.1 / 172.16.1.1 / 203.0.113.1 | Network segmentation and routing |
| Internal network | 192.168.0.0/24 | Asset discovery and host monitoring scope |

**Tools:** AlienVault OSSIM, OSSEC HIDS, Windows PowerShell, Windows Defender Firewall, Windows AppLocker, Local Security Policy, Windows Event Logs and OSSIM SIEM.

**Scope:** Authorized isolated NETLAB+ environment. Lab passwords and agent authentication keys are omitted for security.

## 4. Technical Background

**HIDS versus NIDS:** A host-based IDS monitors activity on individual endpoints, including system files, authentication events, user changes and application activity. A network-based IDS inspects traffic passing through network sensors. Combining both provides more context than either alone.

**OSSEC agents:** Agents collect selected host activity and communicate with the central HIDS manager. A successful installation is not enough; connectivity, agent status and actual event receipt should be verified.

**File integrity monitoring:** A checksum or metadata change can identify altered files. It does not automatically mean malicious tampering. Authorized configuration edits, software updates and normal administration can also produce changes.

**AppLocker audit mode:** AppLocker can record what an application policy would allow or block without enforcing a block. An audit-only event is evidence of a policy decision, not proof that execution was prevented.

## 5. Practical Guide and Methodology

### Phase 1: Configure OSSIM networks and assets

1. On MintOS, access the lab OSSIM interface at `https://172.16.1.2` and authenticate with the authorized account. Verify the appliance identity before proceeding past any lab certificate warning.
2. Open **Environment > Assets & Groups > Networks**.
3. Add the internal network with name `Internal_192_168_0_0_24` and CIDR `192.168.0.0/24`.
4. Under **Assets**, run an authorized asset scan of the internal network. The manual disables reverse DNS resolution for this exercise.
5. Review discovered assets. The manual shows MintOS discovered while the Windows host may not respond because of its firewall.
6. Add WinOS manually if necessary, using address `192.168.0.50`, Windows Server 2019 and lab asset value **5**.
7. Confirm both Windows and MintOS are represented in the OSSIM asset inventory.

**Expected outcome:** The internal subnet and monitored hosts are available in OSSIM. **Evidence:** Network entry, scan result and asset inventory screenshots.

### Phase 2: Create a HIDS dashboard

1. Open **Dashboards > Overview** and enter edit mode.
2. Add a new tab titled **HIDS Events**, using **1 column**.
3. Add a **Real Time** widget with the lab's default configuration.
4. Save the widget and return to view mode.
5. Confirm the dashboard can display incoming host security events.

**Expected outcome:** A dedicated real-time HIDS view is available. Dashboard creation alone does not confirm agent connectivity.

### Phase 3: Deploy the Windows HIDS agent

1. On WinOS, prepare a temporary firewall exception for management traffic from the OSSIM appliance. The manual uses a PowerShell rule restricted by source IP:

   ```powershell
   New-NetFirewallRule -DisplayName 'Allow Access from OSSIM' -Name 'OSSIM_Access' -Direction Inbound -Action Allow -RemoteAddress '172.16.1.2' -Enabled True
   ```

2. **Security improvement:** This training rule allows traffic from the specified source across ports and protocols unless further constrained. In production, restrict protocol, ports, profile and duration to documented deployment requirements.
3. In OSSIM, open the Windows asset details and select **Actions > Deploy HIDS Agent**.
4. Provide the authorized administrative credentials through the deployment form. Do not record credentials in screenshots or notes.
5. Check the asset's HIDS indicator and **Environment > Detection > HIDS Control > Agents**.
6. Verify the Windows agent is **Active**, and that the OSSEC server address points to `172.16.1.2`.

**Expected outcome:** The manual illustrates a successful Windows agent deployment and active status. **Learner-specific status:** Not independently verified.

### Phase 4: Register the Linux HIDS agent

1. In OSSIM, open **Detection > HIDS Control > Agents** and add MintOS (`192.168.0.60`) as an agent.
2. The lab states that the OSSEC software is already installed because the environment has no internet access.
3. Obtain the agent authentication key through the authorized OSSIM management interface. Treat it as a secret; do not publish it.
4. On MintOS, use the installed OSSEC management utility to import the assigned key:

   ```bash
   sudo /var/ossec/bin/manage_agents
   ```

5. Restart and check the agent:

   ```bash
   sudo /var/ossec/bin/ossec-control stop
   sudo /var/ossec/bin/ossec-control start
   sudo /var/ossec/bin/ossec-control status
   sudo tail -n 50 /var/ossec/logs/ossec.log
   ```

6. Verify the log reports a connection to OSSIM at `172.16.1.2`, then confirm **Active** status in the OSSIM agent list.

**Expected outcome:** Both Windows and Linux endpoints report to the HIDS manager. An active indicator should be corroborated by recent agent communication.

### Phase 5: Test Windows file-integrity monitoring

1. In the Windows OSSEC agent configuration, the manual changes the system-integrity check interval from **72000 seconds (20 hours)** to **360 seconds (6 minutes)** for training.
2. Save the configuration and restart the OSSEC agent using the agent manager.
3. In OSSIM, filter **Analysis > Security Events (SIEM)** by **AlienVault HIDS**, host `192.168.0.50` and a relevant recent time range.
4. Review any **Integrity Checksum Changed** event and record its affected file, timestamp, host and rule details.
5. Restore the normal monitoring interval after the exercise if required.

**Expected outcome:** The manual illustrates an integrity event associated with the controlled configuration change. A file change is not inherently malicious.

### Phase 6: Test failed-login detection and correlation

1. On the isolated Windows host, perform the manual's controlled authentication-failure exercise: **six incorrect login attempts within 30 seconds**.
2. In OSSIM, refresh the SIEM page and filter for Windows HIDS events from `192.168.0.50`.
3. Review **Logon Failure - Unknown user or bad password** events and their timestamps.
4. Search **Directive_alert** events and inspect any correlated brute-force alarm.
5. The manual uses an asset value of **5** for WinOS and illustrates a **MED** risk alarm. Verify actual values rather than assuming the same severity in another run.

**Expected outcome:** Repeated authentication failures generate HIDS records and may trigger a correlation alarm. Failed logins alone do not prove account compromise.

### Phase 7: Monitor Linux account changes

1. On MintOS, the manual creates a disposable test account named `Fred` and assigns a training password. Use only an authorized nonproduction account and avoid publishing its password.
2. In OSSIM, filter **AlienVault HIDS** events for `192.168.0.60` over the relevant period.
3. Look for **New user added to the system** and **User changed password** events.
4. Record the event timestamps, account name, host, rule and whether the activity was authorized.
5. Remove the disposable account after testing if the lab environment requires cleanup.

**Expected outcome:** The manual illustrates user-creation and password-change alerts. These events are audit signals, not automatically indicators of hostile activity.

### Phase 8: Configure Windows AppLocker auditing

1. In OSSIM **Environment > Detection > Config**, enable the rule collection `alienvault-windows-applocker_rules.xml`, save and restart the HIDS service.
2. On WinOS, start the **Application Identity** service.
3. Open **Local Security Policy > Application Control Policies > AppLocker**.
4. Configure **Executable Rules** and **Windows Installer Rules** as **Audit Only**.
5. Generate or review appropriate executable publisher/hash rules for the lab's installed software, plus default Windows Installer rules.
6. In the Windows OSSEC agent configuration, add the two AppLocker event channels:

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

7. Save and restart the OSSEC agent. Confirm that the manager receives the configured event channels.

**Expected outcome:** AppLocker audit records become available to OSSIM through the Windows HIDS agent. Audit-only mode does **not** enforce application blocking.

### Phase 9: Observe application execution and installation events

1. Launch and close a permitted test application, such as **Notepad++**, on WinOS.
2. Filter OSSIM events for `192.168.0.50` and inspect **AppLocker allowed a program to execute**.
3. In the authorized lab, the manual also installs a provided Java runtime package and reviews **Application Installed** and **AppLocker allowed an MSI or Script to execute** events.
4. Inspect event details to identify the executable or installer, user, host and timestamp.
5. Review any associated alarm and confirm whether it was generated by a detection rule or correlation directive.

**Expected outcome:** The manual illustrates application execution and installation events. The presence of an AppLocker audit event does not establish malicious software execution.

### Phase 10: Generate an alarms report

1. In OSSIM, open **Reports > Overview**.
2. Select **Alarms Report** and a date range covering the lab tests.
3. Generate the report as a PDF in the authorized training environment.
4. Verify that relevant authentication, account-change and application-related alarms are included.
5. Preserve a sanitized copy and record report creation time and scope.

**Expected outcome:** The manual demonstrates report generation. The learner's original exported report was not attached.

## 6. Detailed Analytical Findings

### Finding 01: Asset inventory supports host monitoring coverage

**Basis:** Internal-network registration, discovery and manual Windows asset creation.  
**Analysis:** HIDS coverage depends on accurate host inventory; firewall restrictions can prevent discovery even when a host exists.  
**Security relevance:** Monitoring completeness and asset accountability.  
**Validation:** Compare OSSIM assets against the known lab topology.  
**Learner-specific status:** Not independently verified.

### Finding 02: Agent health must be confirmed independently of installation

**Basis:** Windows deployment and Linux OSSEC key-registration procedures.  
**Analysis:** A deployed agent may still fail to communicate because of firewall, key or service problems.  
**Security relevance:** Prevents monitoring blind spots.  
**Validation:** Check active status, last communication and local OSSEC logs.  
**Learner-specific status:** Not independently verified.

### Finding 03: File-integrity events reveal changes, not intent

**Basis:** Windows OSSEC frequency adjustment and integrity alert example.  
**Analysis:** The checksum-change event demonstrates monitoring of modified configuration, but the change was authorized in the lab.  
**Security relevance:** Change detection and integrity monitoring.  
**Validation:** Compare the changed file with approved change records and timestamps.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 04: Authentication failures can produce correlated alarms

**Basis:** Six incorrect Windows login attempts and the manual's brute-force directive.  
**Analysis:** Repeated failed logins may signal guessing, user error or a controlled test. Asset value affects prioritization, not proof of compromise.  
**Security relevance:** Credential attack detection.  
**Validation:** Correlate Windows Security logs, account identity, timestamps and source context.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 05: User and password changes are valuable audit events

**Basis:** Linux account creation and password-change demonstration.  
**Analysis:** New accounts and credential changes warrant review against authorized administrative activity.  
**Security relevance:** Persistence and privilege monitoring.  
**Validation:** Correlate HIDS alerts with system account records and change approval.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 06: AppLocker auditing provides application visibility

**Basis:** AppLocker audit-only rules and OSSEC event forwarding.  
**Analysis:** Application execution and installation events help establish what ran and on which host. Audit-only mode records policy decisions without preventing execution.  
**Security relevance:** Application control assessment and software inventory.  
**Validation:** Compare OSSIM events with Windows AppLocker event channels.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 07: Correlated alarms require careful severity interpretation

**Basis:** Manual's MED-risk examples for Windows login and application events.  
**Analysis:** A higher asset value can increase alarm priority, but a MED label is not equivalent to a confirmed security incident.  
**Security relevance:** SOC triage and escalation.  
**Validation:** Examine rule logic, asset value, event context and supporting logs.  
**Learner-specific status:** Not independently verified.

## 7. Evidence Matrix

| ID | Evidence item | Availability | Purpose |
|---|---|---|---|
| E01 | Internal network and asset inventory | Manual example; learner screenshots not supplied | Asset scope and discovery |
| E02 | HIDS Events dashboard | Manual example; learner screenshot not supplied | Monitoring configuration |
| E03 | Windows HIDS agent status | Manual example; learner output not supplied | Deployment and connectivity |
| E04 | Linux OSSEC logs and status | Manual example; learner logs not supplied | Agent registration |
| E05 | Integrity Checksum Changed event | Manual example; learner event not supplied | File-integrity monitoring |
| E06 | Windows logon failure and alarm | Manual example; learner logs not supplied | Authentication monitoring |
| E07 | Linux account-change events | Manual example; learner events not supplied | User auditing |
| E08 | AppLocker execution and installation events | Manual example; learner events not supplied | Application monitoring |
| E09 | Alarms PDF report | Manual demonstration; learner report not supplied | Reporting and handoff |

## 8. Outcomes and Assessment

**Intended learning outcomes:** Configure host assets, deploy OSSEC agents, monitor integrity and authentication events, audit account changes, collect AppLocker records, review alarms and produce a report.

**Documented example outcomes:** The NDG manual illustrates active Windows/Linux agents, integrity-change alerts, failed-login correlation, Linux account events, AppLocker application events and a generated alarms report. These outcomes are **examples from the manual**, not independently verified personal results.

**Learner completion statement:** The learner reports performing the practical exercises. No original agent logs, OSSIM event exports, screenshots or alarm report were supplied, so exact learner-specific results cannot be certified.

## 9. Risks and Recommendations

- **Reduce firewall exposure:** Restrict the temporary Windows OSSIM access rule to required management ports and remove it when no longer needed.
- **Protect agent credentials:** Never publish OSSEC agent keys or administrative deployment passwords.
- **Monitor agent health:** Alert on disconnected agents and verify event receipt after configuration changes.
- **Tune integrity monitoring:** Choose practical scan intervals based on system importance, event volume and performance overhead.
- **Strengthen authentication:** Investigate repeated failed logins and use strong passwords, account lockout controls and MFA where supported.
- **Review account changes:** Correlate user creation and password changes with authorized change records.
- **Use AppLocker carefully:** Begin with audit-only baselines, review false positives and move to enforcement only after policy testing and approval.
- **Preserve evidence:** Export relevant events and reports before clearing logs; document timestamps, asset values and correlation settings.

## 10. Lessons Learned

Host intrusion detection adds visibility into endpoint activity that network sensors cannot always observe. Agent deployment, file-integrity monitoring, authentication auditing and AppLocker events provide useful investigation evidence. However, analysts must distinguish normal administrative actions from suspicious behavior and verify that alarms are supported by context rather than relying on severity labels alone.

## 11. Conclusion

Lab 21 demonstrates practical host intrusion detection using AlienVault OSSIM, OSSEC and Windows AppLocker. The supplied guide establishes the intended configuration, event generation, investigation and reporting workflow. The learner reports completing the lab, but original evidence was not provided for independent verification of personal results.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in an authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format these technical notes, findings, explanations and report. AI did not perform the hands-on lab activities. Where personal screenshots, logs or reports were not supplied, observations are identified as manual examples or expected outcomes rather than independently verified learner results. The learner remains responsible for checking accuracy and ensuring the report reflects their actual work and applicable academic integrity requirements.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series, Lab 21: Host Intrusion Detection with OSSIM*, document version 2022-10-10, supplied 87-page PDF manual.
- Previous learner lab reports, used as the structural style reference.

This report paraphrases the supplied training material for learning and portfolio documentation. Do not publish training credentials, OSSEC authentication keys, restricted screenshots or sensitive event data. Perform host changes only in authorized environments.
