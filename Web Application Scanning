# CySA+ Lab 02: Web Application Scanning

> Learning documentation | Purpose, workflow, evidence and outcomes

Status: Partially completed. The supplied screenshot confirms the UbuntuSRV login and BodgeIt Docker launch command returned a container ID. Firewall configuration, scans, reports and vulnerability validation are not yet evidenced.

## 1. Lab purpose

Practise authorised web application vulnerability assessment: expose a test application through a DMZ firewall, scan for misconfigurations and vulnerabilities, review alerts, and understand why unsafe handling of user input matters.

## 2. Lab environment

UbuntuSRV (172.16.1.10): hosts BodgeIt, an intentionally vulnerable web application, inside Docker on port 8080.

Kali (203.0.113.2): assessment workstation running Nikto and OWASP ZAP.

pfSense: firewall controlling access between network segments.

WinOS: browser workstation used to administer pfSense.

BodgeIt: deliberately insecure training target; use only in this authorised lab.

## 3. Phase 1: Allow web access through pfSense

What is done: On WinOS, sign in to pfSense and configure a TCP port-forward rule for WAN port 8080 to UbuntuSRV 172.16.1.10 port 8080; save and apply changes.

Why: Allows permitted inbound traffic to reach the DMZ web service without opening general access to the internal network.

Evidence to collect: Screenshot of NAT rule and successful browser access.

Status: Not verified from supplied screenshot.

## 4. Phase 2: Start BodgeIt on UbuntuSRV

What is done: Log in as sysadmin and run:

```bash
sudo docker run --detach --rm -p 8080:8080 -i -t psiinon/bodgeit
```

Why: Starts an isolated, intentionally vulnerable web application for controlled testing. The -p mapping publishes container port 8080 on host port 8080; --detach runs it in the background; --rm removes the container when stopped.

Observed: Screenshot shows the command returning a long container ID, consistent with a successful Docker start request.

Verification still needed: sudo docker ps; then browse to http://172.16.1.10:8080/bodgeit/.

## 5. Phase 3: Scan with Nikto

What is done: On Kali, confirm the BodgeIt URL loads; use Nikto against the authorised server and port, then export an HTML report.

Why: Nikto checks for common web-server weaknesses and insecure configurations.

Expected evidence: NiktoReport.html, with individual findings and recommended follow-up.

Status: Not verified. No scan results were provided.

## 6. Phase 4: Scan with OWASP ZAP

What is done: Launch ZAP using zaproxy, select Quick Start > Automated Scan, enter http://172.16.1.10:8080/bodgeit and review Alerts. Generate a report.

Why: ZAP helps discover application-level issues such as reflected cross-site scripting (XSS).

Expected evidence: ZAP alert details, affected endpoint, severity, request/response and generated report.

Status: Not verified. The lab guide highlights reflected XSS as an example, not an observed result from your session.

## 7. Phase 5: Understand and validate a finding

What is done: Inspect the reflected XSS alert associated with the application search feature and perform the lab-authorised demonstration of how unsafe input can be reflected into a page.

Why: Connects scanner output to the underlying security issue and shows why output encoding and appropriate input handling matter.

Expected evidence: The relevant alert, a safe demonstration screenshot and a written explanation of impact.

Status: Not verified. No validation evidence supplied.

## 8. Reporting template

For each finding, record: finding title; affected URL; tool; risk/severity; evidence; why it matters; validation status; recommended remediation; retest result.

Example remediation for reflected XSS: context-aware output encoding, safe templating and defence-in-depth controls. Do not report a vulnerability as confirmed until the evidence supports it.

## 9. Skills developed

Firewall NAT and DMZ concepts; Docker-based test application hosting; web server scanning with Nikto; application scanning with OWASP ZAP; interpreting alerts; documenting evidence; and distinguishing tool alerts from validated findings.

## 10. Evidence checklist

[Confirmed] UbuntuSRV sysadmin session visible.

[Confirmed] Docker launch command issued and container ID returned.

[Pending] Docker process verification.

[Pending] pfSense NAT rule screenshot.

[Pending] BodgeIt page reachable.

[Pending] Nikto HTML report.

[Pending] ZAP HTML report and alerts.

[Pending] Reflected XSS validation and final remediation notes.

## Source and scope

Based on Network Development Group, CySA+ Lab 02: Web Application Scanning (document version 2022-10-10), viewed in the user’s browser, and the UbuntuSRV console screenshot supplied in this conversation. This is an original learning summary, not a reproduction of the lab manual. Do not publish lab-provider screenshots or restricted materials without permission.
