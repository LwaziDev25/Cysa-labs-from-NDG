# CySA+ Lab 19: Creating and Testing IDS/IPS Rules with Snort

**GitHub portfolio walkthrough | pfSense | Snort | Network intrusion detection | Custom signatures**

> **Documentation status:** Educational walkthrough based on NDG CySA+ Lab 19. Results below are **expected lab results**, not independently verified personal findings. Replace them with your own sanitized screenshots and observations after performing the lab. Perform all traffic tests only in an isolated, authorized environment.

## 1. Project overview

This exercise explores network intrusion detection and prevention using **Snort** on a **pfSense** firewall. It covers rule updates, enabling rulesets, inspecting alerts, understanding Snort rule syntax, detecting a cross-site scripting (XSS) test against an intentionally vulnerable web application, and writing a custom rule to identify a high rate of TCP SYN traffic.

### Learning objectives

- Explain the differences between IDS and IPS.
- Configure Snort rule sources and update schedules.
- Enable a web-server detection ruleset on the WAN interface.
- Generate and investigate an XSS detection in a controlled lab.
- Read a Snort rule header and its options.
- Create a custom SYN-traffic detection rule and validate the alert.
- Document evidence and assess detection limitations.

## 2. Background concepts

### IDS versus IPS

| Technology | Main role | Example |
|---|---|---|
| **IDS** | Detects suspicious traffic and raises alerts. | Snort logs an XSS-related HTTP request. |
| **IPS** | Detects and, when correctly configured inline or with blocking, can prevent traffic. | A prevention policy drops traffic matching a blocking rule. |

**Important:** A Snort `alert` rule does **not** prove traffic was blocked. In the screenshots for this lab, blocking mode is disabled on the interfaces. Detection and prevention must be evaluated separately.

### Detection approaches

- **Signature-based:** Matches recognizable packet or protocol patterns. Strong for known patterns but can miss variants.
- **Anomaly-based:** Looks for departures from normal traffic. May detect unfamiliar activity but can cause false positives.
- **Policy-based:** Flags or restricts traffic that violates defined organizational rules.

### Network topology

| System | Lab IP | Role |
|---|---|---|
| MintOS (Linux Mint) | `192.168.0.60` | pfSense administration workstation |
| pfSense | `192.168.0.1`, `172.16.1.1`, `203.0.113.1` | Firewall with Snort |
| UbuntuSRV | `172.16.1.10` | Intentionally vulnerable BodgeIt web app |
| Kali Linux | `203.0.113.2` | Authorized test client |
| WinOS | `192.168.0.50` | Additional lab host |
| AlienVault OSSIM | `172.16.1.2` | Additional monitoring host |

The topology separates an **external** segment (`203.0.113.0/29`), a **DMZ** (`172.16.1.0/28`) and an **internal** segment (`192.168.0.0/24`). The lab uses example/documentation IP space for the external segment.

The guide contains shared lab passwords. Do not publish them, real credentials, API tokens or Snort subscription codes in GitHub.

## 3. Task 1: Access Snort on pfSense

1. Start MintOS and sign in with the training account.
2. Open Firefox and visit `192.168.0.1`.
3. Log in to pfSense using the credentials supplied in the lab environment.
4. Select **Services > Snort**.
5. Confirm the **Snort Interfaces** page is displayed.

**Why:** pfSense hosts the Snort package, and its interface provides the rule, alert and sensor configuration used throughout the exercise.

**Expected result:** The Snort interface list shows WAN, OPT1 and LAN entries.

## 4. Task 2.1: Configure Snort rule updates

Navigate to **Services > Snort > Global Settings**.

### Rule sources

| Option | Lab selection | Meaning |
|---|---|---|
| Snort VRT/Subscriber Rules | Disabled | Subscriber or registered-user rules are not used in this exercise. |
| Snort GPLv2 Community Rules | Enabled | Enables the community ruleset option. |
| Emerging Threats ET Open | Enabled | Enables the free ET Open signature source. |
| Emerging Threats ET Pro | Disabled | Paid ET Pro rules are not used. |
| OpenAppID | Enabled | Supports application identification. |
| AppID Open Text Rules | Enabled | Enables the related open-text rule option. |

**Why multiple rulesets?** Different rule sources cover different protocols, applications and attack patterns. Enabling a source does not automatically mean every rule within it is active on every interface.

### Update settings

1. Set **Update Interval** to **1 DAY**.
2. Set **Update Start Time** to the virtual machine's displayed local time plus five minutes, in 24-hour format.
3. Leave **Hide Deprecated Rules Categories** unchecked.
4. Leave **Disable SSL Peer Verification** unchecked.
5. Set **Remove Blocked Hosts Interval** to **1 HOUR**.
6. Leave **Remove Blocked Hosts After Deinstall** and **Keep Snort Settings After Deinstall** checked.
7. Leave **Startup/Shutdown Logging** unchecked.
8. Save.

**Explanation:** Daily updates help maintain signature coverage. SSL peer verification should generally remain enabled so update sources can be authenticated. A one-hour blocked-host interval matters only where blocking is actually configured.

**Lab limitation:** This training environment has no internet access, so it cannot download new signatures. The **Updates > Force Update** workflow is described for connected environments but is not completed in the offline lab.

## 5. Task 2.2: Activate and inspect Snort rules

1. Return to **Snort Interfaces**.
2. Click the pencil/edit icon for **WAN (vmx2)**.
3. Open **WAN Categories**.
4. Enable `emerging-web_server.rules`.
5. Save the changes.
6. Open **WAN Rules**.
7. Choose **Active Rules** from **Category Selection**.
8. Review the rule list and click a **SID** to inspect its text.

### GID and SID

- **GID (Generator ID):** Identifies the component that generated an alert. The lab's standard Snort rule example uses GID `1`.
- **SID (Signature ID):** Identifies a particular rule. It is useful for locating the rule responsible for an alert.
- **Revision (`rev`):** Identifies a rule's version.

**Why:** Analysts should be able to trace an alert back to the detection logic that fired. This helps determine whether an alert is meaningful, overly broad or a false positive.

## 6. Task 2.3: Detect an XSS test against BodgeIt

### 6.1 Prepare Snort alert monitoring

1. Open **Services > Snort > Alerts**.
2. Select **WAN (vmx2)** under **Interfaces to Inspect**.
3. Enable **Auto-Refresh View** and save.
4. Clear the existing alert log **only if it is safe to discard prior training entries**.

**Why clear the log?** Starting with an empty training log makes it easier to associate a new alert with the test you perform. In a real incident, preserve evidence rather than deleting it.

### 6.2 Allow traffic to the training web server

1. Open **Firewall > Rules** on pfSense.
2. Add a WAN rule at the top of the applicable rule list.
3. Configure the destination address as `172.16.1.10`.
4. Configure the destination TCP port as `8080` (from and to).
5. Save and select **Apply Changes**.
6. Confirm Snort is enabled on WAN.

**Why:** The test client must be able to reach the BodgeIt web server on TCP port 8080. In production, firewall exposure should be limited to authorized sources and required services.

### 6.3 Start the intentionally vulnerable application

On the UbuntuSRV VM, run the pre-provisioned BodgeIt container:

```bash
sudo docker run --detach --rm -p 8080:8080 -i -t psiinon/bodgeit
```

**Command breakdown:**

| Option | Meaning |
|---|---|
| `--detach` | Run the container in the background. |
| `--rm` | Remove the container when it stops. |
| `-p 8080:8080` | Map host TCP port 8080 to container port 8080. |
| `-i -t` | Allocate interactive terminal behavior. |
| `psiinon/bodgeit` | Training image used by the guide. |

**Security:** BodgeIt is deliberately vulnerable. Run it only on an isolated lab network, never as a public internet service.

### 6.4 Perform the authorized XSS test

On Kali, open the lab web application:

`http://172.16.1.10:8080/bodgeit/`

Select **Search** and enter the following harmless proof-of-concept in the search field:

```html
<script>alert('Lab XSS test')</script>
```

Submit the search.

**Expected application result:** A browser alert dialog appears if the application reflects the input into executable HTML/JavaScript without appropriate encoding.

**What is XSS?** Cross-site scripting occurs when attacker-controlled input is treated as executable browser content. A simple alert dialog demonstrates script execution in the vulnerable page; it does not demonstrate data theft or account compromise.

### 6.5 Investigate the Snort alert

1. Return to MintOS.
2. Open **Services > Snort > Alerts**.
3. Review the WAN alert entries.
4. Record the timestamp, source IP, destination IP, destination port, rule message and **GID:SID**.

**Expected result:** An ET web-server rule flags a possible cross-site scripting attempt. The guide's example uses **GID:SID `1:2009714`**, with destination `172.16.1.10:8080`.

**Analyst interpretation:** The alert shows that traffic matched a detection signature. It does not prove exploitation succeeded or that the firewall blocked it. In this exercise, the browser popup provides separate evidence that the vulnerable application executed the test script.

## 7. Task 2.4: Read and explain the XSS Snort rule

Navigate to **Snort Interfaces > WAN Rules > Active Rules**, then use the browser's Find function to locate **SID `2009714`**. Click the SID to view its rule text.

### Rule structure

A Snort rule generally has a **header** followed by **options**:

```text
[action] [protocol] [source IP] [source port] -> [destination IP] [destination port] (options;)
```

For the XSS rule described in the guide, the header concepts are:

| Element | Lab example | Meaning |
|---|---|---|
| Action | `alert` | Generate an alert on a match. |
| Protocol | `tcp` | Inspect TCP traffic. |
| Source | `$EXTERNAL_NET` | Traffic from the configured external-network variable. |
| Source port | `any` | Any source port. |
| Direction | `->` | Source to destination. |
| Destination | `$HTTP_SERVERS` | Configured HTTP server addresses. |
| Destination port | `$HTTP_PORTS` | Configured HTTP service ports. |

### Important options

- **`msg`:** Human-readable alert description.
- **`flow`:** Constrains the traffic direction or TCP session state.
- **`content`:** Matches specified bytes or text in inspected data.
- **`nocase`:** Makes a content match case-insensitive.
- **`http_uri`:** Focuses matching on the normalized HTTP request URI in the rule described by the guide.
- **`classtype`:** Classifies the alert, such as a web application attack.
- **`sid`:** Unique signature identifier.
- **`rev`:** Rule revision number.
- **`reference`:** Links a rule to supporting documentation.

The guide identifies the ET XSS signature with **SID `2009714`** and **revision `9`**. It looks for script-related content in web requests. Exact rule text may vary with the installed ruleset version.

**Why inspect the rule?** Understanding its matching logic helps explain why it fired and whether a benign request could trigger the same signature.

## 8. Task 2.5: Create a custom TCP SYN-rate detection rule

### 8.1 Understand a TCP SYN flood

A normal TCP connection uses a three-way handshake:

1. Client sends **SYN**.
2. Server replies **SYN-ACK**.
3. Client responds **ACK**.

A SYN flood sends many connection-initiation packets, potentially exhausting resources or connection-state capacity. Spoofed source addresses may make responses go to hosts that never complete the handshake.

**Important limitation:** High SYN volume can also occur during legitimate traffic bursts or load testing. A detection alert requires context.

### 8.2 Add the custom rule

In pfSense, open **Snort Interfaces > WAN Rules** and select **`custom.rules`**.

The guide provides a custom rule with the following essential settings:

```snort
alert tcp any any -> 203.0.113.1 any (msg:"TCP SYN flood"; flow:stateless; flags:!A; detection_filter:track by_dst, count 70, seconds 10; sid:2000003;)
```

Save the rule, then start or restart Snort on the WAN interface.

### Rule explanation

| Component | Meaning |
|---|---|
| `alert tcp` | Generate an alert for matching TCP traffic. |
| `any any` | Accept any source IP and source port. |
| `-> 203.0.113.1 any` | Target the pfSense WAN address on any destination port. |
| `msg:"TCP SYN flood"` | Alert label. |
| `flow:stateless` | Do not require an established TCP session. |
| `flags:!A` | Match packets where the ACK flag is not set; this is **not** a SYN-only condition. |
| `detection_filter:track by_dst, count 70, seconds 10` | Rate threshold tracked per destination, intended to alert after more than 70 matches in 10 seconds. |
| `sid:2000003` | Custom signature identifier in the guide's rule text. |

**Detection caveat:** Because `flags:!A` means “ACK flag not set,” the rule is broader than an exact SYN-only detector. The rate threshold can also match other non-ACK TCP traffic. Validate the rule against benign and test traffic before relying on it in production.

**Source inconsistency:** The guide's custom rule text specifies **SID `2000003`**, but its final alert discussion says **SID `20000003`**. Use the SID shown in your saved rule and actual Snort alert rather than assuming both are the same.

### 8.3 Validate the rule safely

The training guide uses `hping3` from Kali to generate a high-rate stream of TCP SYN packets toward the pfSense WAN interface. Because this is a potentially disruptive denial-of-service simulation, conduct it **only within the isolated, explicitly authorized NETLAB environment**. Do not direct flood traffic at public or third-party systems.

Validation workflow:

1. Verify that the custom rule was saved and Snort is running on WAN.
2. Use the lab's approved traffic generator and test parameters on the isolated WAN segment.
3. Monitor **Services > Snort > Alerts** on MintOS.
4. Check whether the alert message, destination, timestamp and SID match your custom rule.
5. Stop the test promptly and confirm the lab network returns to normal.

**Expected result:** A custom `TCP SYN flood` alert appears after the matching traffic rate exceeds the rule threshold.

**Analyst caution:** This alert is a detection of a traffic pattern, not proof that a target was unavailable. Confirm packet rates, interface statistics and service availability separately.

## 9. Expected results and evidence

| Activity | Expected evidence | What it proves |
|---|---|---|
| Configure rule sources | Saved Global Settings | Rule-source options are configured. |
| Enable web-server rules | WAN Categories / Active Rules | Relevant signatures are enabled. |
| Run BodgeIt | Web page loads on port 8080 | Test application is reachable. |
| Submit XSS test | Browser alert dialog | The training application executed reflected script content. |
| Review Snort Alerts | XSS alert with GID:SID `1:2009714` | Traffic matched an XSS-related signature. |
| Inspect rule | SID `2009714` details | The detection logic can be reviewed. |
| Save custom rule | `custom.rules` entry | Custom detection logic is configured. |
| Run authorized SYN-rate test | `TCP SYN flood` alert | Matching traffic exceeded the configured rate threshold. |

These are **expected** results from the training manual, not claims of observed execution.

## 10. SOC analyst investigation approach

For each Snort alert:

1. **Identify the event:** Record timestamp, interface, source, destination, protocol and GID:SID.
2. **Review the signature:** Understand the header, content match, threshold and alert classification.
3. **Correlate with context:** Check firewall logs, web server logs, packet captures and authorized change/test records.
4. **Assess impact:** Did the application execute the payload? Was the service available? Was traffic blocked or merely logged?
5. **Decide and document:** Classify the finding, preserve evidence and recommend appropriate tuning or mitigation.

### Example defensive recommendations

- **For XSS:** Apply context-aware output encoding, input validation, secure templating and an appropriate Content Security Policy; retest after remediation.
- **For SYN floods:** Use appropriate SYN flood protections, rate controls and upstream mitigation where needed; tune thresholds using normal traffic baselines.
- **For Snort operations:** Keep rules current, review false positives, restrict management access and monitor sensor health.

## 11. Troubleshooting

| Symptom | Check |
|---|---|
| Cannot access pfSense | MintOS network connectivity and pfSense management IP `192.168.0.1`. |
| Rules not updating | The lab is offline; downloads are not expected to succeed. |
| No XSS alert | Snort WAN status, enabled web-server category, alert interface, app reachability and HTTP traffic path. |
| BodgeIt unavailable | Container status, TCP port 8080 mapping and firewall rule. |
| Custom alert missing | Saved `custom.rules`, Snort restart, destination IP, SID and whether the threshold was reached. |
| Too many alerts | Rule scope, false positives, threshold and test duration. |

## 12. Lab completion checklist

- [ ] Access pfSense and Snort.
- [ ] Configure rule-source selections and update settings.
- [ ] Enable the WAN web-server ruleset.
- [ ] Inspect Active Rules and a SID.
- [ ] Configure the lab firewall path to BodgeIt.
- [ ] Start the BodgeIt container.
- [ ] Run the authorized XSS proof-of-concept.
- [ ] Review and document the XSS alert.
- [ ] Explain the XSS rule header and options.
- [ ] Save the custom TCP SYN-rate rule.
- [ ] Validate the custom alert using authorized lab traffic.
- [ ] Stop the test and preserve sanitized evidence.

## 13. Portfolio evidence to add

Add **your own screenshots**, redacting sensitive data, for:

- pfSense Snort interface status.
- Enabled rule sources and WAN categories.
- BodgeIt running in the isolated lab.
- XSS test and corresponding Snort alert.
- SID `2009714` rule details.
- Custom rule configuration and resulting alert.
- A short analyst finding describing observed versus expected behavior.

Do not upload the proprietary lab PDF or its screenshots without appropriate permission. This README is an independently written explanatory walkthrough.

## 14. Source and attribution

- Network Development Group (NDG), **CySA+ Lab Series, Lab 19: Creating New Rules and Testing IDS/IPS Using Snort**, document version **2026-08-02**, copyright 2026.
- The manual maps this exercise to **CompTIA CySA+ CS0-002** objectives and uses an older pfSense/Snort training interface. Menu locations and ruleset availability may differ in other versions.

---

**Portfolio skills:** IDS/IPS, Snort signature analysis, pfSense firewall configuration, XSS detection, TCP traffic monitoring, alert triage and custom detection engineering.
