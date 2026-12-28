# Lab 18: Securing Data Using Encryption Software

**Course:** NDG CySA+ Lab Series  
**Platform:** NDG NETLAB+  
**Author:** Lwazi Maphuko (LwaziDev25)  
**Report type:** Technical lab guide and security assessment  
**Status:** Practical exercises reported as performed by the learner; personal results not independently verified.

## 1. Executive Summary

This lab examines data protection at rest using VeraCrypt and evaluates the security impact of weak encryption-container passwords. In the NDG training environment, a standard encrypted file container is created on Windows Server, mounted as a virtual drive, used to store a test document, and dismounted. The final exercise uses an authorized dictionary-based password assessment with Hashcat to demonstrate that strong encryption cannot compensate for a predictable password.

**Case disposition:** The supplied manual illustrates successful volume creation, mounting, file storage, dismounting, and recovery of a deliberately weak password from a dictionary. These are **manual demonstration outcomes**. The learner states that the exercises were performed, but personal screenshots, container files and Hashcat output were not provided for independent verification.

## 2. Scope and Objectives

- Explain encryption at rest and on-the-fly encryption.
- Create a standard VeraCrypt file container with a chosen cipher, hash setting, filesystem and capacity.
- Mount the encrypted container and store a test file.
- Dismount the container and explain what becomes inaccessible.
- Understand the relationship between password strength, key derivation and offline guessing.
- Assess a learner-owned test container using a bounded dictionary exercise.
- Interpret results, identify evidence gaps and recommend stronger controls.

## 3. Lab Environment

| Component | Confirmed lab information | Role |
|---|---|---|
| WinOS | Windows Server 2019; 192.168.0.50 | Main workstation for all practical tasks |
| VeraCrypt | Available in `C:\Toolbox` | Creates and mounts encrypted file containers |
| Container | `C:\PrivateStuff` | Standard file-hosted encrypted volume |
| Mounted volume | `E:` in the manual | Accessible virtual drive while unlocked |
| `dd` utility | Available in Toolbox | Copies the test volume's header bytes |
| Hashcat | Lab directory `hashcat-6.2.5` | Authorized password-strength assessment |

**Lab parameters:** Standard VeraCrypt volume, **AES**, **SHA-512**, **100 MB**, **FAT** filesystem, and a deliberately weak training password. The password is not repeated here because it must not be used for real protected data. The source guide is version **2026-08-02**.

## 4. Technical Background

**Encryption at rest:** Encryption protects stored data by transforming it into ciphertext that cannot normally be read without the required key material. VeraCrypt provides on-the-fly encryption: files are readable through a mounted volume after authentication and remain encrypted in the underlying container file.

**AES and SHA-512:** AES is the selected encryption algorithm in the exercise. SHA-512 is the selected hash option used within VeraCrypt's password-based key derivation configuration; it is not accurate to describe SHA-512 alone as the encryption algorithm.

**Volume versus file:** `C:\PrivateStuff` is the encrypted container file, while `E:` is the temporary mounted view of its decrypted filesystem. Dismounting removes that accessible drive view, but does not automatically erase plaintext copies elsewhere, temporary files, backups or data already exposed while mounted.

**Offline dictionary attack:** An assessor with a copy of the relevant encrypted volume header can test candidate passwords locally. Success depends on the candidate list, password strength, algorithm settings and available computing resources. A successful guess does not mean AES itself was broken.

## 5. Practical Guide and Methodology

### Phase 1: Create the encrypted container

1. On the authorized WinOS lab machine, open VeraCrypt from the Toolbox directory.
2. Select **Create Volume > Create an encrypted file container > Standard VeraCrypt volume**.
3. Set the file location to `C:\PrivateStuff`. Confirm that no existing file will be accidentally overwritten.
4. Select **AES** and **SHA-512**, then choose **100 MB**.
5. For this isolated training exercise, the guide intentionally selects a weak password to demonstrate password-guessing risk. For real data, use a long, unique passphrase instead.
6. Choose **FAT** as the filesystem for the exercise, gather randomness as prompted by the wizard, and select **Format**.
7. Confirm that VeraCrypt reports successful volume creation.

**Expected outcome:** A new encrypted container file exists at `C:\PrivateStuff`. **Evidence to preserve:** Creation settings (without displaying the password), confirmation screenshot, file size and creation timestamp.

### Phase 2: Mount, use and dismount the volume

1. In VeraCrypt, choose **Select File** and open `C:\PrivateStuff`.
2. Select an available drive letter (the guide uses **E:**) and choose **Mount**.
3. Enter the training password and verify that the encrypted volume appears as a mounted drive.
4. Open the mounted drive in File Explorer and create a harmless test text document named **SuperSecret**.
5. Confirm the test file appears in the mounted volume. Close any open files.
6. Return to VeraCrypt, select the mounted drive and choose **Dismount**.
7. Verify that the mounted drive is no longer available in File Explorer. If permitted, remount to confirm the test file persists, then dismount again.

**Expected outcome:** The test file can be accessed while the volume is mounted and is not normally accessible through the virtual drive after dismounting. **Evidence to preserve:** Mounted-volume screenshot, test-file listing, and post-dismount view.

### Phase 3: Prepare a bounded password-strength test

1. Confirm the container is **your own authorized training volume** and is dismounted before copying its header.
2. In the lab's Windows command prompt, the supplied `dd` utility copies the first **512 bytes** of the file-hosted container into a separate test file:

   ```bat
   cd \Toolbox
   dd if=c:\PrivateStuff of=c:\PrivateStuff_hash bs=512 count=1
   ```

3. Check that the output exists and is **512 bytes**. Protect it as sensitive security-test material; a volume header can support offline password guessing.
4. Open the lab's Hashcat directory and inspect the supported modes:

   ```bat
   cd \Toolbox\hashcat-6.2.5
   hashcat -h
   ```

5. The manual identifies **attack mode `0`** as a straight dictionary attack and **hash mode `13721`** as VeraCrypt SHA-512 + XTS 512-bit for this specific exercise. Verify compatibility with the actual container configuration and installed Hashcat version before testing.

### Phase 4: Assess the weak training password

Run the manual's bounded dictionary test only against the intentionally created lab container and its supplied test wordlist:

```bat
hashcat -a 0 -m 13721 c:\PrivateStuff_hash password.lst
```

Record the tool version, selected modes, candidate-list name, run time and final status. Avoid publishing the recovered password, full header material or any credentials. If the dictionary does not contain the password, a failed test does **not** establish that the password is secure.

**Expected outcome:** The manual illustrates a successful recovery of its deliberately weak password and a status of **Cracked**. The example screenshot shows a short runtime, but that measurement is environment-specific and must not be reported as the learner's own result without their output.

### Phase 5: Close out and protect the evidence

- Ensure the volume is dismounted and VeraCrypt is closed.
- Delete or securely handle the extracted test header according to lab requirements.
- Preserve only permitted, sanitized screenshots and command output.
- Do not reuse the lab password or expose a real encrypted container to password testing.
- For a real deployment, confirm a secure backup and recovery plan before relying on an encrypted volume.

## 6. Detailed Analytical Findings

### Finding 01: File-container encryption protects stored content when locked

**Basis:** VeraCrypt creation and mounting workflow in the NDG manual.  
**Analysis:** The encrypted container can be stored as an ordinary file, while its contents become accessible through a mounted virtual drive after successful authentication.  
**Security relevance:** Confidentiality of stored data.  
**Limitation:** Data may still be exposed while mounted or through plaintext copies outside the container.  
**Learner-specific status:** Not independently verified.

### Finding 02: Mounting and dismounting are important access-control actions

**Basis:** Manual's `E:` drive and **SuperSecret** test document.  
**Analysis:** Dismounting removes the unlocked volume view and reduces casual access to protected content.  
**Security relevance:** Reduces exposure when encrypted data is not actively needed.  
**Validation:** Confirm the drive disappears after dismount and the file persists after authorized remount.  
**Learner-specific status:** Not independently verified.

### Finding 03: Strong cryptography does not compensate for weak passwords

**Basis:** Deliberately weak training password and Hashcat dictionary test.  
**Analysis:** A predictable password may be recovered through offline guessing even when the container uses AES. The attack targets password-derived access, not a demonstrated flaw in the AES cipher.  
**Security relevance:** Password policy and key protection.  
**Validation:** Compare controlled weak and strong passphrases using the same permitted test methodology.  
**Learner-specific status:** Manual example, not independently verified.

### Finding 04: Extracted volume headers require protection

**Basis:** Manual's 512-byte extraction step.  
**Analysis:** The copied header is a small but security-sensitive artifact that enables candidate-password testing. It should not be shared publicly.  
**Security relevance:** Prevents unnecessary offline attack exposure.  
**Validation:** Record its source, length, handling and permitted disposal.  
**Learner-specific status:** Not independently verified.

### Finding 05: Password-guessing results depend on test conditions

**Basis:** Hashcat attack mode `0`, hash mode `13721`, and a supplied dictionary.  
**Analysis:** The selected wordlist and hardware strongly affect whether and how quickly a password is found. A single successful dictionary test demonstrates weakness of that password in that context; it does not establish a universal cracking time for other passwords.  
**Security relevance:** Interpreting password-audit evidence accurately.  
**Validation:** Retain tool settings, hardware details and exact test outcome.  
**Learner-specific status:** Manual demonstration only.

### Finding 06: Encryption requires operational controls beyond software setup

**Basis:** Analytical assessment of the lab workflow.  
**Analysis:** Confidentiality depends on strong credentials, safe mounting habits, backup protection, endpoint security and recovery procedures. Encryption does not replace access management or malware protection.  
**Security relevance:** Defense in depth for data privacy.  
**Learner-specific status:** Analytical conclusion, not a measured lab finding.

## 7. Evidence Matrix

| ID | Evidence item | Availability | What it would establish |
|---|---|---|---|
| E01 | VeraCrypt creation settings | Manual example; learner screenshot not supplied | Algorithm, size and filesystem selection |
| E02 | Volume-created confirmation | Manual example; learner screenshot not supplied | Container creation |
| E03 | Mounted `E:` drive | Manual example; learner screenshot not supplied | Successful volume unlock |
| E04 | **SuperSecret** test file | Manual example; learner screenshot not supplied | File storage inside volume |
| E05 | Dismounted volume state | Manual example; learner screenshot not supplied | Removal of unlocked drive view |
| E06 | 512-byte header extraction | Manual example; learner output not supplied | Test input preparation |
| E07 | Hashcat settings and result | Manual example; learner output not supplied | Password-strength test outcome |

## 8. Outcomes and Assessment

**Intended learning outcomes:** Create a VeraCrypt encrypted container, access it through a mounted drive, protect stored test data by dismounting, and understand why weak passwords remain vulnerable to dictionary guessing.

**Outcome shown by the supplied manual:** The example container is created with AES/SHA-512, mounted, used to store a test file and dismounted. A subsequent Hashcat dictionary assessment recovers the intentionally weak password. This is a **manual example**, not a verified personal measurement.

**Learner completion statement:** The learner reports performing the practical exercises. No original screenshots, container metadata or Hashcat output were supplied, so exact learner-specific settings, runtime and test status cannot be independently certified.

## 9. Risks and Recommendations

- **Password strength:** Use a unique, long passphrase, preferably generated and stored using an approved password manager. Avoid dictionary words and reused passwords.
- **Data exposure while mounted:** Dismount encrypted volumes when not needed, lock the workstation and maintain endpoint protection.
- **Header handling:** Restrict access to extracted header files, copies and backups because they can enable offline guessing.
- **Backup and recovery:** Maintain secure backups of encrypted data and an approved method for recovering access; losing the password can mean permanent data loss.
- **Filesystem choice:** FAT is compatible but has a roughly 4 GiB single-file limit. Choose exFAT or another suitable filesystem when larger files are required and compatibility permits.
- **Test interpretation:** Do not extrapolate one Hashcat runtime to other systems or passwords. Document hardware, software, dictionary and configuration.
- **Scope control:** Perform password audits only on volumes you own or have explicit permission to assess.

## 10. Lessons Learned

The lab demonstrates the difference between using a strong encryption algorithm and maintaining strong overall data security. VeraCrypt can protect files when the volume is locked, but weak passwords can undermine that protection. Effective security also requires careful handling of mounted volumes, password-audit artifacts, backups and evidence.

## 11. Conclusion

Lab 18 provides a practical introduction to file-container encryption and password-strength assessment. The supplied guide supports the intended creation, mounting, dismounting and dictionary-testing workflow. The learner states that the exercises were completed, but the actual personal results remain unverified without original lab evidence.

## AI Assistance and Academic Integrity Disclaimer

**The practical lab exercises were performed by the learner in an authorized training environment. Artificial intelligence was used to help organize, structure, clarify and professionally format these technical notes, findings, explanations and report. AI did not perform the hands-on lab activities. Where the learner's own screenshots, command output or files were not supplied, observations are clearly identified as examples or expected outcomes from the lab manual rather than independently verified personal results. The learner remains responsible for checking accuracy and ensuring the report reflects their actual work and applicable academic integrity requirements.**

## Sources and Publication Note

- Network Development Group (NDG), *CySA+ Lab Series, Lab 18: Securing Data Using Encryption Software*, document version 2026-08-02, supplied 28-page PDF manual.
- Previous learner Lab 14, Lab 15 and Lab 17 reports, used as the structural style reference.

This report paraphrases the training material for learning and portfolio documentation. Do not publish training passwords, extracted volume headers, private container files or restricted screenshots. Only use password-testing procedures in an authorized lab.
