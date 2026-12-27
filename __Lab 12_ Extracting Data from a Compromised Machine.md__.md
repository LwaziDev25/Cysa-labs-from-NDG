# Lab 12: Extracting Data from a Compromised Machine

**Course:** NDG CompTIA CySA+  
**Lab environment:** Kali, pfSense, WinOS (visible in the NDG workspace)  
**Author:** LwaziDev25  
**Report type:** Beginner-friendly defensive investigation and learning report  
**Evidence status:** The lab manual describes expected demonstrations; actual console outputs and screenshots have not been provided. Findings below are **scenario-based**, not verified observations from my session.

> **Purpose:** Understand how a Remote Access Trojan (RAT) compromises a host, what evidence it leaves, how to investigate suspicious connections, and how to contain an incident. This report intentionally focuses on detection and defence rather than instructions for creating, deploying, or operating malware or extracting private data.

## 1. Executive Summary

This lab explores a simulated compromise involving a Windows machine and a Remote Access Trojan (RAT). A RAT is malicious software that can give another party remote access to a computer without the owner's permission. The lab scenario illustrates how a harmful program may appear to be a legitimate application, why endpoint protection matters, and how analysts can use network connections and process information to identify suspicious activity.

The central security lesson is that **a trusted-looking filename does not guarantee a safe program**. A compromised program may initiate outbound communication to an external host. Analysts should connect that network activity to the responsible process, investigate any unexpected behaviour, and take steps to contain the affected endpoint.

**Case conclusion:** The training material describes a compromise and defensive response, but I cannot verify that these events occurred in my own session without my console results. The findings are therefore reported as **expected scenario behaviour**, not completed hands-on results.

## 2. Learning Objectives

By studying this lab, I aim to:

1. Explain what a RAT is and why it is dangerous.
2. Recognise the risks of installing software from an untrusted source.
3. Understand the role of antivirus and endpoint detection tools.
4. Identify suspicious outbound network connections.
5. Relate a network connection to a process identifier (PID).
6. Understand why process migration complicates an investigation.
7. Describe safe containment, evidence preservation, and recovery.
8. Document findings clearly for an incident-response report.

## 3. Lab Environment

| Machine | Role in the scenario | What I should learn |
|---|---|---|
| Kali | Simulated adversary-side workstation | Understand what defender-visible activity may originate outside the Windows host. |
| WinOS | Windows endpoint in the scenario | Investigate security alerts, processes, and outbound connections. |
| pfSense | Network firewall | Understand how network controls and logging can support detection. |

**Important:** Only these three machines are visible in the current lab workspace. Do not include passwords or private lab credentials in a public repository.

## 4. Beginner's Guide: Important Terms

| Term | Simple explanation |
|---|---|
| Malware | Software designed to perform harmful or unauthorised actions. |
| RAT | Remote Access Trojan: malware that enables remote control of a computer. |
| Payload | The part of malicious software that performs an action after execution. |
| Reverse connection | A connection initiated by the affected device towards another system. |
| Process | A program or service currently running on a computer. |
| PID | Process Identifier: a number Windows assigns to a running process. |
| Process migration | Malicious activity moving into another process, making attribution more difficult. |
| IOC | Indicator of Compromise: a clue that may point to malicious activity. |
| Quarantine | Isolation of a suspicious file so it cannot operate normally. |
| Containment | Actions taken to limit the spread or impact of an incident. |

### A simple example

Imagine receiving a program that looks like a normal utility. The file name and icon seem trustworthy, but its contents have been altered. If it runs, it might try to contact a remote system. An analyst might notice a security alert or an unusual outbound connection. The investigation is about **confirming what happened**, not assuming every unfamiliar connection is malicious.

## 5. Scenario Overview

The training scenario has five broad phases:

1. **Malicious software preparation:** A legitimate-looking program is altered in the simulated environment.
2. **Remote connection preparation:** The scenario establishes a way for the compromised host to communicate externally.
3. **Execution and security response:** The Windows endpoint encounters the suspicious file; endpoint protection is part of the demonstration.
4. **Impact demonstration:** The scenario illustrates why remote access and data exposure are serious security risks.
5. **Defensive investigation:** The analyst examines network/process evidence and attempts to stop unauthorised access.

These phases describe the learning scenario at a high level. They are not instructions to create malware or gain access to another machine.

## 6. Defensive Investigation: Steps I Can Follow

### Step 1: Establish the baseline

**Goal:** Know what normal activity looks like before investigating suspicious events.

- Identify the Windows host and the applications that are expected to run.
- Note the time and timezone of the investigation.
- Check whether endpoint protection reports any detections.
- Record the current status of the machine without changing settings.

**Why this matters:** Without a baseline, it is easy to mistake legitimate software traffic for an attack.

**Record in my notes:** Host name, time, security status, and any alert title or detection identifier.

### Step 2: Review security alerts

**Goal:** Determine whether the endpoint security tool identified suspicious software.

1. On the Windows lab machine, open **Windows Security**.
2. Review **Virus & threat protection** and its **Protection history**, if available.
3. Record the detection name, action taken, and timestamp.
4. Do not restore or allow a quarantined suspicious file merely to test it.

**How to interpret the result:**

- **Quarantined:** The security tool has isolated a detected item. This is evidence of a detection, not proof that every threat is removed.
- **No alert:** This does not establish that the host is clean. Some threats are not detected by a single tool.
- **Protection disabled:** This increases exposure and should be treated as a significant defensive gap.

### Step 3: Inspect network connections

**Goal:** Look for connections that need further investigation.

On the Windows machine, open PowerShell and use this **read-only** command:

```powershell
netstat -ano
```

**What the columns mean:**

- **Proto:** The protocol, such as TCP.
- **Local Address:** The address and port on the Windows machine.
- **Foreign Address:** The remote endpoint.
- **State:** For TCP, a connection status such as ESTABLISHED or LISTENING.
- **PID:** The process identifier associated with the connection.

**What to look for:** An unexpected established outbound connection, especially if it appears alongside a security alert or unfamiliar process. A connection alone is **not** proof of compromise.

**Evidence to capture:** A redacted screenshot showing the relevant connection, timestamp, and PID.

### Step 4: Identify the process behind a PID

**Goal:** Understand which process is associated with the connection.

If a connection shows a PID, substitute that number into this read-only PowerShell command:

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the actual number shown by `netstat`. If the process has exited, the command may return no result. Do not assume this means the activity was harmless or malicious.

**Questions to answer:**

1. Is the process name expected on this host?
2. Is the process linked to a legitimate application?
3. Did the suspicious connection begin near the time of an alert?
4. Does the process still exist?
5. Is there supporting evidence in another log or tool?

### Step 5: Compare with a connection viewer

**Goal:** Cross-check the network observation.

If the authorised lab provides **TCPView**, use it to examine current connections and their process associations. Compare its results with `netstat`. A connection that changes or disappears during inspection may require repeated observations or additional logs; it is not automatically malicious.

**Record:** Remote endpoint, connection state, process name, PID, and any change over time.

### Step 6: Decide on containment

**Goal:** Limit harm while preserving evidence.

In a real incident, follow the organisation's incident-response plan. Typical priorities are to notify the appropriate security team, preserve relevant logs and artefacts, isolate the affected endpoint when authorised, and verify that suspicious communication has stopped. Avoid terminating critical Windows processes based only on a PID: doing so can interrupt the desktop or other essential functions and destroy useful evidence.

### Step 7: Verify and document

**Goal:** Confirm whether the response addressed the suspicious activity.

- Check whether the suspicious connection remains present.
- Review new security alerts and relevant process changes.
- Document exactly what was observed and what actions were authorised.
- Record any uncertainty or need for further investigation.

## 7. Detailed Findings and Security Analysis

The following findings explain what the **lab scenario is intended to demonstrate**. They should not be presented on GitHub as events personally verified until I have my own evidence.

### Finding 01: A trusted-looking application can contain malicious code

**Scenario observation:** The training scenario uses a program that appears to be a legitimate utility but has been modified to include malicious functionality.

**Detailed analysis:** A familiar application name, icon, or interface can create false confidence. Users may focus on whether the software looks genuine rather than verifying where it came from. This is why software provenance matters: an application should be obtained through a trusted source and checked using organisational controls. A file that is downloaded from an unexpected site may not match the genuine vendor release.

**Security impact:** If a malicious program executes, the host may become exposed to unauthorised access and data compromise.

**Evidence an analyst should collect:** Source of the file, original filename, file hash where permitted, detection details, execution timestamp, and associated network events.

**Alternative explanations:** A file might be incorrectly labelled, modified by a legitimate installer, or falsely flagged. The analyst must verify the context.

**Severity:** Potentially high if unauthorised execution and remote control are confirmed; **not rated for my session**.

**Recommendation:** Use trusted software sources, application controls, endpoint protection, and user awareness training.

### Finding 02: Endpoint protection can interrupt a suspicious file before execution

**Scenario observation:** The lab manual describes an antivirus detection and quarantine event involving the suspicious file.

**Detailed analysis:** Quarantine is a preventive action that can stop a known suspicious file from being used normally. However, detection effectiveness depends on security settings, signatures, behavioural analysis, and other factors. A successful quarantine is positive evidence that a control acted, but it does not prove that no other malicious activity exists.

**Security impact:** Reduced risk when malicious software is detected early; increased exposure if protection is weakened or disabled.

**Evidence to collect:** Alert name, detection time, protection state, quarantine status, and any subsequent related alerts.

**Alternative explanations:** False positives are possible, so the alert should be interpreted with additional context.

**Recommendation:** Keep protection enabled, review detections, and investigate rather than bypassing security controls.

### Finding 03: Unusual outbound connections can indicate remote access

**Scenario observation:** The manual describes a connection from the Windows host to the simulated adversary-side machine.

**Detailed analysis:** Many legitimate applications create outbound connections, so direction alone does not identify an attack. A more meaningful indicator is a connection that is unexpected for the host, associated with suspicious execution, and supported by endpoint alerts or other logs. The analyst should examine the remote address, port, connection state, PID, and time of activity. If the process responsible changes or terminates, a snapshot may be incomplete.

**Security impact:** If confirmed as unauthorised, an external connection may provide a channel for remote control or information exposure.

**Evidence to collect:** `netstat -ano` output, process information, timestamp, endpoint alerts, and permitted firewall logs.

**Alternative explanations:** Browser activity, software updates, remote administration tools, and background services.

**Recommendation:** Correlate network and host evidence; investigate unexpected destinations and apply authorised containment.

### Finding 04: Process migration complicates investigation

**Scenario observation:** The training scenario discusses malicious activity moving into another running process.

**Detailed analysis:** A security analyst cannot assume that the original suspicious executable will remain visible for the entire incident. Activity may be associated with a different process later in the timeline, and the original PID may no longer exist. This is why investigators should document the sequence of events and corroborate process information using multiple sources. It is also why blindly ending a process is risky: a legitimate Windows process may be essential to the user's session.

**Security impact:** Investigation may take longer, and a simplistic search for the original filename can miss ongoing suspicious behaviour.

**Evidence to collect:** Initial process details, later process associations, connection history, and security telemetry where available.

**Alternative explanations:** Ordinary process exit, PID reuse, and normal application behaviour can also produce changing observations.

**Recommendation:** Use layered monitoring and follow approved incident-response procedures rather than relying on one process name.

### Finding 05: Remote access creates serious confidentiality and privacy risks

**Scenario observation:** The manual discusses capabilities that could expose information from an affected computer.

**Detailed analysis:** Once an attacker has unauthorised remote access, the consequences can extend beyond the initial infected file. Sensitive information, user activity, and system configuration may be at risk. An analyst should assess potential exposure through logs and authorised evidence collection rather than attempting to reproduce invasive data collection against real users.

**Security impact:** Possible loss of confidentiality, integrity, and user privacy if unauthorised access is confirmed.

**Evidence to collect:** Confirmed access times, approved audit logs, relevant file-access records, and security alerts.

**Recommendation:** Restrict access privileges, segment networks, monitor endpoints, and use a formal incident-response process.

### Finding 06: Closing one connection is not the same as complete remediation

**Scenario observation:** The training scenario concludes with stopping suspicious remote access.

**Detailed analysis:** A connection may end while other malicious artefacts or persistence mechanisms remain. Analysts should not equate a disappeared socket with a fully restored system. Effective response includes evidence preservation, containment, investigation of root cause, eradication where authorised, recovery, and monitoring for recurrence.

**Security impact:** Prematurely closing an incident can allow continuing or repeated compromise.

**Evidence to collect:** Before-and-after network observations, endpoint status, investigation notes, and recovery verification.

**Recommendation:** Follow a documented recovery checklist and record what was verified, not just what was attempted.

## 8. Evidence Register

| ID | Evidence | What it would establish | Status |
|---|---|---|---|
| E01 | Windows Security alert | Whether a suspicious file was detected | Not supplied |
| E02 | File provenance / hash | Which file was investigated | Not supplied |
| E03 | Network connection screenshot | Remote endpoint, state, and PID | Not supplied |
| E04 | Process inspection | Process associated with a PID | Not supplied |
| E05 | TCPView observation | Independent connection view | Not supplied |
| E06 | Containment verification | Whether suspicious communication stopped | Not supplied |

## 9. Findings Summary

| Finding | Why it matters | Verification status |
|---|---|---|
| Modified trusted-looking software | Software appearance is not proof of safety | Scenario described; not independently verified |
| Antivirus detection | Endpoint protection can interrupt malicious execution | Scenario described; not independently verified |
| Outbound remote connection | Could indicate unauthorised remote access | Scenario described; not independently verified |
| Process migration | Complicates process-based investigation | Scenario described; not independently verified |
| Information exposure | Remote access can threaten confidentiality | Risk explained; no personal data exposure verified |
| Connection closure | Containment must be followed by verification | Scenario described; not independently verified |

## 10. Beginner Troubleshooting

**Q: What if `netstat -ano` shows many connections?**  
A: That is normal. Focus on the connection relevant to the investigation and compare its timing and process with other evidence.

**Q: What if I cannot find the PID?**  
A: The process may have exited. Record the missing result and check available historical logs or another authorised monitoring tool.

**Q: Does ESTABLISHED mean the connection is malicious?**  
A: No. It means a TCP connection is established. You still need context.

**Q: What if antivirus quarantines the file?**  
A: Record the alert and quarantine action. Do not restore the suspicious file just to see what happens.

**Q: Why should I avoid killing an unfamiliar process immediately?**  
A: It could be a legitimate or critical Windows process. Preserve evidence and follow an approved containment procedure.

## 11. Lessons Learned

1. **Prevention matters:** Trusted software sources and active endpoint protection reduce risk.
2. **One clue is not enough:** An IP address, process name, or alert must be interpreted in context.
3. **Evidence matters:** A good analyst records timestamps, PIDs, sources, and supporting observations.
4. **Processes can change:** A disappearing PID does not automatically resolve an incident.
5. **Containment is only one stage:** Verification and recovery are needed before closing an incident.
6. **Ethics matter:** Security training should remain within authorised systems and protect user privacy.

## 12. Conclusion

Lab 12 demonstrates how a seemingly ordinary application can become a security threat when it contains malicious functionality. The defensive value of the exercise lies in understanding endpoint alerts, suspicious outbound connections, process identification, and the limitations of simple containment. For a beginner SOC analyst, the most important habit is to move from **observation → evidence → analysis → conclusion**, rather than jumping from a suspicious-looking event to a claim of compromise.

**My verified outcome:** Pending my own lab screenshots and recorded results. This report does not claim that I successfully executed a RAT, accessed private information, or completed containment.

## 13. Evidence and Screenshot Checklist

- [ ] Endpoint security status before investigation
- [ ] Relevant detection or quarantine alert (if present)
- [ ] `netstat -ano` output with relevant connection highlighted
- [ ] Process name and PID from read-only inspection
- [ ] TCPView observation, if available
- [ ] Post-response verification
- [ ] My own notes on what I learned

Store screenshots in a `screenshots/` folder and remove passwords, private information, and restricted training material before publishing.

## Sources and Attribution

- NDG CySA+ Lab 12, *Extracting Data from a Compromised Machine*, training manual displayed in the user's authorised NDG workspace. Used to understand the scenario and its defensive learning objectives; this report is an original explanation and does not reproduce operational malware instructions.
- The NDG lab workspace displayed Kali, pfSense, and WinOS.

**Disclaimer:** This report is for authorised cybersecurity learning and defensive incident analysis. The scenario descriptions are not verified personal investigation results.
