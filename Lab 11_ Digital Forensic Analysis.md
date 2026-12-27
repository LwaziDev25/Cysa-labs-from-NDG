# Lab 11: Digital Forensic Analysis

**Course:** NDG CySA+  
**Platform:** NDG Online  
**Author:** LwaziDev25  
**Status:** Technical report; case evidence not yet supplied

## 1. Executive Summary

Digital forensics is the disciplined identification, preservation, examination, analysis, and reporting of digital evidence. This report describes a defensible forensic workflow for the NDG CySA+ Lab 11 environment. The lab workspace identifies **Kali** as its available machine. No case image, tool output, or screenshots have been supplied, so specific artefacts and incident outcomes are not asserted.

**Case disposition:** Inconclusive pending examination of the actual evidence.

## 2. Scope and Objectives

- Preserve evidence integrity and document provenance.
- Determine the type and scope of the available digital evidence.
- Identify relevant file-system, metadata, and timeline artefacts.
- Evaluate potentially suspicious artefacts in context.
- Distinguish confirmed facts from hypotheses.
- Produce reproducible findings and appropriate recommendations.

## 3. Environment

| Component | Confirmed information | Role |
|---|---|---|
| Course | NDG CySA+ | Training programme |
| Lab | 11: Digital Forensic Analysis | Investigation exercise |
| Kali | Visible lab machine | Potential forensic workstation |
| Evidence image | Not visible in workspace | Must be established during lab |
| Analysis tools | Not confirmed | Record tool names and versions used |

## 4. Forensic Principles

### Evidence preservation

Digital evidence must be handled in a way that preserves its integrity and provenance. Document source, collection method, date, timezone, custody, storage location, and any hash values provided or calculated. Prefer examining a verified working copy rather than changing original evidence.

### Repeatability and validation

Record the tool, version, settings, commands or GUI actions, and resulting artefacts. Where possible, cross-check a significant finding using an independent method. A file name or timestamp alone rarely establishes intent.

### Limitations

Metadata may be incomplete or altered; deleted files may be partially overwritten; clock settings may be incorrect; and analysis tools can misinterpret unsupported formats. State such limitations before drawing conclusions.

## 5. Investigation Methodology

### Phase 1: Evidence intake

1. Identify the provided evidence and authorised scope.
2. Record evidence identifiers, source and collection context.
3. Record cryptographic hashes if the lab provides or permits them.
4. Preserve a clear record of analyst actions.

### Phase 2: Evidence identification

1. Determine evidence type: disk image, folder, file, log, or other source.
2. Identify partitions, file systems, or file formats if applicable.
3. Check available metadata and tool compatibility.
4. Note gaps or errors that affect interpretation.

### Phase 3: Artefact examination

1. Examine relevant files, directories, metadata, and timestamps.
2. Review deleted or hidden artefacts if supported by the exercise.
3. Identify potentially significant changes or activity patterns.
4. Record evidence references for each observation.

### Phase 4: Timeline and correlation

1. Normalise timestamps to a stated timezone.
2. Compare creation, modification, access, and other relevant timestamps carefully.
3. Correlate file activity with other available evidence.
4. Separate chronological association from causation.

### Phase 5: Reporting

1. Summarise observed facts with evidence references.
2. Describe alternative benign explanations.
3. Rate confidence according to corroboration and completeness.
4. Record conclusions and justified follow-up actions.

## 6. Detailed Analytical Findings

**The following are analytical findings about evidence interpretation, not claims that a specific suspicious artefact was discovered in the lab.**

### Finding 01: File metadata can support but not prove a timeline

**Evidence status:** No file metadata output supplied.  
**Analysis:** File timestamps can help reconstruct activity, but their meaning depends on the file system, operating system, copying behaviour, and clock configuration. A recently modified file may reflect normal editing, automated processing, or suspicious activity. Correlating timestamps with other records is necessary before assigning intent.  
**Security relevance:** Supports event reconstruction and hypothesis testing.  
**Alternative explanations:** Normal file operations, software updates, timestamp preservation, or clock differences.  
**Recommended validation:** Compare related metadata and independent activity records.  
**Lab assessment:** Not verified.

### Finding 02: Deleted or hidden artefacts require contextual analysis

**Evidence status:** No recovery output supplied.  
**Analysis:** A deleted file may be a routine housekeeping result or relevant to an investigation. Recovery success depends on file-system state and overwrite activity. Hidden files are also common in normal operating-system and application workflows. Neither deletion nor hidden status alone proves concealment.  
**Security relevance:** Potentially helps recover historical context.  
**Alternative explanations:** Routine cleanup, application cache, user preferences.  
**Recommended validation:** Examine file provenance, content, surrounding artefacts, and timestamps.  
**Lab assessment:** Not verified.

### Finding 03: File signatures and extensions can disagree

**Evidence status:** No file-type analysis supplied.  
**Analysis:** File extensions are labels, not definitive proof of content. A mismatch between a filename extension and file signature can indicate renaming, corruption, or intentional disguise. Analysts should inspect supported file signatures and context without assuming maliciousness.  
**Security relevance:** Helps prioritise unusual artefacts for examination.  
**Alternative explanations:** Incorrect naming, conversion, damaged files, or application-specific formats.  
**Recommended validation:** Compare file metadata, signature, application behaviour, and authorised use.  
**Lab assessment:** Not verified.

### Finding 04: Evidence integrity and tool limitations affect confidence

**Evidence status:** Evidence source and hashes not supplied.  
**Analysis:** Without clear provenance, reliable collection notes, and appropriate tool compatibility, findings can be difficult to reproduce or defend. A matching hash supports integrity of the compared files, but does not prove the acquisition was complete. Missing artefacts are not proof that an event never occurred.  
**Security relevance:** Determines how strongly conclusions can be stated.  
**Recommended validation:** Preserve source details, hashes, tool versions, errors, and a chain-of-custody record as applicable.  
**Lab assessment:** Evidence gap confirmed for this report.

## 7. Evidence Matrix

| ID | Evidence category | Current status | Interpretation |
|---|---|---|---|
| E01 | Evidence source and integrity | Not supplied | Provenance not verifiable |
| E02 | File-system and metadata output | Not supplied | Timeline not established |
| E03 | Deleted/hidden artefact output | Not supplied | Recovery claims unsupported |
| E04 | File-type inspection | Not supplied | Mismatch claims unsupported |
| E05 | Screenshots and analyst notes | Not supplied | Practical outcome unverified |

## 8. Risk and Recommendations

No severity rating is assigned to an unverified artefact. Preserve evidence, document acquisition and tool details, compare independent artefacts, and escalate only when confirmed observations justify further investigation.

## 9. Lessons Learned

Digital forensic analysis depends on disciplined evidence handling, careful timestamp interpretation, contextual review, and transparent reporting. A defensible report states not only what the evidence suggests, but also what it cannot establish.

## 10. Conclusion

Lab 11 provides an opportunity to practise digital evidence analysis using a controlled environment. Based on the accessible workspace, only the lab title and Kali machine are confirmed. No actual forensic artefacts or incident outcome can yet be verified. The appropriate conclusion is **inconclusive pending original lab evidence**.

## Publication Note

These are original learning notes for an authorised training environment. Add only your own permitted screenshots and observations. Avoid publishing restricted course manual text or sensitive data.
