# CySA+ Lab 04: Linux Command-Line Tools

> An educational walkthrough for fellow cybersecurity learners. This is an original explanation of the concepts and activities, not a copy of the NDG manual.

## What are we learning, and why?

Linux command-line tools help analysts understand network configuration, trace connectivity, inspect nearby devices, and investigate user accounts and login history. In a SOC investigation, these basic checks help answer questions before jumping to conclusions about malicious activity.

**Progress:** This README describes the lab activities. I have not yet added evidence from my own Lab 04 session, so the commands below are **learning steps, not verified completion claims**.

### Lab environment

| System | Role | Lab address |
| --- | --- | --- |
| MintOS | Linux workstation for network checks | `192.168.0.60` initially |
| UbuntuSRV | Linux server for account and login investigations | `172.16.1.10` |
| WinOS | Remote SSH client using PuTTY | `192.168.0.50` |
| pfSense | Gateway and firewall | `192.168.0.1` on LAN |

> **Important:** Changing network configuration can disconnect a machine. Run modification commands only in the authorised training environment. Never publish passwords or unrestricted copies of course materials.

## 1. `ifconfig` and `ip`: understanding network interfaces

**The question:** *Which interfaces and IP addresses does this Linux computer have?*

On MintOS, inspect the legacy networking utility:

```bash
ifconfig -h
ifconfig
ifconfig ens192
ifconfig -s
```

- `ifconfig` shows interface addresses and traffic counters, not the system's default gateway in its usual output.
- `ifconfig ens192` narrows the view to one lab interface.
- `ifconfig -s` provides a compact interface summary.

Modern Linux systems generally use the more capable `ip` utility:

```bash
ip address
ip a
ip route
```

`ip a` shows interface state, IPv4/IPv6 addresses and MAC addresses. `ip route` shows where traffic will be forwarded, including the default gateway.

**Teaching point:** A *static* IP is configured deliberately; a *DHCP* address is leased automatically. The lab changes MintOS from its initial static address to DHCP through a Netplan YAML configuration file, then tests and applies it:

```bash
cd /etc/netplan
sudo nano 1-network-manager-all.yaml
sudo netplan try
sudo netplan apply
sudo systemctl restart network-manager
ip a
```

Inside the appropriate `ethernets` section, the intended setting for the lab interface is `dhcp4: true` (the lab's example uses `yes`). **Do not blindly overwrite an existing YAML file:** preserve its structure, indentation and other settings. The exact file name and network manager can differ between installations. `netplan try` provides an opportunity to reject a configuration that breaks access.

**Why analysts care:** Incorrect addresses, gateways or interface states can explain outages that initially look like attacks.

**Evidence to add:** Before/after `ip a` and `ip route` output, and the DHCP status.

## 2. `ping`: checking reachability

**The question:** *Can this host communicate with another system?*

```bash
ping -h
ping 192.168.0.1 -c 4
ping pfSense.home.arpa -c 1
```

`ping` sends ICMP Echo Requests. `-c 4` limits the test to four probes; without a count, many Linux implementations continue until **Ctrl+C**. Look at packet loss and round-trip time (RTT), measured in milliseconds.

**How to interpret it:** Successful replies show that ICMP traffic travelled to the destination and back. A failed hostname test with a successful IP test suggests checking DNS or other name resolution. A failed ping alone does **not** prove a host is down, because ICMP can be blocked.

**Evidence to add:** Replies, packet loss, latency and whether the hostname resolved.

## 3. `traceroute`: understanding the network path

**The question:** *Which routers appear between MintOS and the server?*

```bash
traceroute
traceroute 172.16.1.10
```

Traceroute sends probes with increasing Time to Live (TTL) values to reveal intermediate hops. Linux traceroute commonly uses UDP probes by default. An asterisk can mean a probe received no response; it is not proof of an attack or a broken network.

**Why analysts care:** The visible path helps narrow down connectivity faults and unexpected routing. The lab environment is isolated, so internet routes are not the objective.

**Evidence to add:** Hop addresses, response times and any unanswered probes.

## 4. `route` and `ip route`: reading the routing table

**The question:** *Where will Linux send packets for other networks?*

```bash
route -h
route
route -n
ip route
```

A routing table contains destinations, gateways and interfaces. The **default route** is used when no more-specific route matches. In the older `route` output, `U` means the route is up and `G` indicates a gateway route. `route -n` uses numeric addresses instead of resolving names.

**Why analysts care:** A missing or unexpected route can cause failed connections or send traffic through the wrong gateway. `ip route` is the modern tool to prefer for most Linux troubleshooting.

**Evidence to add:** Default gateway, interface and routes to the lab networks.

## 5. `arp` and `ip neigh`: identifying local neighbours

**The question:** *Which MAC address is associated with a nearby IPv4 device?*

```bash
arp -h
arp
ping 192.168.0.50 -c 1
arp
man ip neigh
ip neigh show
```

ARP maps IPv4 addresses to MAC addresses on a local network. A ping can trigger neighbour discovery even when the remote host blocks ICMP Echo Replies. `ip neigh show` is the modern way to inspect neighbour entries, including their states.

The lab also demonstrates clearing the dynamic neighbour cache:

```bash
sudo ip neigh flush all
ip neigh show
```

**Why analysts care:** A changing IP-to-MAC mapping may be a useful clue during an ARP spoofing investigation, but changes also happen for legitimate reasons. Compare with known-good network records.

The guide includes an authorised discovery exercise against the isolated LAN:

```bash
nmap 192.168.0.0/24
```

This checks hosts/services within the specified lab range; it should not be described as solely an ARP-table refresh. Use network scanning only where you have permission.

**Evidence to add:** Neighbour table before and after communication, with observations about dynamic entries.

## 6. `whoami`, `getent`, `groups` and `id`: investigating accounts

**The question:** *Who am I, which accounts exist, and who has elevated access?*

On UbuntuSRV:

```bash
whoami
getent passwd
groups
id sysadmin
```

- `whoami` displays the current effective username.
- `getent passwd` lists account records from the configured identity databases.
- `groups` shows group membership.
- `id sysadmin` shows the account's UID, primary GID and groups.

A passwd record contains seven colon-separated fields: username, password placeholder, UID, GID, comment, home directory and login shell. The `x` placeholder normally means password hashes are stored separately, often in `/etc/shadow`.

The lab demonstrates creating a sample user:

```bash
sudo useradd fred
sudo passwd fred
getent passwd fred
```

Set a lab-only password when prompted. **Do not reuse example passwords or publish them.** User creation does not by itself grant sudo access; review actual group membership and sudo policy. UID ranges vary by distribution and configuration, so avoid treating a particular UID as definitive proof of a human user.

**Why analysts care:** Unexpected accounts or privileged group membership may warrant further investigation. Check whether an account is authorised before labelling it malicious.

**Evidence to add:** Sample user record and `id` output, redacting sensitive details.

## 7. SSH and `who`: identifying current sessions

**The question:** *Who is connected to the Linux server right now, and from where?*

The lab creates authorised SSH sessions to UbuntuSRV from WinOS (PuTTY) and MintOS. From a Linux terminal, the general form is:

```bash
ssh sysadmin@172.16.1.10
```

SSH encrypts remote sessions. Before accepting a new server's host key, verify its fingerprint using a trusted reference; do not automatically trust an unexpected key warning.

On UbuntuSRV, inspect current sessions:

```bash
who
```

Output may include username, terminal, login time and remote source address. `tty` commonly refers to a local terminal, while `pts` is a pseudoterminal and can also occur in local terminal applications, so do not assume every `pts` session is remote without checking the source information.

**Why analysts care:** An unfamiliar account, unusual source address or unexpected session time can prompt further investigation. Correlate with approved maintenance activity and authentication logs.

**Evidence to add:** Current sessions, terminal types and source addresses, with private details removed before publication.

## 8. `last`: reviewing login history

**The question:** *Which sessions were recorded previously?*

```bash
man last
last
last > last.txt
nano last.txt
```

`last` reads available login history records (traditionally `/var/log/wtmp`) and can show usernames, terminals, source hosts, session times and system reboot entries. `>` saves the displayed output to a file; `nano` opens it for review. Use **Ctrl+X** to leave nano.

**Why analysts care:** Login history can support an investigation into unusual access, but logs may be rotated, incomplete or tampered with. They are one evidence source, not the whole story.

**Evidence to add:** Redacted session records and a short explanation of any unexpected activity.

## A practical SOC-style investigation

**Scenario:** A Linux server is reported as intermittently unreachable, and an unfamiliar login is suspected.

1. Use `ip a` and `ip route` to verify addressing and routing.
2. Use `ping` and `traceroute` to investigate reachability and path.
3. Use `ip neigh show` to check local neighbour resolution.
4. Use `who` to review active sessions.
5. Use `last` to examine historical sessions.
6. Use `getent passwd` and `id` to understand relevant account identities and privileges.
7. Document what was **observed**, what remains **uncertain**, and what additional logs would be needed.

## My results tracker

| Activity | Evidence to collect | Status |
| --- | --- | --- |
| Interfaces and DHCP | Before/after address output | Not yet evidenced |
| Ping | Packet loss and RTT | Not yet evidenced |
| Traceroute | Hops and timeouts | Not yet evidenced |
| Routing | Default route and gateway | Not yet evidenced |
| ARP / neighbours | Neighbour entries | Not yet evidenced |
| Accounts | `getent`, `groups`, `id` | Not yet evidenced |
| Active logins | `who` output | Not yet evidenced |
| Login history | Redacted `last.txt` | Not yet evidenced |

## Key takeaways

- Network troubleshooting starts with **addressing, routing and reachability**.
- Neighbour tables connect **IP addresses and link-layer identities**.
- Account and session tools help investigate **identity and access**.
- A command result is an **observation**, not automatic proof of compromise.
- Strong lab documentation explains **what was tested, why it matters, what was observed and what remains unknown**.

## Attribution

Original educational notes informed by *Network Development Group, CompTIA CySA+ Lab 04: Linux Command Line Tools*, document version 2022-10-10. The original lab material belongs to its respective rights holder. This README is an independently written explanation and should be supplemented with my own authorised evidence rather than copied lab screenshots.
