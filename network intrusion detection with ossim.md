# network intrusion detection with ossim

**Course:** NDG CySA+ Lab Series  
**Lab:** 20 - Network Intrusion Detection with OSSIM  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Practical guide and cybersecurity investigation report  
**Status:** Learner reports performing the practical exercises; personal evidence was not supplied for independent verification.

## 1. Executive Summary

This lab explores network intrusion detection and security event correlation using AlienVault OSSIM. The exercises involve creating a real-time Network Intrusion Detection System (NIDS) dashboard, generating authorized Nmap scan traffic, investigating the resulting events, examining Suricata-backed correlation directives for SSH authentication attacks, reviewing alarms, and producing an alarms report.

**Assessment:** The NDG manual demonstrates detection of Nmap activity and correlation of repeated SSH authentication attempts into an alarm. These are **manual example outcomes**, not independently verified observations from the learner's own lab session.

## 2. Scope and Objectives

- Access and navigate the AlienVault OSSIM management interface.
- Build a custom dashboard for real-time NIDS events.
- Generate controlled network activity and inspect associated alerts.
- Filter SIEM events by event name, destination and time range.
- Examine event metadata, packet details, sensor source and detection signatures.
- Understand how correlation directives combine related events.
- Investigate an SSH authentication attack simulation and its alarm.
- Generate and preserve an alarms report for further analysis.

## 3. Lab Environment

| Component | Lab IP address | Purpose |
|---|---|---|
| AlienVault OSSIM | 172.16.1.2 | NIDS, SIEM, correlation and reporting appliance |
| UbuntuSRV | 172.16.1.10 | Authorized scan and SSH-test target |
| Kali | 203.0.113.2 | Authorized testing workstation |
| MintOS | 192.168.0.60 | Browser access to OSSIM console |
| pfSense | 203.0.113.1 / 172.16.1.1 / 192.168.0.1 | Network routing and segmentation |

**Tools:** AlienVault OSSIM, AlienVault NIDS/Suricata signatures, Nmap, Metasploit SSH login scanner, Firefox and OSSIM report generation. Lab credentials are intentionally omitted.

**Scope:** Authorized isolated NETLAB+ environment only. Scanning and password tests must not be performed on unapproved hosts.

## 4. Technical Background

**NIDS:** A network intrusion detection system monitors network traffic for suspicious signatures or behavior and creates events for analyst review. Detection does not automatically mean prevention.

**SIEM:** Security Information and Event Management collects and organizes events from multiple sources, supports searching and correlation, and helps analysts investigate activity across systems.

**Correlation directive:** A directive defines a sequence or pattern of events that may be more significant together than individually. Repeated SSH authentication failures, for example, may be correlated into a brute-force alarm.

**Risk and confidence:** A severity or risk label is a prioritization aid, not proof of compromise. Source addresses, timestamps, sensor details, asset values and rule reliability must be interpreted together.

## 5. Practical Guide and Investigation Methodology

### Phase 1: Access the OSSIM console

1. On MintOS, open Firefox and navigate to the lab OSSIM appliance at `https://172.16.1.2`.
2. Authenticate using the authorized lab account.
3. The manual depicts a browser certificate warning. In a controlled lab, verify that the address and certificate belong to the expected appliance before proceeding. Do not routinely bypass certificate warnings in production.
4. Review the primary OSSIM areas: **Dashboards**, **Analysis**, **Environment**, **Reports** and **Configuration**.

**Expected outcome:** The OSSIM dashboard displays security events and monitoring information. Retain a permitted screenshot showing the console and relevant date.

### Phase 2: Create a custom NIDS dashboard

1. Open **Dashboards > Overview** and select edit mode.
2. Add a new tab named **NIDS Events** with **1 column**.
3. Add a widget and choose **Real Time**.
4. Retain the lab's default real-time configuration and appearance settings, then save the widget.
5. Return to view mode and confirm the new tab displays incoming events.

**Expected outcome:** A custom real-time security event view is available for monitoring. **Evidence to preserve:** Dashboard tab and widget configuration.

### Phase 3: Generate and inspect scan-related events

1. On Kali, run the authorized Nmap exercise against UbuntuSRV:

   ```bash
   nmap -A 172.16.1.10
   ```

2. Return to the NIDS dashboard and observe whether new events appear.
3. Navigate to **Analysis > Security Events (SIEM)**.
4. Search **Event Name** for `ET SCAN Nmap` and review grouped and individual events.
5. Open an event and record its timestamp, source/destination, sensor, rule, raw log, payload and risk indicators.

**Expected outcome:** The manual illustrates an event named **ET SCAN Nmap Scripting Engine User-Agent Detected**, with Kali as the source and UbuntuSRV as the destination. The example references signature **SID 2009358**. This is a manual example, not verified personal output.

**Interpretation:** Nmap-related traffic is a reconnaissance indicator, but in this exercise the scan is authorized. A detection event does not establish malicious intent.

### Phase 4: Examine correlation directives

1. Open **Configuration > Threat Intelligence > Directives**.
2. Expand **AlienVault BruteForce**.
3. Inspect the **AV-FREE-FEED Bruteforce attack, SSH authentication attack against DST_IP** directive.
4. Review its nested event conditions, occurrence counts, timeouts, reliability values and data source.
5. In the manual's example, the directive contains five nested rules for failed SSH authentication attempts and references Suricata-related event types **2001219** and **2006435**.
6. Search the AlienVault NIDS event-type catalog for those identifiers and record their descriptions.

**Expected outcome:** The analyst can connect individual NIDS signatures with a higher-level SSH authentication attack directive. Exact event-type availability depends on the installed rules and appliance configuration.

### Phase 5: Observe a controlled SSH authentication test

1. On Kali, use only the lab-provided, authorized SSH testing workflow against `172.16.1.10`.
2. The NDG exercise uses the Metasploit SSH login scanner and a supplied training wordlist to generate repeated authentication attempts. Keep the test limited to the isolated lab and stop when sufficient evidence is collected.
3. In OSSIM, open **Analysis > Security Events (SIEM)** and filter for `SSH`, destination `172.16.1.10`, and the relevant time window, such as **Last Hour**.
4. Examine individual SSH events and any resulting **Bruteforce Authentication - SSH** alarm.
5. Record the source, destination, timestamps, event count, correlation level, directive and assigned risk.
6. Stop the authorized test and confirm it is no longer generating events.

**Expected outcome:** The manual depicts a correlated SSH brute-force alarm involving Kali and UbuntuSRV. Its displayed counts and durations are examples, not independently verified learner results.

### Phase 6: Understand the risk calculation

The manual provides an example formula:

`Risk = int((Destination Asset Value × Priority × Reliability) / 25)`

For the displayed example, asset value **2**, priority **4**, and reliability **4** produce `int(32 / 25) = 1`.

**Interpretation:** This is the manual's OSSIM risk calculation example, not a general industry severity formula. The assigned risk depends on configured asset values and correlation parameters; it does not by itself establish that a host was compromised.

### Phase 7: Generate and preserve an alarms report

1. Open **Reports > Overview** in OSSIM.
2. Locate the **Alarms Report** and select the relevant report sections and a date range covering the lab test.
3. Generate the report as a PDF and save it to the authorized training workstation.
4. Open the report and check that the intended alarm entries, dates and source/destination information are present.
5. Store the report securely and sanitize sensitive data before any portfolio publication.

**Expected outcome:** The manual demonstrates an exported alarms report. The learner's personal PDF report was not attached.

## 6. Detailed Analytical Findings

### Finding 01: Custom dashboards improve security event visibility

**Basis:** Manual's NIDS Events tab and real-time widget exercise.  
**Analysis:** A focused view helps analysts notice new events without repeatedly navigating the full SIEM interface.  
**Security relevance:** Monitoring efficiency and situational awareness.  
**Validation:** Confirm widget refresh and event timestamps.  
**Learner-specific status:** Not independently verified.

### Finding 02: Nmap activity can be recognized through network signatures

**Basis:** Manual's Nmap scan and NIDS event example.  
**Analysis:** The signature detects recognizable characteristics of scan traffic, including an Nmap scripting-engine user-agent in the example.  
**Security relevance:** Reconnaissance detection.  
**Alternative explanation:** Authorized vulnerability scanning or training.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 03: Event details support more defensible investigations

**Basis:** OSSIM SIEM event detail views in the manual.  
**Analysis:** Source/destination information, timestamps, raw logs, payload and rule text help analysts validate why an event fired.  
**Security relevance:** Alert triage and evidence correlation.  
**Validation:** Preserve event IDs and correlate with host or firewall records.  
**Learner-specific status:** Not independently verified.

### Finding 04: Correlation directives identify repeated patterns

**Basis:** AlienVault BruteForce directive with nested SSH authentication conditions.  
**Analysis:** Multiple failed authentication events can be grouped into a more meaningful alarm. Correlation improves context but does not prove successful account access.  
**Security relevance:** Credential-attack detection.  
**Validation:** Compare directive thresholds with actual authentication logs and timestamps.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 05: Risk scores require contextual interpretation

**Basis:** Manual's asset-value, priority and reliability calculation.  
**Analysis:** The example produces a risk value of 1, but a numeric label is a prioritization mechanism influenced by configuration.  
**Security relevance:** Incident prioritization.  
**Validation:** Confirm the asset value and directive parameters used in the learner's environment.  
**Learner-specific status:** Example calculation, not a measured learner result.

### Finding 06: Reports provide an investigation handoff artifact

**Basis:** Manual's alarms report generation task.  
**Analysis:** A saved report helps communicate event summaries and preserve a point-in-time view for review. It should be supported by original event records where possible.  
**Security relevance:** Documentation and incident response communication.  
**Validation:** Verify report date range, entries and integrity.  
**Learner-specific status:** Not independently verified.

## 7. Evidence Matrix

| ID | Evidence item | Availability | What it supports |
|---|---|---|---|
| E01 | OSSIM dashboard | Manual example; personal screenshot not supplied | Console access and monitoring |
| E02 | Custom NIDS Events widget | Manual example; personal screenshot not supplied | Dashboard configuration |
| E03 | Nmap scan output | Manual example; personal output not supplied | Controlled test activity |
| E04 | Nmap-related SIEM event | Manual example; personal event export not supplied | Signature detection |
| E05 | SSH correlation directive | Manual example; personal configuration not supplied | Correlation logic |
| E06 | SSH authentication event and alarm | Manual example; personal logs not supplied | Repeated-attempt detection |
| E07 | Risk score parameters | Manual example; personal values not supplied | Risk calculation |
| E08 | Alarms PDF report | Demonstrated in manual; personal report not supplied | Investigation reporting |

## 8. Outcomes and Assessment

**Intended outcomes:** Build a NIDS monitoring view, identify scan signatures, investigate SIEM events, interpret SSH brute-force correlation directives, review alarms and produce a report.

**Documented demonstration outcomes:** The NDG manual illustrates Nmap-related events, SSH authentication correlation and an alarms report. The example risk calculation produces a value of **1** using the stated inputs. These results are not confirmed as the learner's personal observations.

**Learner completion statement:** The learner reports performing the practical lab exercises. No personal Nmap output, OSSIM event export, screenshots or generated report were provided, so exact event counts, dates and alert outcomes remain unverified.

## 9. Risks and Recommendations

- **Detection coverage:** Confirm OSSIM sensors receive traffic from relevant network segments and that rules are current.
- **False positives:** Correlate NIDS alerts with authorized scan schedules, host logs and firewall records before escalation.
- **SSH protection:** Restrict SSH exposure, disable direct root login where appropriate, and use strong authentication and rate-limiting controls.
- **Correlation tuning:** Review directive occurrence thresholds, time windows, asset values and reliability settings to reduce alert noise.
- **Evidence integrity:** Preserve raw events, source timestamps, event identifiers and exported reports; document timezone differences.
- **Report confidentiality:** Sanitize source addresses, usernames and sensitive event data before public portfolio publication.
- **Safe testing:** Limit scanning and authentication simulations to authorized lab targets and stop test traffic promptly.

## 10. Lessons Learned

A NIDS event is the beginning of an investigation, not its conclusion. OSSIM helps analysts combine packet-based signatures with SIEM search, correlation directives, risk scoring and reporting. Reliable analysis requires verifying event context, distinguishing authorized testing from hostile activity, and preserving evidence that supports the final conclusion.

## 11. Conclusion

Lab 20 demonstrates network intrusion detection and security event correlation using AlienVault OSSIM. The supplied guide supports the expected monitoring, scan detection, SSH correlation and reporting workflow. The learner reports completing the lab, but individual outcomes cannot be independently confirmed without original lab evidence.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in an authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format these technical notes, findings, explanations and report. AI did not perform the hands-on lab activities. Where personal screenshots, logs or reports were not supplied, observations are identified as manual examples or expected outcomes rather than independently verified learner results. The learner remains responsible for checking accuracy and ensuring the report reflects their actual work and applicable academic integrity requirements.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series, Lab 20: Network Intrusion Detection with OSSIM*, document version 2022-10-10, supplied 31-page PDF manual.
- Previous learner lab reports, used as the structural style reference.

This report paraphrases the supplied training material for learning and portfolio documentation. Do not publish training credentials, restricted screenshots or sensitive event data. Conduct scanning and authentication tests only in authorized environments.
