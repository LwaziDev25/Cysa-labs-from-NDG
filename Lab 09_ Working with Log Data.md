# Lab 09: Working with Log Data

**Course:** NDG CySA+  
**Platform:** NDG Online  
**Lab status:** Documentation template; findings require validation against my own lab evidence  
**Author:** LwaziDev25

## 1. Overview

This lab explores how system, network, and security logs can support cybersecurity monitoring and incident investigation. Logs provide records of events that analysts can correlate to identify unusual activity, reconstruct timelines, and distinguish expected operations from potential threats.

This document is an original learning record, not a reproduction of the course manual. Sections marked **[Complete after lab]** must be updated with observations and evidence from my session.

## 2. Learning Objectives

- Identify relevant log sources and the events they capture.
- Read timestamps, event types, source and destination addresses, and outcome fields.
- Filter logs to isolate events of interest.
- Correlate entries across systems and create a defensible event timeline.
- Assess whether observed events warrant investigation or escalation.
- Document findings with evidence, limitations, and recommendations.

## 3. Lab Environment

The NDG lab workspace displays these machines:

| Machine | Potential role in log analysis | Actual use in this lab |
|---|---|---|
| MintOS | Linux workstation and event source | [Complete after lab] |
| pfSense | Firewall/network event source | [Complete after lab] |
| UbuntuSRV | Server-side event source | [Complete after lab] |
| WinOS | Windows event source | [Complete after lab] |

> The roles above are possible analytical uses, not claims that a specific task was performed or a particular log was available.

## 4. Approach and Activities

### Activity A: Identify available log sources

1. Record the system and log viewer used: **[Complete after lab]**.
2. Note the log category, file name, or event channel: **[Complete after lab]**.
3. Record the time range and timezone shown: **[Complete after lab]**.
4. Describe the event fields available (timestamp, host, user, IP, action, result): **[Complete after lab]**.

**Evidence:** `screenshots/01-log-source.png` (add your own screenshot).

### Activity B: Examine and filter events

1. Define the question being investigated: **[Complete after lab]**.
2. Specify filters or search terms applied: **[Complete after lab]**.
3. Record relevant entries with sensitive details redacted: **[Complete after lab]**.
4. Explain why these entries matter: **[Complete after lab]**.

**Evidence:** `screenshots/02-filtered-events.png`.

### Activity C: Correlate events and verify findings

1. Compare timestamps using a consistent timezone.
2. Check whether multiple entries describe one action or separate events.
3. Compare source and destination details, event outcomes, and host context.
4. Note alternative benign explanations and missing evidence.
5. Record the final assessment: **[Complete after lab]**.

**Evidence:** `screenshots/03-correlation.png`.

## 5. Detailed Findings and Analysis

The following are **investigation prompts**, not confirmed findings from this lab. Replace them with evidence-backed results after reviewing your own logs.

### Finding 01: Authentication activity

**Question:** Do the logs show failed sign-ins, successful sign-ins, or unusual sequences?

- **Evidence source:** [System / log name / event identifier]
- **Time window and timezone:** [Start to end]
- **Observed pattern:** [Number and sequence of events, if confirmed]
- **Affected account or host:** [Redacted identifier]
- **Analysis:** Repeated failures may indicate an incorrect password, an outdated stored credential, a misconfigured service, or attempted unauthorised access. A later successful sign-in can be relevant, but is not proof of compromise by itself. Assess frequency, originating system, account context, and known user activity before drawing a conclusion.
- **Security significance:** Authentication anomalies may warrant investigation when they deviate from expected behaviour, especially alongside other suspicious events.
- **Validation needed:** [Check expected user activity, related logs, and source details]
- **Assessment:** [Benign / Suspicious / Inconclusive / Not observed]
- **Confidence:** [Low / Medium / High, with reason]
- **Recommended follow-up:** Review associated authentication events and escalate only if supported by evidence.

### Finding 02: Firewall traffic and rule actions

**Question:** Were connections allowed or blocked, and did the results match the expected security policy?

- **Evidence source:** [pfSense or other network log, if used]
- **Time window and timezone:** [Complete after lab]
- **Source / destination / protocol / port:** [Redacted values]
- **Rule action and identifier:** [Allow or block; rule reference]
- **Analysis:** A blocked connection may demonstrate a rule functioning as intended rather than an attack. Repeated blocks, unexpected destinations, or unusual ports become more meaningful when correlated with host behaviour and approved traffic patterns. Allowed traffic also requires context: a permitted connection is not necessarily safe.
- **Security significance:** Network logs can help identify policy violations, exposure, or connectivity problems.
- **Validation needed:** Compare the rule, asset role, expected application traffic, and any corresponding host events.
- **Assessment:** [Expected / Unexpected / Inconclusive / Not observed]
- **Confidence:** [Low / Medium / High, with reason]
- **Recommended follow-up:** Confirm policy intent before proposing a rule change.

### Finding 03: System or service events

**Question:** Do host logs indicate service failures, configuration changes, restarts, or other events relevant to the investigation?

- **Evidence source:** [Windows/Linux log and event details]
- **Time window and timezone:** [Complete after lab]
- **Observed event:** [Complete after lab]
- **Analysis:** A service restart or error may be routine maintenance, an operational issue, or part of a broader incident. Interpretation depends on timing, process or service identity, change records, and associated authentication or network activity. Avoid treating a single event as proof of malicious intent.
- **Security significance:** Host events can explain why traffic or access patterns changed and can help build a timeline.
- **Validation needed:** Compare surrounding entries and expected system activity.
- **Assessment:** [Benign / Suspicious / Inconclusive / Not observed]
- **Confidence:** [Low / Medium / High, with reason]
- **Recommended follow-up:** Correlate with other available logs and document any gaps.

### Finding 04: Logging quality and visibility

**Question:** Are there missing fields, inconsistent timestamps, gaps in coverage, or insufficient detail to reach a conclusion?

- **Evidence source:** [Complete after lab]
- **Observed limitation:** [Complete after lab]
- **Analysis:** Incomplete logging can prevent reliable attribution and event reconstruction. Timezone differences, unsynchronised clocks, missing source addresses, or short retention windows can create misleading timelines. These are visibility limitations, not necessarily signs of an attack.
- **Security significance:** Reliable incident analysis depends on accurate, sufficiently detailed records.
- **Validation needed:** Check log settings, time synchronisation, retention, and available event sources.
- **Assessment:** [Adequate / Limited / Inconclusive / Not assessed]
- **Recommended follow-up:** Suggest improved coverage only where a documented gap exists.

## 6. Evidence Register

| ID | Log source | Timestamp (with timezone) | Event / observation | Screenshot or note | Interpretation |
|---|---|---|---|---|---|
| E01 | [Source] | [Time] | [Observed fact] | [Evidence path] | [Reasoned interpretation] |
| E02 | [Source] | [Time] | [Observed fact] | [Evidence path] | [Reasoned interpretation] |
| E03 | [Source] | [Time] | [Observed fact] | [Evidence path] | [Reasoned interpretation] |

## 7. Findings Summary

| Finding | Confirmed? | Severity / priority | Evidence | Next action |
|---|---|---|---|---|
| Authentication activity | [Yes/No/Not assessed] | [Based on context] | [E-ID] | [Action] |
| Firewall traffic | [Yes/No/Not assessed] | [Based on context] | [E-ID] | [Action] |
| System/service events | [Yes/No/Not assessed] | [Based on context] | [E-ID] | [Action] |
| Logging visibility | [Yes/No/Not assessed] | [Based on context] | [E-ID] | [Action] |

**Overall conclusion:** [State what the evidence establishes, what remains uncertain, and whether escalation is warranted.]

## 8. Challenges and Troubleshooting

- **Challenge encountered:** [Complete after lab]
- **Impact on analysis:** [Complete after lab]
- **Steps taken:** [Complete after lab]
- **Resolution or remaining limitation:** [Complete after lab]

## 9. Skills Practised

Log interpretation, event filtering, timeline building, cross-source correlation, evidence handling, and security reporting. Retain only skills actually practised during the session.

## 10. Lessons Learned and Reflection

[Explain which log fields were most useful, how context changed your interpretation, and what you would investigate differently next time.]

## 11. Conclusion

Working with log data is a key part of security operations because an event's meaning depends on its context. This lab record will be completed using actual observations and evidence, with clear separation between facts, interpretations, and unresolved questions.

## 12. Screenshots

Store original, permitted screenshots in a `screenshots/` folder and reference them here. Remove credentials, tokens, personal data, and other sensitive information before publishing.

## Disclaimer

These are original personal learning notes for an authorised training environment. They do not reproduce restricted NDG lab instructions or claim that unverified activities or findings occurred.
