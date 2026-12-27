# Lab 06: Packet Analysis

**Portfolio documentation | CompTIA CySA+ lab concepts**

> **Evidence status:** The findings below are derived from the NDG Lab 06 guide, not independently verified packet captures. Replace expected observations with your own results and screenshots after completing the exercises.

## Overview
This lab explores packet capture, TCP connection analysis, packet construction, and authorised inspection of TLS-encrypted traffic. It connects practical network analysis to SOC monitoring and incident investigation.

## Learning objectives
- Capture traffic using tcpdump and inspect PCAP files in Wireshark.
- Interpret TCP SYN, SYN-ACK, ACK, and RST-ACK packets.
- Identify open and closed ports from scan responses.
- Examine TCP header fields and connection states using Scapy.
- Understand how TLS session key logging supports authorised traffic decryption.

## Tools
- tcpdump: command-line packet capture
- Wireshark: packet inspection and protocol analysis
- Nmap: network reconnaissance
- Scapy: packet construction and inspection
- Netcat: TCP listening service
- netstat: connection-state monitoring
- iptables: Linux packet filtering
- Firefox / Chrome: HTTPS traffic generation

## Investigation 1: TCP traffic and port scanning

### F01: Open TCP ports
The guide identifies TCP **80** and **443** as open on the lab's Ubuntu server. A SYN-ACK response indicates that a port accepts the TCP connection request.

### F02: Closed TCP ports
The guide identifies TCP **993**, **554**, **3389**, and **1723** as closed, based on RST-ACK responses. These responses distinguish rejected connections from accepted ones.

### F03: TCP three-way handshake
A normal connection establishment consists of SYN, SYN-ACK, then ACK. Analysing this sequence helps distinguish successful from incomplete connection attempts.

### F04: TCP reset after discovery
The guide shows the scanner sending an RST after identifying an open port, rather than retaining the connection. This is useful context when reviewing scanning behaviour.

## Investigation 2: TCP packet analysis with Scapy

### F05: Packet header fields
Scapy is used to inspect source/destination IP addresses, source/destination ports, TCP flags, sequence numbers, and acknowledgement numbers. These fields provide context for packet-level investigations.

### F06: SYN_RECV state
After a SYN arrives and a SYN-ACK is sent, the server may report **SYN_RECV** while awaiting the final ACK. An incomplete handshake is not automatically malicious; patterns and volume matter.

### F07: Sequence and acknowledgement numbers
TCP sequence numbers track the byte stream; acknowledgements identify the next expected sequence number. SYN consumes one sequence number. These values help explain how connections progress.

### F08: ESTABLISHED state
The guide demonstrates the transition to **ESTABLISHED** after the final ACK. This confirms TCP connection establishment, **not** proof of unauthorised access or a functional backdoor.

## Investigation 3: TLS traffic analysis

### F09: HTTPS encryption
The guide examines HTTPS traffic to an Apache server. TLS protects application content in transit, making ordinary packet inspection insufficient to read the protected payload.

### F10: TLS session key log and decrypted HTTP
The guide uses the `SSLKEYLOGFILE` environment variable and configures Wireshark with the resulting key log. With compatible session secrets, Wireshark can display decrypted application data, including an HTTP GET request. Key logs are sensitive and must not be published.

## Findings summary

| ID | Finding | SOC relevance | Evidence status |
|---|---|---|---|
| F01 | TCP 80 and 443 open | Exposed-service review | Guide example |
| F02 | TCP 993, 554, 3389, 1723 closed | Port-state interpretation | Guide example |
| F03 | SYN / SYN-ACK / ACK sequence | Connection analysis | Guide example |
| F04 | RST after port discovery | Reconnaissance analysis | Guide example |
| F05 | TCP/IP header fields examined | Packet investigation | Guide example |
| F06 | SYN_RECV state | Incomplete handshake monitoring | Guide example |
| F07 | TCP sequence and ACK numbers | Protocol troubleshooting | Guide example |
| F08 | ESTABLISHED state | Connection verification | Guide example |
| F09 | HTTPS/TLS encryption | Encrypted traffic awareness | Guide example |
| F10 | Session-key-assisted decryption | Authorised TLS investigation | Guide example |

## Security assessment
These are **technical observations**, not confirmed vulnerabilities or incidents. The guide alone does not establish malicious activity, compromise, or an exploitable weakness.

## Lessons learned
1. Packet captures reveal how hosts communicate and how TCP ports respond.
2. TCP flags and connection states help explain network behaviour.
3. Scanning traffic should be assessed in context rather than assumed malicious.
4. TLS decryption is possible in an authorised environment when relevant session secrets are available.
5. Evidence-based SOC reporting should separate observed facts from interpretations.

## Evidence to add from my own lab
- [ ] Screenshot of my Wireshark capture and relevant TCP flags
- [ ] My Nmap output and verified port states
- [ ] My Scapy packet header observations
- [ ] My TCP connection-state observations
- [ ] My authorised TLS analysis screenshot, with secrets redacted

## Conclusion
Lab 06 introduces practical network traffic analysis for SOC work, from recognising TCP scanning patterns to understanding TCP handshakes and encrypted communications. The next step is to attach my own sanitised evidence and distinguish my results from the guide's examples.

## Source and attribution
Based on concepts from *Lab 06: Packet Analysis*, NDG CySA+ Lab Series, Network Development Group, document version 2025-10-29, © 2025 Network Development Group, Inc. This document is independently written study documentation and does not reproduce the lab manual or its screenshots.
