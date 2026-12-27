# Lab 07: Host Hardening

**Cybersecurity learning portfolio | CompTIA CySA+ concepts**

> **Evidence status:** This document analyses the NDG lab guide. Results are *guide-described expected outcomes*, not independently verified changes on my machines. Add personal screenshots and command output before claiming completion.

## Overview
Host hardening reduces unnecessary exposure by strengthening account policies, controlling network access, applying updates and configuring anti-malware protection. The lab covers Windows Server and Ubuntu hosts.

## Objectives
- Review and modify local Windows password policies.
- Configure a login acceptable-use notice.
- Understand Windows network profiles and firewall rules.
- Identify listening services and reduce unnecessary open ports.
- Check, install and verify a Windows update.
- Configure Microsoft Defender scanning policies.

## Tools and technologies
Windows Local Group Policy Editor (`gpedit.msc`), Windows Defender Firewall with Advanced Security, Nmap, Linux `netstat` and `kill`, Windows PowerShell `Get-HotFix`, Windows Defender Antivirus, Windows Server 2019, Linux Mint and Ubuntu Server.

## Investigation 1: Windows account and login policies

### F01: Maximum password age configured
The guide changes the maximum password age from **42 to 90 days** in Local Group Policy. This is a lab configuration, not a universal security recommendation. Real organisations should select password policies based on current guidance and risk.

### F02: Password complexity enabled
The lab enables **Password must meet complexity requirements**. This enforces the Windows complexity rules described in the guide. Password length, compromised-password screening and multifactor authentication also deserve consideration in a production environment.

### F03: Acceptable-use login notice configured
The lab configures an interactive logon title and notice explaining authorised use and potential monitoring. The guide demonstrates that the notice appears after a restart. This is a policy communication measure, not an access-control substitute.

## Investigation 2: Network exposure and unused ports

### F04: Windows network profile changed
The lab changes a Windows host from **Public** to **Private** and enables discovery and sharing for a trusted lab network. **Security trade-off:** Private network discovery can increase visibility and exposure. It should only be enabled where necessary and trusted.

### F05: Windows TCP 135 and 139 blocked
The guide first identifies TCP **135** and **139** as open on the Windows host. It then creates an inbound firewall rule blocking both ports and reports that they are no longer open in the subsequent Nmap scan.

### F06: Firewall rule disabled and exposure restored
After disabling the blocking rule, the guide reports TCP **135** and **139** as open again. This demonstrates the effect of a firewall policy change. In production, verify service dependencies before blocking ports.

### F07: Ubuntu listening services identified
The Ubuntu server is reported as having TCP **22 (SSH)**, **80 (HTTP)** and **443 (HTTPS)** open. The guide uses `netstat` to associate a listening port with the Apache web-server process.

### F08: Stopping a service changes port exposure
The guide terminates the Apache process and reports that TCP **80** and **443** are no longer open; browser access to HTTPS also fails. **Operational caution:** Terminating processes can disrupt legitimate services. In production, use approved service-management procedures and change control.

## Investigation 3: Windows patch management

### F09: Missing update identified
The guide checks for **KB5012170** with PowerShell and initially reports that it is not installed.

### F10: Update installed and verified
The guide installs the pre-downloaded update, restarts the host and checks again using `Get-HotFix`, reporting successful installation. **Documentation discrepancy:** The section introduction also mentions **KB5012647**, whereas the actual check and installation steps use **KB5012170**. These identifiers must not be treated as interchangeable; verify the intended update and system applicability before any real deployment.

## Investigation 4: Microsoft Defender configuration

### F11: Download and attachment scanning enabled
The guide enables scanning of downloaded files and attachments through Defender policy.

### F12: Definition update check enabled
The lab enables checking for current malware definitions before scheduled scans.

### F13: Scheduled full-system scan configured
The guide sets a **full scan every Tuesday at 03:00** using Group Policy. The configured time value is **180 minutes after midnight**. In production, choose a schedule that balances protection with system performance.

## Findings summary

| ID | Area | Guide-described finding | Security implication |
|---|---|---|---|
| F01 | Password policy | Maximum age set to 90 days | Account policy governance |
| F02 | Password policy | Complexity enabled | Password control |
| F03 | Login policy | Acceptable-use notice displayed | User notice and policy awareness |
| F04 | Network profile | Public changed to Private | Discovery and sharing trade-off |
| F05 | Windows firewall | TCP 135/139 blocked | Reduced inbound exposure |
| F06 | Windows firewall | Blocking rule disabled | Exposure returns |
| F07 | Linux services | TCP 22/80/443 initially open | Service inventory |
| F08 | Linux services | Apache stopped; TCP 80/443 unavailable | Reduced exposure with availability impact |
| F09 | Patch management | KB5012170 initially absent | Update status assessment |
| F10 | Patch management | KB5012170 reported installed | Patch verification |
| F11 | Defender | Downloads/attachments scanning enabled | Malware prevention |
| F12 | Defender | Definitions checked before scans | Detection currency |
| F13 | Defender | Weekly full scan scheduled | Periodic endpoint assessment |

## Risks and recommendations
1. **Unnecessary open ports:** Inventory services and restrict inbound access according to business need.
2. **Firewall changes:** Test rules and document their effect on legitimate applications.
3. **Network discovery:** Enable only on trusted networks where sharing is required.
4. **Patching:** Validate the correct update identifier, applicability and installation status.
5. **Endpoint protection:** Monitor Defender health, definition updates and scan results.
6. **Service shutdowns:** Prefer controlled service management to indiscriminate process termination.
7. **Passwords:** Evaluate current organisation policy and modern authentication controls rather than assuming forced periodic changes are always best.

## Evidence checklist for my own lab
- [ ] Before/after screenshots of password policy settings
- [ ] Login notice screenshot (no credentials visible)
- [ ] Before/after Nmap results for Windows TCP 135/139
- [ ] Firewall rule screenshot and state
- [ ] Ubuntu listening-port output and service status
- [ ] Before/after Windows update verification
- [ ] Defender scheduled-scan and definition-update settings
- [ ] Brief notes about unexpected outcomes and remediation

## SOC and security operations relevance
This exercise connects endpoint hardening with attack-surface reduction, vulnerability management, secure configuration, change validation and defence-in-depth. The most important lesson is to **verify both security benefit and operational impact** after each change.

## Conclusion
Lab 07 demonstrates how account policies, network restrictions, service management, updates and endpoint protection contribute to host security. The guide describes successful configuration changes, but these should be confirmed against actual lab evidence before being presented as personally completed work.

## Source acknowledgement
Independent study notes based on *Lab 07: Host Hardening*, NDG CySA+ Lab Series, Network Development Group, document version 2022-10-10, © 2022 Network Development Group, Inc. No original lab screenshots, passwords or full instructional text are reproduced.
