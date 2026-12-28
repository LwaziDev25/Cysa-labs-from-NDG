# Lab 17: Incident Response Procedures

**Course:** NDG CySA+ Lab Series  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Practical investigation guide and incident response report  
**Status:** Learner reports performing the lab; individual observations are not independently verified from personal logs or screenshots.

## 1. Executive Summary

This lab demonstrates an incident response workflow following an intentionally weakened SSH account in an isolated training network. The NDG exercise uses Kali and Metasploit to test a weak root password on UbuntuSRV, then examines active connections, logged-in users, login history and authentication logs. The response includes preserving volatile system information, terminating the suspicious session, changing credentials and restricting remote root login.

**Case disposition:** The supplied manual illustrates a successful weak-password SSH login followed by evidence collection and containment. Those are **manual demonstration outcomes**, not independently verified observations from the learner's own session. The learner states that the hands-on lab was performed.

## 2. Scope and Objectives

- Understand the incident response stages of identification, evidence collection, containment, eradication, recovery and lessons learned.
- Demonstrate the risk of weak SSH credentials in an authorized lab.
- Identify established SSH sessions and their remote IP addresses.
- Correlate active connections, user sessions, login history and authentication logs.
- Collect volatile host and network information before disruptive actions.
- Terminate an unauthorized session without stopping the entire SSH service.
- Reset compromised credentials and disable direct SSH root login.
- Validate containment and record limitations of the investigation.

## 3. Lab Environment

| Component | Address | Role |
|---|---|---|
| UbuntuSRV | 172.16.1.10 | Simulated affected SSH server |
| Kali | 203.0.113.2 | Authorized testing workstation |
| pfSense | 203.0.113.1 / 172.16.1.1 / 192.168.0.1 | Lab routing and firewall |
| OSSIM | 172.16.1.2 | Available lab monitoring component; not central to tasks |

**Tools and artifacts:** Metasploit SSH login scanner, SSH client, `ss`/`netstat`, `w`, `last`, `ps`, `/var/log/auth.log`, `date`, `uname`, `hostname`, `ip`, `sha256sum`, `passwd` and `/etc/ssh/sshd_config`.

**Scope:** Authorized NDG training machines only. The weak-password scenario is deliberately created for learning. Lab passwords are not reproduced in this report.

## 4. Incident Response Principles

**Identification:** A successful remote login is not automatically malicious. Compare account, source, time, authorization and policy before declaring a breach.

**Volatile evidence:** Active sessions, processes and network connections can disappear after logout, termination or reboot. Collect them promptly and record the system time and timezone.

**Containment:** Stop an unauthorized session or isolate the affected host while preserving necessary evidence and business continuity.

**Eradication and recovery:** Remove the underlying weakness, rotate affected credentials, validate SSH configuration and confirm that prohibited access no longer works.

**Documentation:** Record exact commands, output, timestamps, evidence locations and any uncertainty. A lab-generated event is not evidence of a real-world compromise.

## 5. Practical Guide and Investigation Methodology

### Phase 1: Establish the controlled weak-credential scenario

1. On the authorized UbuntuSRV training host, the lab temporarily changes the root password to a deliberately weak value using `passwd`.
2. On Kali, the NDG guide uses Metasploit's `auxiliary/scanner/ssh/ssh_login` module with a supplied wordlist against **172.16.1.10:22** and the root account.
3. The exercise demonstrates that a guessed weak password can permit remote SSH access. Record the test's start/end time, source, target and whether the login succeeded.
4. Keep the simulated remote session active only long enough to observe it from the defending host.

**Expected outcome:** The manual illustrates a successful root SSH login from Kali after password guessing. **Evidence status:** The learner's own Metasploit output and SSH session transcript were not supplied. Use this phase only in the isolated authorized lab; do not conduct password guessing against other systems.

### Phase 2: Identify the active connection and logged-in account

On UbuntuSRV, inspect network sessions and user activity:

```bash
ss -tnp
w
who -u
last -i | head -30
```

The original lab also uses `netstat -atu` and `last -i pts/0 | more`; these remain useful if installed and if the relevant session is on `pts/0`. Do not assume the pseudo-terminal number is always the same.

**Review:** Match an established SSH connection with the `root` session and source IP. In the manual's example, **203.0.113.2** is the external lab workstation and **172.16.1.10** is the target. This is a deliberately authorized attack simulation, not an unknown attacker attribution.

**Evidence to retain:** Connection tuple, process ID if visible, username, login time, terminal identifier, host clock and source address.

### Phase 3: Correlate authentication records

Inspect successful and failed SSH events on UbuntuSRV:

```bash
sudo grep -E 'sshd.*(session opened|session closed|Accepted|Failed)' /var/log/auth.log | tail -80
sudo journalctl -u ssh --no-pager -n 80
```

The original guide demonstrates `grep sshd:session /var/log/auth.log`. Check the actual log format because different Linux versions and logging configurations use different strings and locations.

**Interpretation:** A session-open event helps establish an authentication event. A process ID in a historical log must be checked against the **current** process list before containment; PIDs can change or be reused. The guide's example PID **2058** is not a reusable target value.

### Phase 4: Preserve volatile evidence

Before killing a session or rebooting, record the collection time and system state. An illustrative command sequence is:

```bash
{
  printf '%s\n' 'Incident Response Report - Lab 17'
  date -Is
  date -u -Is
  uname -a
  hostname
  ip -brief address
  ss -tunap
  w
  who -u
  ps auxww
  sudo grep -E 'sshd.*(session opened|session closed|Accepted|Failed)' /var/log/auth.log | tail -100
} > IncidentReport.txt 2>&1
sha256sum IncidentReport.txt
```

The NDG manual's original report uses `date`, `uname -a`, `hostname`, `ifconfig -a`, `netstat -atu` and `grep sshd:session`, appended to `IncidentReport.txt`. The version above uses more commonly available modern equivalents and includes additional context.

**Evidence-handling note:** A text report is a useful snapshot but not a full forensic acquisition. Record collector, host, collection time, timezone, original file path and hash. Avoid overwriting evidence and protect the report because it may contain IP addresses, usernames and process details.

### Phase 5: Contain the unauthorized session

1. Identify the specific established SSH session and confirm its associated process:

   ```bash
   ps -eo pid,ppid,user,args | grep '[s]shd'
   ss -tnp | grep ':22'
   ```

2. Confirm the target PID belongs to the **individual unauthorized SSH session**, not the main SSH daemon or another legitimate session.
3. After preserving evidence and obtaining approval where applicable, terminate the session process. Prefer graceful termination first:

   ```bash
   sudo kill -TERM <verified_session_pid>
   ```

4. If graceful termination fails and the session remains active, the lab demonstrates forceful termination with `kill -9`. Use it only against a freshly verified session PID, not the manual's sample number.
5. Verify the remote connection closed and legitimate SSH service availability remains intact.

**Expected outcome:** The manual shows the Kali SSH connection closing and the separate SSH daemon remaining active. **Learner-specific status:** Not independently verified.

### Phase 6: Remove the weakness and validate recovery

1. Rotate the compromised root credential using `passwd` in the authorized lab. Use a unique strong password or approved secret-management process in real environments.
2. Back up `/etc/ssh/sshd_config`, then explicitly configure:

   ```text
   PermitRootLogin no
   ```

3. Validate the SSH configuration before applying it:

   ```bash
   sudo sshd -t
   sudo sshd -T | grep '^permitrootlogin '
   ```

4. Reload or restart the SSH service according to the host's service manager, keeping an authorized administrative recovery path available.
5. From Kali, attempt a permitted **verification test** for root SSH login and confirm it is denied. Also confirm an approved non-root administrative login still works.
6. Record the time of mitigation and results. Revert any deliberately weak lab credentials before ending the exercise.

**Important correction to the training manual:** Simply adding `#` before `PermitRootLogin yes` comments out the line; it does **not** reliably enforce a denial, because the effective default or another configuration file may permit access. Explicitly set `PermitRootLogin no` and verify with `sshd -T`. The manual also mistakenly refers to saving `/etc/rsyslog.conf` while editing `/etc/ssh/sshd_config`; the latter is the relevant SSH configuration file.

## 6. Detailed Analytical Findings

### Finding 01: Weak SSH credentials create a high-impact access risk

**Evidence basis:** NDG's controlled root-password and Metasploit exercise.  
**Analysis:** A guessable password on a remotely accessible privileged account can allow an attacker to obtain administrative access.  
**Security relevance:** Credential compromise and privilege exposure.  
**Recommended validation:** Preserve actual authentication success/failure records and test authorization.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 02: Network sessions and user records can corroborate access

**Evidence basis:** Manual's `netstat`, `w` and `last` examples.  
**Analysis:** An established SSH connection from **203.0.113.2** can be correlated with a root login on UbuntuSRV. Matching source, time and account strengthens the interpretation.  
**Security relevance:** Session attribution within the controlled network.  
**Alternative explanation:** Authorized administrative access or lab testing.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 03: Authentication logs support timeline reconstruction

**Evidence basis:** Manual's `/var/log/auth.log` inspection.  
**Analysis:** Opened and closed SSH session records provide useful timestamps and process identifiers. They should be combined with successful/failed authentication messages and system time context.  
**Security relevance:** Helps establish sequence and scope of access.  
**Limitations:** Log rotation, missing events, timezone differences and PID reuse.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 04: Volatile evidence should be collected before containment

**Evidence basis:** Manual's `IncidentReport.txt` collection procedure.  
**Analysis:** Terminating a session or rebooting can remove live connection and process details. Capturing them first improves incident reconstruction.  
**Security relevance:** Preserves time-sensitive evidence.  
**Recommended validation:** Record collection metadata and hash the resulting report.  
**Learner-specific status:** Method documented; actual learner report not supplied.

### Finding 05: Targeted containment is preferable to indiscriminate service shutdown

**Evidence basis:** Manual's SSH session termination example.  
**Analysis:** Terminating only the identified remote session can stop access while leaving the SSH service available for authorized administration. Incorrect PID selection could interrupt legitimate operations.  
**Security relevance:** Reduces incident impact while preserving availability.  
**Recommended validation:** Check process ancestry and connection state before and after termination.  
**Learner-specific status:** Manual example; not independently verified.

### Finding 06: Password rotation alone is insufficient without SSH hardening

**Evidence basis:** Manual's password reset and SSH configuration tasks.  
**Analysis:** Rotating a weak password reduces immediate credential risk, but disabling direct root SSH access and validating the effective configuration addresses the broader exposure.  
**Security relevance:** Defense in depth and recurrence prevention.  
**Recommended validation:** Confirm `permitrootlogin no` and test denied root access plus permitted non-root access.  
**Learner-specific status:** Expected mitigation, not independently verified.

## 7. Evidence Matrix

| ID | Evidence | Current availability | Purpose |
|---|---|---|---|
| E01 | Metasploit SSH scanner output | Example in manual; personal output not supplied | Credential-guessing test result |
| E02 | Kali SSH session | Example in manual; personal transcript not supplied | Remote login confirmation |
| E03 | Active network connections | Example in manual; personal output not supplied | Session source/destination |
| E04 | `w` and `last` output | Example in manual; personal output not supplied | Logged-in account and history |
| E05 | SSH authentication records | Example in manual; personal logs not supplied | Event timeline and session details |
| E06 | `IncidentReport.txt` | Collection procedure in manual; personal file not supplied | Volatile-state snapshot |
| E07 | Process termination and disconnect | Example in manual; personal output not supplied | Containment verification |
| E08 | SSH configuration and denied root login | Example in manual; personal output not supplied | Mitigation verification |

## 8. Outcomes and Assessment

**Intended outcomes:** Recognize weak-password SSH exposure; investigate active sessions; collect volatile host information; correlate authentication evidence; contain an unauthorized login; and harden SSH access.

**Manual's demonstration outcome:** A weak root password is discovered in the controlled exercise, a root SSH session from Kali is observed, incident details are recorded, the session is terminated and subsequent root SSH access is denied after mitigation.

**Learner completion statement:** The learner reports performing the practical exercises. No original terminal output, `IncidentReport.txt`, authentication logs or screenshots were provided with this request, so the learner's exact session times, PID, commands and final verification results cannot be independently confirmed.

## 9. Risks and Recommendations

- **Privileged account exposure:** Set `PermitRootLogin no` and use named non-root accounts with `sudo` for authorized administration.
- **Weak credentials:** Enforce strong unique credentials, prefer SSH keys and use MFA or an access gateway where supported.
- **Brute-force monitoring:** Alert on repeated SSH authentication failures, successful privileged logins and unusual source IPs; correlate with firewall logs.
- **Containment safety:** Confirm the session PID and preserve evidence before termination; avoid accidentally killing the SSH daemon.
- **Evidence integrity:** Record host time, timezone, collector, original log paths and hashes. Keep copies access-controlled.
- **Recovery validation:** Check `sshd -t`, inspect effective settings with `sshd -T`, and test both denied root login and successful authorized access.
- **Post-incident review:** Determine why privileged password login was permitted and update the SSH baseline and incident response playbook.

## 10. Lessons Learned

Incident response requires more than identifying a suspicious connection. Analysts must establish whether access was authorized, preserve volatile evidence, correlate multiple records, contain the correct session and verify that the underlying weakness is removed. A good response also distinguishes the expected lab demonstration from independently observed evidence.

## 11. Conclusion

Lab 17 demonstrates a practical incident response sequence for a deliberately weakened SSH service. The supplied manual supports the expected sequence of simulated access, investigation, containment and mitigation. The learner reports completing the hands-on lab, but original evidence was not provided for independent verification of individual outcomes.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in an authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format these technical notes, investigation findings, explanations and report. AI did not perform the hands-on lab activities. Where the learner's own screenshots, logs or command output were not supplied, observations are identified as manual examples or expected outcomes rather than independently verified personal findings. The learner remains responsible for checking the report against their actual work and applicable academic integrity requirements.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series, Lab 17: Incident Response Procedures*, document version 2022-10-10, supplied 20-page manual.
- Prior Lab 14 and Lab 15 learner reports, used as the structural style for this document.

This report paraphrases the supplied training material for learning and portfolio documentation. Do not publish training passwords, sensitive authentication logs, real credentials or restricted course screenshots without permission.
