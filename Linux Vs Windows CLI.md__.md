# Linux Vs Windows CLI

> **CompTIA CySA+ learning notes** | An educational comparison of Lab 03 (Windows CLI Tools) and Lab 04 (Linux Command Line Tools)

## Why compare these tools?

Cybersecurity analysts investigate networks, users, processes and suspicious activity across different operating systems. Windows Command Prompt (CMD) and Linux shells such as Bash often answer the **same investigation questions**, even though their commands and output formats differ. The goal is to understand the evidence, not just memorise syntax.

## 1. Command comparison

| Investigation task | Windows CMD | Linux shell | What it helps you learn |
| --- | --- | --- | --- |
| Show IP configuration | `ipconfig` | `ip a` | Which addresses are assigned to interfaces |
| Show detailed interface information | `ipconfig /all` | `ip addr show` | Addressing, interface status and related settings; use `resolvectl status` or system configuration for Linux DNS details |
| Ping a host | `ping 192.168.0.1` | `ping -c 4 192.168.0.1` | Reachability, packet loss and round-trip time |
| Trace a network path | `tracert 172.16.1.10` | `traceroute 172.16.1.10` | Visible intermediate hops |
| Show routes | `route print` | `ip route` | Where packets are forwarded |
| Show neighbour mappings | `arp -a` | `ip neigh show` | Local IPv4-to-MAC mappings |
| Show current identity | `whoami` | `whoami` | Account running the command |
| Inspect identity and groups | `whoami /all` | `id` | Identity, groups and privileges (different detail levels) |
| Show processes | `tasklist` | `ps aux` | Running processes |
| Show network sockets | `netstat -ano` | `ss -tunap` | Listening and active sockets, where permitted |
| Terminate a process | `taskkill /PID 1234 /F` | `kill 1234` | Process management; signals and force options differ |
| Current directory | `cd` | `pwd` | Working location |
| List files | `dir` | `ls` | Directory contents |
| Clear screen | `cls` | `clear` | Terminal housekeeping |
| Get help | `ping /?` | `man ping` | Command options and documentation |

**Important:** CMD and Bash are not the only command-line environments. Windows also has **PowerShell**, whose object-based commands differ from CMD. Linux systems may use different shells and distributions, and some utilities require installation.

## 2. The biggest differences

### Command syntax

Windows CMD commonly uses options such as `/all`, `/n` or `/?`; Linux tools often use flags such as `-a`, `-c` or `--help`. There is no universal rule, so always consult the command's help.

### Output and pipelines

CMD utilities usually produce text. Bash utilities also typically produce text and can be combined using pipes, redirection and standard streams. PowerShell is different: its pipeline passes structured objects.

### Privileges

Windows uses access tokens, groups and elevation mechanisms such as User Account Control (UAC). Linux uses users, groups, permissions and tools such as `sudo`. **Neither Administrator nor root should be used unnecessarily.**

### File systems and paths

Windows often uses paths such as `C:\Users\Name\Desktop`; Linux uses paths such as `/home/name/`. Paths and filename case handling differ by filesystem and configuration.

### Logging

Windows investigations often use Event Logs; Linux investigations may use the system journal and distribution-specific log files. The available evidence depends on how logging was configured.

## 3. Practical example: a server cannot be reached

**Scenario:** A workstation cannot connect to an authorised server. How should an analyst investigate?

### Windows CMD

```cmd
ipconfig /all
ping 192.168.0.1
tracert 172.16.1.10
route print
arp -a
```

### Linux Bash

```bash
ip a
ip route
ping -c 4 192.168.0.1
traceroute 172.16.1.10
ip neigh show
```

### How to interpret the evidence

1. **Addressing:** Does the machine have an appropriate address and subnet?
2. **Gateway:** Is a default route configured, and can the gateway respond?
3. **Path:** Where do visible traceroute responses stop?
4. **Neighbour resolution:** Does the machine know the local gateway's link-layer address?
5. **Limitations:** ICMP filtering and unresponsive routers can produce timeouts even when services remain available.

**Lesson:** A failed ping alone does not prove an outage or attack. Correlate multiple checks before deciding what happened.

## 4. Comparing identity investigation

### Windows

```cmd
whoami
whoami /all
```

`whoami /all` provides account identity, security identifiers, group memberships and privileges associated with the current token.

### Linux

```bash
whoami
id
groups
who
last
```

- `whoami`: effective username.
- `id`: user and group IDs.
- `groups`: group memberships.
- `who`: current logged-in sessions.
- `last`: available historical login records.

**Key distinction:** Linux `id` is not an exact equivalent of Windows `whoami /all`; each operating system represents permissions and security context differently.

**SOC relevance:** Check whether an unexpected account is present, whether its privileges are appropriate and whether session evidence supports the concern. A suspicious-looking username alone is not proof of compromise.

## 5. Processes and network activity

### Windows

```cmd
tasklist
netstat -ano
```

### Linux

```bash
ps aux
ss -tunap
```

These tools can help identify processes and their network activity. Some process details require elevated privileges. Investigate unfamiliar entries using trusted context, such as application ownership, expected services, logs and change records.

## 6. When would a SOC analyst use each?

| Situation | Windows investigation | Linux investigation |
| --- | --- | --- |
| Workstation network failure | `ipconfig`, `ping`, `tracert` | `ip a`, `ping`, `traceroute` |
| Unexpected traffic route | `route print` | `ip route` |
| Local address mapping concern | `arp -a` | `ip neigh show` |
| Unexpected account privileges | `whoami /all` | `id`, `groups` |
| Suspicious process | `tasklist` | `ps aux` |
| Unexpected network connection | `netstat -ano` | `ss -tunap` |
| Login investigation | Windows Event Logs | `who`, `last`, authentication logs |

## 7. Practice questions for readers

1. Why might a ping fail even though a server is running?
2. What is the difference between an IP address and a MAC address?
3. Why should you check the default route when investigating connectivity?
4. Why is `whoami /all` not identical to Linux `id`?
5. What additional evidence would you collect before calling a login suspicious?

## 8. Key takeaways

- **Same purpose, different syntax:** Both environments help investigate networking, identity and processes.
- **Interpretation matters:** A command is useful only when its output is understood in context.
- **Tools have limits:** A single failed test or unfamiliar entry is not definitive evidence of compromise.
- **Use least privilege:** Avoid unnecessary administrative changes during an investigation.
- **Document your findings:** Record the command, time, relevant output, interpretation and next step.

## Learning and evidence note

This is a comparison and teaching resource, **not a claim that any particular command was executed during my labs**. I will add my own authorised screenshots and results where appropriate. Do not include credentials, sensitive identifiers or restricted course screenshots in a public repository.

## Attribution

Original explanatory notes inspired by the topics covered in Network Development Group's CompTIA CySA+ Lab 03 (Windows CLI Tools) and Lab 04 (Linux Command Line Tools). This comparison is independently written for learning and portfolio documentation.
