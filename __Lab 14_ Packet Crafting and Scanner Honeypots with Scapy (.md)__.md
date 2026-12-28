# Lab 14: Packet Crafting and Scanner Honeypots with Scapy

**Course:** NDG CySA+ Lab Series  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Technical lab guide and analytical report  
**Status:** Lab performed as stated by the learner; individual results not independently verified from personal screenshots or logs.

## 1. Executive Summary

This lab explores how network packets can be created, captured, inspected and answered using Scapy. It also demonstrates a scanner honeypot that responds to incoming TCP SYN probes with SYN/ACK packets, causing a port scanner to report ports as open even when no real service is listening. The controlled environment uses UbuntuSRV as the decoy, Kali as the scanning host and pfSense as the firewall.

**Reported practical activity:** The learner states that the labs were performed. **Evidence distinction:** The outcomes and sample observations below are drawn from the supplied NDG Lab 14 manual, not from independently supplied learner screenshots, command output or packet captures. Actual learner-specific results remain unverified.

## 2. Scope and Objectives

- Understand the main IP and TCP header fields used in packet crafting.
- Build and inspect IP/TCP packets with Scapy.
- Capture and interpret TCP SYN, SYN/ACK and ACK traffic.
- Configure a narrowly scoped lab firewall rule for the decoy server.
- Implement and test a basic SYN-response honeypot.
- Compare port-scan interpretation before and after the decoy is active.
- Explain the security value and limitations of scanner deception.

## 3. Lab Environment

| Component | Lab address | Purpose |
|---|---|---|
| UbuntuSRV | 172.16.1.10 | Scapy workstation and honeypot |
| Kali | 203.0.113.2 | Authorized Nmap scanner |
| pfSense | 172.16.1.1 (DMZ), 203.0.113.1 (external), 192.168.0.1 (management) | Firewall and network routing |
| WinOS | 192.168.0.50 | Browser access to pfSense management |
| OSSIM | 172.16.1.2 | Present in lab settings; not central to tasks |

**Scope:** Authorized isolated training network only. Do not expose an unrestricted TCP rule or packet-spoofing responder on a production or public network. Lab credentials are intentionally omitted from this report.

## 4. Technical Background

**Scapy** is a Python-based packet manipulation tool for constructing, transmitting and capturing packets. An **IP header** identifies source and destination addresses, while a **TCP header** includes ports, sequence and acknowledgement numbers, and control flags. A TCP **SYN** normally begins connection establishment; a **SYN/ACK** acknowledges it. Nmap uses such responses as one indicator that a port is open.

A **scanner honeypot** can deliberately send misleading responses to probes. In this exercise the decoy answers SYN packets across ports, making a basic SYN scan overestimate available services. A SYN/ACK does **not** prove an application service is actually running, and more detailed scanning can distinguish a decoy from a real service.

## 5. Practical Guide and Methodology

### Phase 1: Prepare UbuntuSRV and inspect crafted packets

1. Open a terminal on UbuntuSRV in the authorized lab.
2. Suppress outbound TCP RST packets for the exercise so the host does not immediately reset the synthetic connections:

   ```bash
   sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -j DROP
   sudo iptables -L
   ```

3. Start Scapy with `sudo scapy`. Optionally set `conf.color_theme = RastaTheme()` and use `conf.L3socket = L3RawSocket` for local-host Layer 3 traffic in this lab.
4. Construct and inspect the example packet:

   ```python
   i = IP(src="172.16.1.10", dst="172.16.1.1")
   t = TCP(sport=30000, dport=80, flags="S")
   i.display()
   t.display()
   reply = sr1(i/t, timeout=3)
   if reply:
       reply.summary()
   ```

5. Check whether a response contains TCP flags `SA` and record its sequence/acknowledgement values. A missing response is not proof that the destination is closed; filtering or timing may affect the result.

**Expected outcome:** Scapy constructs an IP/TCP SYN and, under the manual's lab conditions, receives a SYN/ACK from pfSense. **Evidence to retain:** Scapy packet fields, reply summary and timestamps.

### Phase 2: Configure the lab firewall

1. From WinOS, open the pfSense management interface at `192.168.0.1`.
2. Go to **Firewall > Rules > WAN**, add a pass rule for **TCP** to destination **172.16.1.10** with destination port **any**, and give it a descriptive name.
3. Save and apply the change. Check that the resulting rule matches the intended destination and interface.

**Security caution:** This is a deliberately permissive training configuration. It allows TCP traffic to the decoy host, not exclusively SYN packets unless additional flag conditions are configured. Restrict sources, destination and duration in any real deployment, and remove the rule after testing.

### Phase 3: Capture and inspect a baseline scan

1. On UbuntuSRV, capture a bounded sample in Scapy:

   ```python
   p = sniff(count=100)
   p.summary()
   p[50:70].summary()  # Example slice; select actual SYN indices from your capture
   ```

2. While the capture runs, use Kali to scan the authorized decoy address:

   ```bash
   nmap 172.16.1.10
   ```

3. In the captured packets, identify a SYN from `203.0.113.2` to `172.16.1.10`. Inspect its source/destination ports, sequence number, acknowledgement number and flags. Record the baseline Nmap output.

**Expected outcome:** The manual's baseline example reports ports **22/tcp**, **80/tcp** and **443/tcp** open, with many other ports filtered. These values are **manual examples**, not verified results of the learner's run.

### Phase 4: Build and run the SYN-response honeypot

The manual uses a Python script named `spoofopen.py`, executed with Python 2.7 in its historical lab environment. The following is a **modernized illustrative Python 3 equivalent**, not a verbatim copy of the manual's script:

```python
#!/usr/bin/env python3
from scapy.all import IP, TCP, sniff, send

DECOY_IP = "172.16.1.10"

def respond(pkt):
    if IP not in pkt or TCP not in pkt:
        return
    if pkt[IP].dst != DECOY_IP or pkt[TCP].flags != 0x02:
        return
    ip = IP(src=DECOY_IP, dst=pkt[IP].src)
    tcp = TCP(sport=pkt[TCP].dport, dport=pkt[TCP].sport,
              flags="SA", seq=0, ack=pkt[TCP].seq + 1)
    send(ip / tcp, verbose=False)
    print(f"SYN/ACK sent to {pkt[IP].src}:{pkt[TCP].sport}")

sniff(filter=f"tcp and dst host {DECOY_IP}", prn=respond, store=False)
```

1. Save as `spoofopen.py` on UbuntuSRV.
2. In the isolated lab, run with `sudo python3 spoofopen.py` if Python 3 and Scapy are installed. The original NDG environment instead specifies `sudo /usr/bin/python2.7 spoofopen.py` for its supplied script.
3. From Kali, repeat `nmap 172.16.1.10`.
4. Observe the honeypot's printed source addresses and the Nmap results, then stop the script with **Ctrl+C**.
5. Restore the temporary RST-blocking rule and revert the temporary pfSense WAN rule after testing. For the exact rule added above, use `sudo iptables -D OUTPUT -p tcp --tcp-flags RST RST -j DROP` only after verifying it is the intended rule.

**Expected outcome:** The responder emits SYN/ACK replies to matching probes and Nmap may label many probed TCP ports open. **Important limitation:** A basic script does not emulate application services or complete every TCP interaction. Scapy versions, firewall handling and scan options can change the observed result.

## 6. Analytical Findings

**Finding 01 - Packet headers expose useful investigation data**  
**Basis:** Manual's packet-crafting and sniffing tasks.  
**Analysis:** IP addresses identify the observed endpoints, TCP ports identify the probed service numbers, and TCP flags help distinguish connection attempts from replies.  
**Significance:** Packet-level inspection helps validate network-monitoring alerts.  
**Validation:** Save actual Scapy output or a PCAP with timestamps.  
**Learner-specific status:** Not independently verified.

**Finding 02 - Firewall configuration directly affects visibility**  
**Basis:** Manual's pfSense WAN rule exercise.  
**Analysis:** A destination-wide TCP allow rule enables scan traffic to reach the decoy. The rule broadens exposure and should be time-limited.  
**Significance:** Detection experiments depend on both packet capture and network control configuration.  
**Validation:** Capture the final rule and verify traffic reaches only the intended test host.  
**Learner-specific status:** Not independently verified.

**Finding 03 - Baseline Nmap results can differ from honeypot results**  
**Basis:** Manual's before-and-after examples.  
**Analysis:** Before activation, the example scan lists SSH, HTTP and HTTPS as open. With SYN/ACK spoofing active, many additional ports appear open, even though actual services have not been added.  
**Significance:** An 'open' port result from a SYN scan is a network-response observation, not definitive proof of a running service.  
**Validation:** Compare the learner's two Nmap outputs and independently check listening services on UbuntuSRV.  
**Learner-specific status:** Not independently verified.

**Finding 04 - The decoy can log probing source addresses**  
**Basis:** Manual's honeypot console example.  
**Analysis:** The responder can log source IP and port details for investigation. A source IP alone does not identify an individual or prove hostile intent.  
**Significance:** Useful for threat-hunting leads and correlation with firewall logs.  
**Validation:** Record timestamps, packet captures, scan authorization and correlated logs.  
**Learner-specific status:** Not independently verified.

**Finding 05 - Honeypot deception has practical limits**  
**Basis:** Technical analysis of the lab design.  
**Analysis:** SYN/ACK-only replies can distort simple scans but do not create real listening services. Service detection, connection completion and application requests can expose the difference.  
**Significance:** Honeypots supplement monitoring; they are not a replacement for firewall controls, logging or hardening.  
**Validation:** In the lab, compare SYN scanning with a permitted TCP connect or service-version scan.  
**Learner-specific status:** Analytical conclusion, not an observed test result.

## 7. Evidence Matrix

| ID | Evidence item | Source / availability | What it would establish |
|---|---|---|---|
| E01 | Scapy crafted IP/TCP packet and SYN/ACK | Illustrated in NDG manual; personal output not supplied | Header construction and response |
| E02 | pfSense WAN rule screenshot | Illustrated in NDG manual; personal screenshot not supplied | Firewall change applied |
| E03 | Initial Nmap scan | Example in NDG manual; personal output not supplied | Baseline exposed/filtered ports |
| E04 | Scapy capture of Kali SYN packets | Example in NDG manual; personal PCAP not supplied | Probe source, destination and flags |
| E05 | Honeypot script and console output | Example in NDG manual; personal script/log not supplied | Response generation and source logging |
| E06 | Final Nmap scan | Example in NDG manual; personal output not supplied | Effect of the responder on scan results |

## 8. Outcomes and Assessment

**Intended learning outcomes:** Understand Scapy packet crafting; recognize SYN and SYN/ACK behavior; capture probe traffic; configure a lab firewall; deploy a simple responder; and explain why a scanner may report false-open ports.

**Outcome described by the supplied manual:** A baseline scan shows a small set of open ports, while the activated honeypot responds broadly to SYN probes and makes many ports appear open. This is a **documented demonstration outcome**, not a verified personal measurement.

**Learner completion statement:** The learner reports having performed the lab exercises. No original terminal logs, PCAPs, or learner screenshots were provided with this request, so exact completion details, scan counts, timestamps and observed port lists cannot be certified in this report.

## 9. Risks and Recommendations

- **Network exposure:** Use a dedicated decoy VLAN/DMZ and narrowly restrict inbound traffic. Revert test firewall rules after the exercise.
- **Misinterpretation:** Correlate Nmap results with `ss -lnt` on the target and application-level checks before asserting a service exists.
- **Evidence quality:** Keep before/after Nmap output, PCAP files, firewall screenshots, script versions and system time settings.
- **Operational safety:** Rate-limit and monitor decoy responses; avoid routing test packets toward unintended systems.
- **Legacy tooling:** The NDG guide is dated 2022 and references Python 2.7, which is end-of-life. Prefer supported Python 3 and a current Scapy version for new experiments, while documenting any differences from the lab environment.

## 10. Lessons Learned

This lab shows that network security analysis requires understanding how individual packets behave, not only trusting a scanner's summary. Scapy makes protocol fields visible and editable, while the honeypot illustrates how deceptive replies can influence automated reconnaissance. The most important analytical lesson is to distinguish a packet-level observation from proof that a real service exists.

## 11. Conclusion

Lab 14 demonstrates a controlled approach to crafting and inspecting packets and studying scanner deception with Scapy. The supplied training material supports the expected mechanism and example before/after outcomes. The learner states that the practical exercises were performed, but without their own recorded outputs this report does not claim independent verification of those outcomes.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in the authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format these study notes and technical explanations. AI did not perform the hands-on lab activities. Where the learner's own screenshots or logs were not supplied, results are clearly identified as examples or expected outcomes from the lab guide rather than presented as independently verified personal findings. The learner remains responsible for checking technical accuracy and ensuring the report reflects their actual work.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series, Lab 14: Packet Crafting and Scanner Honeypots with Scapy*, document version 2022-10-10, supplied 27-page lab manual.
- *Lab 11: Digital Forensic Analysis*, supplied learner report, used as the structural reference for this report.

This report paraphrases the supplied training manual for learning and documentation. Do not publish lab credentials, restricted course content, or identifying production-network data. Add only screenshots and logs that you are authorized to share.
