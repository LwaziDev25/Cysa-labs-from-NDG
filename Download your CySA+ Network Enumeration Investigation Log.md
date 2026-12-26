# CompTIA CySA+ | Lab 01: Network Enumeration

**Investigator:** Lwazi  
**Documentation date:** 26 December 2026  
**Evidence status:** Notes based on the learner's descriptions and lab excerpts. Actual command outputs and screenshots have not yet been supplied.  

> This log records only the work described in our conversation. Do not treat suggested commands or illustrative scenarios as completed tests. Add original screenshots and sanitised outputs from your own authorised lab. Do not reproduce proprietary lab instructions.

## Investigation 01: Identifying the pfSense firewall

**Objective:** Understand the role of pfSense in the lab network.

**System:** pfSense router/firewall.

**Steps documented**
1. Identified pfSense as the router/firewall referenced in the lab.
2. Connected the routing-table discussion to the stated default gateway `192.168.0.1`.

**Finding:** The supplied lab excerpt identifies `192.168.0.1` as the default gateway connecting to the pfSense router. No firewall configuration screenshot or output has been supplied.

**Technical explanation:** pfSense can route traffic between networks and filter traffic according to firewall rules. A gateway is a next hop, not necessarily the final destination.

**Security relevance:** Firewall configuration and logs can help explain permitted or blocked traffic.

**Evidence to add:** pfSense interface addressing and relevant rule screenshot (with sensitive information removed).

**Status:** Concept documented; configuration not verified.

## Investigation 02: Routing-table inspection

**Objective:** Understand how a device selects routes and its default gateway.

**System:** The lab device running `netstat` (operating system not confirmed from the excerpt alone).

**Command mentioned:**

```text
netstat -r
```

**Steps documented**
1. Reviewed the lab explanation of the `netstat` routing-table command.
2. Identified destination, interface, metric and gateway as fields to interpret.
3. Noted the lab's stated default gateway of `192.168.0.1`.

**Finding:** The instructions state that the device's default route points to `192.168.0.1`. The actual `netstat -r` output has not been shared.

**Technical explanation:** A default route is used when no more specific route matches the destination. Metrics help choose among otherwise comparable routes.

**Security relevance:** Routing tables help investigate network paths and connectivity problems.

**Evidence to add:** Full `netstat -r` output and the interface associated with the default route.

**Status:** Lab-described result; not independently verified.

## Investigation 03: Firewall IP address discrepancy

**Objective:** Determine whether the configured firewall rule matches the address referenced later in the lab.

**Systems:** pfSense and the relevant workstation(s).

**Steps documented**
1. Learner reported allowing `192.168.0.60` in a firewall rule.
2. Learner noticed subsequent instructions refer to `192.168.0.50`.
3. Identified a need to check whether the configured address is a source or destination and which host owns each address.

**Finding:** The two addresses differ. Their roles, subnet masks and the rule's full matching conditions are not yet confirmed.

**Technical explanation:** A host-specific rule matching one address does not automatically match the other. Whether traffic is affected depends on rule direction, interface, source/destination, protocol and any other applicable rules.

**Next verification steps**
1. Inspect the rule's interface, action, source, destination and protocol in pfSense.
2. Check the workstation's IP configuration, for example with `ipconfig` on Windows or `ip addr` on Linux.
3. Compare the actual addresses and rule with the intended lab task before changing settings.

**Security relevance:** Incorrect rule targets can lead to unintended access or blocked legitimate traffic.

**Evidence to add:** Sanitised firewall rule screenshot and host IP configuration.

**Status:** Open finding; no rule change documented.

## Investigation 04: Local privileges versus remote access

**Objective:** Distinguish elevated local permissions from access to a different machine.

**System:** Linux / MinOS (exact OS details not confirmed).

**Commands discussed (not confirmed executed):**

```bash
sudo ls /root
ssh username@192.168.0.50
```

**Steps documented**
1. Asked whether `sudo` can be used to inspect another person's PC.
2. Clarified that `sudo` elevates permissions for authorised commands on the system where it runs.
3. Discussed SSH as a separate remote-access mechanism requiring authorisation and authentication.

**Finding:** No remote access attempt or successful connection has been reported.

**Security relevance:** Privilege management and remote authentication are distinct access controls. Use only authorised lab systems.

**Evidence to add:** Only if a permitted exercise actually tests these commands.

**Status:** Conceptual discussion only.

## Investigation 05: Switching between MinOS, WinOS and pfSense

**Objective:** Understand why network enumeration involves different hosts and platforms.

**Systems:** MinOS, WinOS and pfSense, as named by the learner.

**Steps documented**
1. Learner reported switching among the three systems.
2. Discussed their likely roles: Linux-based workstation, Windows workstation and firewall/router.
3. Compared possible host-side network checks with firewall-side policy checks.

**Finding:** The learner is using multiple named systems in the lab. Their exact topology, IP assignments and whether they are virtual machines have not been confirmed.

**Technical explanation:** Each host has its own network settings and perspective. A router/firewall can provide a different view of traffic and policy. Traffic between hosts on the same subnet may not traverse the router.

**Security relevance:** Cross-system investigation helps correlate routing, connectivity and filtering behaviour.

**Evidence to add:** Network topology, system screenshots and actual command results for each host.

**Status:** Concept documented; topology unverified.

---

## Template for each new investigation

### Investigation NN: [Title]
- **Objective:**
- **System and IP (if confirmed):**
- **Step 1:**
- **Command/action:**
- **Actual output or screenshot:**
- **Finding (supported by evidence):**
- **Interpretation:**
- **Security relevance:**
- **Challenge / resolution:**
- **Lesson learnt:**
- **Status:** Confirmed / In progress / Concept only

## Evidence and publication checklist
- Record the command exactly as executed and preserve relevant output.
- Clearly label examples and unverified assumptions.
- Remove credentials, tokens, private identifiers and other sensitive details.
- Publish only original observations and screenshots that are permitted by the lab provider.
