# CySA+ Lab 03: Windows Command-Line Tools

> **Educational walkthrough and learning journal** | CompTIA CySA+ | Windows Server lab

## Why this lab matters

A security analyst does not always need a specialised scanner. Windows includes commands that help answer basic investigation questions: *What is my IP address? Can I reach the gateway? Which path does traffic take? What devices have I contacted? Which account and permissions am I using?* These checks help distinguish connectivity problems from suspicious activity and provide evidence for incident reports.

**Evidence status:** This document explains the activities in the lab guide. No screenshots or command outputs from my own Lab 03 session have been provided yet, so the exercises below are **planned/not independently verified**, not claims of completed work. Add real output and screenshots as you perform each task.

## Lab environment and boundaries

- **WinOS:** Windows Server 2019, the command-line workstation (lab reference IP `192.168.0.50`).
- **pfSense:** Gateway/firewall, with LAN address `192.168.0.1`.
- **MintOS:** Another LAN host (`192.168.0.60`) for name-resolution and neighbour tests.
- **UbuntuSRV:** DMZ host (`172.16.1.10`) for route tracing.
- **Scope:** An authorised, isolated NDG training environment. These addresses and interface names are lab-specific.

> **Safety note:** DHCP changes, route deletion and static ARP entries can break connectivity. Perform configuration-changing commands only inside the assigned lab VM, record the initial settings, and avoid applying them to your everyday computer or a production network.

## 1. `ipconfig`: understand your network configuration

**Question answered:** *How is this Windows machine connected to the network?*

```cmd
ipconfig /?
ipconfig
ipconfig /all
```

- `ipconfig /?` displays help and available switches.
- `ipconfig` shows addresses, subnet masks and default gateways for adapters.
- `ipconfig /all` adds adapter details such as MAC address, DNS servers and whether DHCP is enabled.

**Key concepts:** An **IP address** identifies an interface on an IP network. A **subnet mask** identifies the local network portion. A **default gateway** forwards traffic destined outside the local network. **DHCP** automatically leases network configuration; a **static address** is configured manually.

The guide then changes the lab adapter to DHCP and demonstrates releasing and renewing a lease:

```cmd
netsh interface ip set address "ethernet0" dhcp
ipconfig /release
ipconfig /renew
```

**Why do this?** To see how an endpoint obtains or loses its network settings, a useful troubleshooting skill when a host unexpectedly loses connectivity. **Check:** Compare `ipconfig /all` before and after; note DHCP status, address and gateway. A lease release can temporarily remove network access.

**My evidence:** _Add screenshot/output and note whether DHCP was enabled._

## 2. `ping`: test reachability and latency

**Question answered:** *Can my machine communicate with a particular destination?*

```cmd
ping /?
ping 192.168.0.1
ping 192.168.0.1 -n 6
ping 192.168.0.1 -t
```

The default Windows ping sends four ICMP Echo Requests. `-n 6` sends six; `-t` continues until stopped with **Ctrl+C**. Replies may show round-trip time in milliseconds, which gives a simple indication of latency.

```cmd
ping mintos -n 1
ping mintos -n 1 -4
```

`-4` requests IPv4. Comparing a hostname test with an IP-address test helps investigate name resolution. **Important:** A failed ping does not prove the host is offline; firewalls may block ICMP.

**Security relevance:** Check whether an endpoint can reach its gateway, identify unexpected network failures and collect basic network evidence.

**My evidence:** _Record packet loss, approximate round-trip time and whether the name resolved._

## 3. `tracert`: see the route to a destination

**Question answered:** *Which network hops appear between this machine and the target?*

```cmd
tracert /?
tracert 172.16.1.10
```

`tracert` sends probes with increasing **Time to Live (TTL)** values. Routers that decrement TTL to zero can return responses, revealing intermediate hops. Each line represents a hop and usually shows three probe timings.

**Why it matters:** If a destination is unreachable, the visible route can help narrow down where communication stops. Some routers do not respond to probes, so asterisks do not automatically mean failure or compromise.

**My evidence:** _Note the gateway, visible hops and any timeouts._

## 4. `route`: inspect how Windows forwards packets

**Question answered:** *Where will Windows send traffic for a given network?*

```cmd
route
route print
```

The routing table lists destinations, subnet masks, gateways, interfaces and metrics. `0.0.0.0/0` represents the **default route**, used when no more-specific route matches. An **On-link** route refers to a directly connected network. A metric helps choose between otherwise comparable routes; route specificity also matters.

The guide demonstrates adding a route to the DMZ and replacing the default route:

```cmd
route add 172.16.1.0 mask 255.255.255.240 192.168.0.1
route delete 0.0.0.0 mask 0.0.0.0 192.168.0.1
route add 0.0.0.0 mask 0.0.0.0 192.168.0.1 -p
route print
```

- `add` creates a route; `delete` removes one; `print` shows the table.
- `-p` makes an added route persistent across restarts.
- **Caution:** Removing the default route may immediately disrupt access. Confirm the original gateway and use only the assigned lab environment.

**Security relevance:** Investigate unexpected traffic paths, incorrect gateways or route changes that could redirect traffic.

**My evidence:** _Record before/after route entries and whether the default route was restored._

## 5. `arp`: connect IPv4 addresses to local MAC addresses

**Question answered:** *Which local network hardware addresses does Windows associate with IPv4 neighbours?*

```cmd
arp
arp -a
arp -d *
arp -a
```

**ARP (Address Resolution Protocol)** resolves local IPv4 neighbours to MAC addresses. The ARP cache stores learned mappings. `arp -a` displays entries; `arp -d *` clears dynamic entries, which may require elevated privileges.

The lab then uses `netsh interface ipv4 add neighbors` to create static neighbour mappings for MintOS and the gateway. These mappings are **specific to the lab's adapter and MAC addresses** and must not be copied into another environment without checking them.

**Why it matters:** An unexpected change in an IP-to-MAC mapping can be a troubleshooting clue and may warrant investigation for ARP spoofing. It is not proof of an attack by itself.

**My evidence:** _Compare dynamic and static entries, interface names and neighbour addresses._

## 6. `whoami`: inspect the current security identity

**Question answered:** *Which account is running this command, and what rights does it have?*

```cmd
whoami /?
whoami
whoami /all
whoami /all /fo csv > Desktop\Whoami.csv
```

- `whoami` displays the current account identity.
- `whoami /all` displays identity, security groups, privileges and other access-token details.
- `/fo csv` formats the output as CSV; `>` redirects it to a file.

**Key concept:** A Windows **access token** describes the security context of a logged-in user or process, including group membership and privileges. Reviewing this information helps analysts understand why a process can access certain resources. `whoami` does **not** by itself show login history or enumerate all local users.

**Security relevance:** Validate the current identity, examine privilege assignments and preserve a snapshot for investigation. Review the exported CSV for sensitive identity details before sharing publicly.

**My evidence:** _Record the account, relevant groups and privileges; redact sensitive details before publication._

## How the tools work together: a mini investigation

Imagine a Windows workstation cannot reach a DMZ server:

1. Run `ipconfig /all` to check the workstation's address, gateway and DNS configuration.
2. Ping the local gateway to test basic reachability.
3. Use `tracert` to inspect the visible path towards the server.
4. Run `route print` to check whether traffic is directed through the intended gateway.
5. Inspect `arp -a` for local neighbour mappings.
6. Use `whoami /all` if access or permissions may be relevant.

**Lesson:** No single command proves the cause. Combine outputs, timestamps and context before drawing a conclusion.

## Results and reflection template

| Activity | What to record | Status |
| --- | --- | --- |
| IP configuration | Address, gateway, DNS, DHCP state | Not yet evidenced |
| Ping | Replies, packet loss, RTT | Not yet evidenced |
| Traceroute | Hops and timeouts | Not yet evidenced |
| Routes | Default route, new/removed entries | Not yet evidenced |
| ARP | Dynamic/static mappings | Not yet evidenced |
| WHOAMI | Identity, groups, privileges, CSV export | Not yet evidenced |

### What I should be able to explain afterwards

- The difference between **IP addressing**, **reachability**, **routing**, **neighbour resolution** and **user permissions**.
- Why command output needs context and should not be treated as proof of compromise.
- How to preserve evidence without exposing credentials, internal secrets or restricted course materials.

## Source and attribution

This is an **original educational explanation** informed by *Network Development Group, CySA+ Lab 03: Windows CLI Tools*, document version 2022-10-10, and not a reproduction of its manual. The examples use the training environment described there. Screenshots and actual results should be added only from my own authorised work, subject to the lab provider's sharing terms.
