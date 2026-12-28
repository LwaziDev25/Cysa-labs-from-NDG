# Lab 15: Log Analysis with Bash Scripting

**Course:** NDG CySA+ Lab Series  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Practical guide and cybersecurity analytical report  
**Status:** Learner reports performing the lab; individual results are not independently verified by personal screenshots or logs.

## 1. Executive Summary

This lab introduces Bash scripting as a practical tool for security monitoring and log analysis. It begins with variables, arrays, loops, conditional statements and shell scripts, then applies command-line filtering to web-server access logs and a large Squid proxy log. The training exercise uses a deliberately vulnerable Bodgeit web application to generate ordinary searches and a controlled cross-site scripting (XSS) test, before identifying the associated HTTP request in the server log.

**Case disposition:** The supplied NDG guide demonstrates how a URL-encoded script payload can be located in an access log and how a large proxy log can be filtered for a particular domain. The learner states that the practical lab was performed, but their own log files, screenshots and command output were not supplied. Therefore, the findings below distinguish **manual examples** from **learner-specific results not independently verified**.

## 2. Scope and Objectives

- Use Bash variables, user input, arrays, `for` loops and `if` statements.
- Understand exit statuses and file-existence tests.
- Create and execute a reusable Bash script.
- Generate normal and abnormal web requests in an authorized lab.
- Locate and preserve the relevant web access log from a Docker container.
- Recognize URL-encoded XSS indicators in HTTP request paths.
- Use `grep`, pipes and output redirection to extract relevant records.
- Filter a large Squid proxy log and explain the limitations of keyword-based detection.

## 3. Environment

| Component | Lab address | Role |
|---|---|---|
| MintOS (Linux Mint) | 192.168.0.60 | Bash practice and browser-based web requests |
| UbuntuSRV | 172.16.1.10 | Docker host running the Bodgeit application and its web logs |
| Kali | 203.0.113.2 | Analysis of supplied Squid proxy access log |
| pfSense | 192.168.0.1 / 172.16.1.1 / 203.0.113.1 | Lab network segmentation and routing |
| OSSIM | 172.16.1.2 | Available lab component; not central to the documented exercises |

**Tools:** Bash, `printf`, `read`, `for`, `if`, `id`, `wc`, `grep`, `cat`, `less`/`more`, `nano`, Docker, a browser, Bodgeit, and Squid access logs. Training credentials are deliberately excluded.

**Authorized scope:** The XSS test is intended only for the deliberately vulnerable application inside the controlled NDG lab. Do not reproduce it on third-party websites.

## 4. Core Concepts

**Bash scripting:** Bash allows analysts to automate repetitive inspection tasks using variables, loops, tests and command pipelines. Exit status `0` generally indicates successful command execution; a nonzero value indicates failure or another command-specific condition.

**Web access logs:** An access log may record the requesting IP, timestamp, HTTP method, requested resource, response status and bytes transferred. These fields help reconstruct web activity, but a logged request alone does not prove an exploit succeeded.

**Cross-site scripting (XSS):** XSS occurs when an application allows attacker-controlled content to execute as script in a browser. In the training example, a simple JavaScript alert is used to demonstrate the issue without collecting data. URL encoding may disguise special characters: `%3C` represents `<` and `%3E` represents `>`.

**Proxy logs:** Squid logs can show requests routed through a proxy. They support traffic analysis, but their field layout must be confirmed against the actual log format before assigning meaning to each column.

## 5. Investigation Methodology and Practical Guide

### Phase 1: Practice Bash fundamentals on MintOS

1. Open a terminal and create a variable, then display it and its length:

   ```bash
   myVariable=10
   printf '%s\n' "$myVariable"
   printf '%s\n' "${#myVariable}"
   ```

2. Accept and display user input:

   ```bash
   read -r -p 'First name: ' firstName
   read -r -p 'Last name: ' lastName
   printf 'First name: %s\nLast name: %s\n' "$firstName" "$lastName"
   ```

3. Work with arrays and loops:

   ```bash
   arraySpecies=(Human Klingon Vulcan)
   printf '%s\n' "${arraySpecies[@]}"
   printf 'Count: %s\n' "${#arraySpecies[@]}"
   for item in "${arraySpecies[@]}"; do printf '%s\n' "$item"; done
   for number in {1..10}; do printf '%s\n' "$number"; done
   ```

4. Check command results and use conditions:

   ```bash
   true; echo "$?"    # Expected: 0
   false; echo "$?"   # Expected: 1
   if id -u sysadmin >/dev/null 2>&1; then
       printf 'User exists\n'
   else
       printf 'User does not exist\n'
   fi
   ```

5. Create a file-existence test script. This is a safer, quoted version of the guide's demonstration:

   ```bash
   printf '%s\n' /etc/passwd /etc/group /etc/shadow /etc/mirage > my_test_files.txt
   cat > testscript.sh <<'SCRIPT'
   #!/usr/bin/env bash
   while IFS= read -r file; do
       if [[ -e "$file" ]]; then
           printf 'The file %s exists\n' "$file"
       else
           printf 'The file %s does not exist\n' "$file"
       fi
   done < my_test_files.txt
   SCRIPT
   chmod u+x testscript.sh
   ./testscript.sh
   ```

**Expected outcome:** Existing system paths are recognized and the intentionally nonexistent `/etc/mirage` is reported as missing. A file-existence check does not imply the user has permission to read the file.

**Security note:** The manual includes an exercise that displays `/etc/shadow`. Because it contains sensitive password-hash material, avoid copying or publishing its contents. Elevated privileges should be used only when essential, and removed immediately afterward.

### Phase 2: Generate controlled web traffic

1. On UbuntuSRV, start the Bodgeit container in the lab:

   ```bash
   sudo docker run --detach --rm -p 8080:8080 psiinon/bodgeit
   sudo docker ps
   ```

2. From the MintOS browser, visit `http://172.16.1.10:8080/bodgeit/`.
3. Search for **Doodahs** and **Gizmos** to create normal requests.
4. In the same authorized vulnerable training application, enter the lab's harmless alert demonstration in the search field:

   ```html
   <script>alert('Alert ... Alert ... Alert')</script>
   ```

5. Record whether the alert appears, the request time, and the browser behavior. Do not assume the popup occurred in the learner's run unless personally observed.

**Expected outcome:** The manual depicts ordinary search results and a browser alert after the script input. The popup demonstrates script execution in the manual's vulnerable application, but the access-log entry by itself cannot establish execution.

### Phase 3: Retrieve the application access log

1. On UbuntuSRV, identify the running container ID:

   ```bash
   sudo docker ps
   ```

2. Inspect the Tomcat logs, replacing `<container_id>` with the actual ID:

   ```bash
   sudo docker exec -it <container_id> /bin/bash
   cd /usr/local/tomcat/logs
   ls -l
   exit
   ```

3. Copy the relevant `localhost_access_log.<date>.txt` file to the host working directory. Replace the placeholders with the real values:

   ```bash
   sudo docker cp <container_id>:/usr/local/tomcat/logs/localhost_access_log.<date>.txt .
   ls -l localhost_access_log.*.txt
   ```

4. Preserve an original copy and record the source container ID, filename, timestamp, timezone and SHA-256 hash if permitted:

   ```bash
   sha256sum localhost_access_log.*.txt
   ```

**Expected outcome:** The access log includes normal search requests and a URL-encoded search query containing the lab's injected script. The actual container ID and dated filename vary between sessions.

### Phase 4: Search for suspicious web requests

1. Inspect the copied log with `less` or `cat`.
2. Search for the literal marker used in the manual's XSS example. Using `grep -F` avoids treating punctuation as regular-expression operators:

   ```bash
   grep -F '?q=%' localhost_access_log.<date>.txt
   ```

3. Save the matching lines for further review:

   ```bash
   grep -F '?q=%' localhost_access_log.<date>.txt > xss_found.txt
   wc -l xss_found.txt
   cat xss_found.txt
   ```

4. For broader triage, search case-insensitively for common encoded opening tags and script keywords, then manually validate matches:

   ```bash
   grep -Ei '%3c|<script|%3e|alert\(' localhost_access_log.<date>.txt
   ```

**Expected outcome:** The manual's example extracts the request containing a URL-encoded script into `xss_found.txt`. **Detection limitation:** `?q=%` is only a useful marker for this exercise; it is not a reliable general XSS detector. Encoded characters can appear in harmless traffic, and XSS payloads can use other encodings or patterns.

### Phase 5: Analyze the supplied Squid proxy log on Kali

1. Inspect the lab's supplied proxy log:

   ```bash
   less Desktop/LabFiles/Logs/access.log
   wc -l Desktop/LabFiles/Logs/access.log
   ```

2. Filter for references containing the literal domain string `microsoft.com`:

   ```bash
   grep -F 'microsoft.com' Desktop/LabFiles/Logs/access.log > Desktop/MSActivity.txt
   wc -l Desktop/MSActivity.txt
   less Desktop/MSActivity.txt
   ```

3. Review a sample of matching entries and establish the actual Squid log field order, including timestamp, client IP, HTTP status, method and requested URL where available.
4. Record the match count and distinguish legitimate update/telemetry requests from suspicious traffic through context and correlation.

**Expected outcome:** The manual describes a supplied Squid log of **1,643,250 lines** and illustrates **8,137** references matching its Microsoft-domain filter. These are **manual example figures**, not counts verified from the learner's own log. Note that the manual inconsistently names the output `MSActivity.txt` and `MS-Activity.txt`; this guide consistently uses `MSActivity.txt`.

## 6. Detailed Analytical Findings

### Finding 01: Bash reduces repetitive analysis effort

**Evidence basis:** NDG exercises on variables, arrays, loops, conditionals and script execution.  
**Analysis:** Basic control structures allow a security analyst to process repeated checks consistently rather than reviewing every item manually. Quoted variables and line-oriented reading reduce common parsing mistakes.  
**Security relevance:** Supports repeatable triage and automation.  
**Validation:** Save the script, command output and exit status.  
**Learner-specific status:** Not independently verified.

### Finding 02: Normal and abnormal requests can be distinguished by context

**Evidence basis:** Bodgeit searches for Doodahs/Gizmos followed by a controlled script input.  
**Analysis:** Normal searches are ordinary application use. A script tag in a search parameter is more suspicious because it may indicate an attempt to inject executable browser content. The payload's presence is an indicator requiring validation, not automatic proof of compromise.  
**Security relevance:** Helps detect web application abuse and prioritize investigation.  
**Validation:** Correlate access log, browser behavior and application response.  
**Learner-specific status:** Not independently verified.

### Finding 03: URL encoding affects detection

**Evidence basis:** Manual example containing `%3Cscript` in the query string.  
**Analysis:** Encoded characters can conceal the visual form of an HTML tag from a quick human scan. Detection should normalize or decode safely for analysis while preserving the original log entry.  
**Security relevance:** Supports XSS detection engineering.  
**Validation:** Compare raw and decoded query strings without executing them.  
**Learner-specific status:** Not independently verified.

### Finding 04: Extracting matches creates a focused evidence subset

**Evidence basis:** The manual's `grep` and redirection exercise producing `xss_found.txt`.  
**Analysis:** Saving matching lines makes review and reporting faster, but the extracted file loses surrounding context unless the original log is preserved.  
**Security relevance:** Efficient investigation with evidence traceability.  
**Validation:** Hash the original log, retain context lines and document the exact search pattern.  
**Learner-specific status:** Not independently verified.

### Finding 05: Large proxy logs need filtering and careful interpretation

**Evidence basis:** Manual example of 1,643,250 log entries and 8,137 Microsoft-domain references.  
**Analysis:** Keyword filtering can dramatically reduce review volume, but matches may represent normal software updates, telemetry or user activity. The presence of a domain in a URL does not prove a malicious connection, and a text match alone is not equivalent to a verified destination hostname.  
**Security relevance:** Useful for traffic baselining, anomaly investigation and threat hunting.  
**Validation:** Parse actual Squid fields, compare timestamps and client IPs, and correlate with DNS/firewall records.  
**Learner-specific status:** Counts are examples from the manual, not independently verified personal results.

### Finding 06: Log records alone cannot prove exploitation

**Evidence basis:** Analytical assessment of the web-log exercise.  
**Analysis:** An HTTP request containing script-like text shows that the input reached a logged endpoint. Successful execution requires separate confirmation, such as observed browser behavior or controlled application testing.  
**Security relevance:** Prevents overstated incident conclusions.  
**Validation:** Compare the request, response, browser result and any application-side evidence.  
**Learner-specific status:** Analytical conclusion.

## 7. Evidence Matrix

| ID | Evidence item | Availability | What it supports |
|---|---|---|---|
| E01 | Bash terminal output and `testscript.sh` | Manual illustration; learner copy not supplied | Automation and file checks |
| E02 | Normal Bodgeit searches | Manual illustration; learner screenshot not supplied | Baseline application behavior |
| E03 | Controlled XSS browser alert | Manual illustration; learner screenshot not supplied | Browser-side execution in example |
| E04 | `localhost_access_log.<date>.txt` | Manual example; learner log not supplied | HTTP request reconstruction |
| E05 | `xss_found.txt` | Manual example; learner output not supplied | Extracted query-string matches |
| E06 | Squid `access.log` | Referenced in manual; underlying learner file not supplied | Proxy traffic analysis |
| E07 | `MSActivity.txt` and match count | Manual example; learner output not supplied | Domain-string filtering results |

## 8. Outcomes and Assessment

**Learning outcomes:** The exercise develops foundational Bash automation, controlled web-traffic generation, Docker log retrieval, recognition of encoded web requests, command-line filtering, and interpretation of proxy traffic.

**Documented example outcomes:** The NDG guide shows a script-related search request appearing in the application access log, a filtered XSS-related output file, and a large Squid log narrowed to Microsoft-domain matches. The guide reports 1,643,250 proxy-log lines and 8,137 matching references in its example.

**Learner completion statement:** The learner reports performing the practical labs. No personal screenshots, scripts, access logs or proxy-log extracts were supplied with this request. Therefore, actual counts, timestamps, script output and browser observations from the learner's session are not independently confirmed here.

## 9. Risks and Recommendations

- **Protect sensitive files:** Do not publish `/etc/shadow`, passwords, session tokens, personal information or raw logs containing sensitive identifiers.
- **Preserve original evidence:** Record source path, collection time, timezone, file hash and exact commands before producing filtered copies.
- **Improve detection:** Combine URL decoding, multiple indicators, request context and application behavior. Do not treat a single `grep` hit as proof of XSS.
- **Reduce false positives:** Validate Squid field positions and distinguish hostnames from arbitrary URL text before attributing traffic to a domain.
- **Harden web applications:** Apply context-aware output encoding, appropriate input handling and Content Security Policy as defense-in-depth; test changes against the vulnerable behavior.
- **Keep lab traffic isolated:** Run Bodgeit only in the authorized training network, stop the container when finished and avoid exposing port 8080 to untrusted networks.
- **Improve script reliability:** Quote variables, use `read -r` for line-oriented files, check exit statuses, and avoid unnecessary root sessions.

## 10. Lessons Learned

Log analysis is not simply searching for suspicious words. A useful investigation begins by understanding the log format and expected activity, then identifying deviations, preserving evidence and checking whether the observations support a security conclusion. Bash provides a fast and reproducible way to process logs, while the Bodgeit and Squid examples show why analysts must interpret filtered records in context.

## 11. Conclusion

Lab 15 connects introductory Bash scripting with practical security monitoring. It demonstrates how a security analyst can identify unusual web requests and filter large proxy logs without reading every entry manually. The supplied guide establishes the intended method and example outcomes; the learner reports performing the lab, but the personal results remain unverified until original evidence is attached.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in an authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format the technical notes, findings, explanations and report. AI did not perform the hands-on lab activities. Where personal screenshots, scripts or logs were not supplied, observations and numerical outcomes are explicitly identified as examples from the training manual rather than independently verified learner results. The learner remains responsible for checking the report against their actual work and applicable academic integrity requirements.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series: Lab 15 - Log Analysis with Bash Scripting*, document version 2022-10-10, supplied 30-page PDF manual.
- Previous learner report format: *Lab 14 - Packet Crafting and Scanner Honeypots with Scapy*, used as the structural model.

This is a paraphrased learning report, not a reproduction of the copyrighted lab manual. Publish only permitted screenshots and sanitized evidence. The commands and example outputs are provided for an isolated training environment.
