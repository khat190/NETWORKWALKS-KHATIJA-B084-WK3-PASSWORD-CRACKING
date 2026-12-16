# PASSWORD CRACKING LAB
## Project Module 1 & Project Module 2

**Program:** Networkwalks Cybersecurity Training Program  
**Batch:** B084
**Modules:** W3-PM1 & W3-PM2  
**Platform:** Windows  
**Status:** Successfully Completed

---

## 1. Introduction

As part of Week 3 of the Networkwalks Cybersecurity Training Program, I completed two practical exercises focused on password auditing and recovery of password-protected PDF documents.

The exercises involved using two different approaches: **John the Ripper with its graphical interface, Johnny, and Networkwalks' browser-based password auditing tools.**

The objective was to understand PDF password hash extraction, password recovery techniques, and the practical application of password auditing tools.

## 2. Objectives

- Understand how password-protected PDF documents can be audited.
- Extract PDF password hashes for password recovery.
- Work with John the Ripper and its graphical interface, Johnny.
- Explore Networkwalks' Hash Calculator and Password Cracker.
- Perform password recovery using two different approaches.
- Verify successful recovery by opening the protected PDF documents.

## 3. Tools & Technologies Used

| Tool | Purpose |
|---|---|
| John the Ripper Jumbo | Password auditing and recovery |
| Johnny GUI | Graphical interface for John the Ripper |
| Networkwalks Hash Calculator | PDF hash generation |
| Networkwalks Password Cracker | Browser-based password recovery |
| Windows | Operating environment |
| Command Prompt | File and directory management |

---

## 4. Project Module 1 – Password Cracking with John the Ripper

### 4.1 Environment Setup

Downloaded and extracted John the Ripper Jumbo for Windows and installed the Johnny graphical interface.

Configured Johnny to use the `john.exe` executable from the John the Ripper installation directory.

### 4.2 PDF Hash Extraction

Selected the password-protected PDF provided for the lab.

Used an online PDF hash extraction utility to extract the password hash in a format compatible with John the Ripper.

The extracted hash was generated in the `$pdf$` format.

### 4.3 Hash File Preparation

Copied the extracted hash into a text file named `hash1.txt`.

Saved the file in the John the Ripper `run` directory and verified that the complete hash was stored correctly.

### 4.4 Password Recovery Using Johnny

Launched Johnny, configured the path to `john.exe`, and loaded the prepared `hash1.txt` file.

Used the graphical interface to perform the password recovery operation.

### 4.5 Verification

Used the recovered password to access the protected PDF and verified that the document opened successfully.

---

## 5. Project Module 2 – Password Cracking with Networkwalks Tools

### 5.1 Hash Generation

Selected the password-protected PDF provided specifically for the Networkwalks PM2 exercise.

Opened the Networkwalks Hash Calculator and uploaded the encrypted PDF.

Generated the corresponding PDF password hash using the browser-based utility.

### 5.2 Password Recovery

Copied the generated hash and opened the Networkwalks Password Cracker.

Pasted the hash into the tool and initiated the password recovery process.

Allowed the tool to process the hash and identify the corresponding password.

### 5.3 Verification

Used the recovered password to open the protected PDF and verify successful password recovery.

This exercise provided practical exposure to Networkwalks' integrated browser-based password auditing workflow.

---

## 6. Results & Verification

Both project modules were completed successfully using their respective password recovery approaches.

| Module | Tool Used | Result |
|---|---|---|
| W3-PM1 | John the Ripper + Johnny | Successfully completed |
| W3-PM2 | Networkwalks Hash Calculator + Password Cracker | Successfully completed |

### Evidence – Unlocked PDF

The following screenshot demonstrates the successful unlocking of the protected PDF.

![Unlocked PDF Verification](unlocked_pdf1.png)

---

## 7. Key Learnings

Through these exercises, I gained practical experience in:

- Understanding PDF password protection and hash extraction.
- Working with PDF hashes in John the Ripper-compatible formats.
- Configuring John the Ripper Jumbo on Windows.
- Using Johnny as a graphical interface for password auditing.
- Generating PDF hashes using Networkwalks Hash Calculator.
- Performing password recovery using Networkwalks Password Cracker.
- Understanding the differences between locally executed and browser-based password recovery workflows.
- Verifying recovered passwords by accessing protected documents.

## 8. Conclusion

Completing both Week 3 modules provided hands-on experience with two different approaches to PDF password auditing and recovery.

Working with John the Ripper and Johnny helped me understand the configuration and use of an open-source password auditing tool, while Networkwalks' integrated tools demonstrated a simplified browser-based approach.

These exercises strengthened my practical understanding of password security, hash extraction, and password recovery techniques.

## 9. Disclaimer

All exercises were performed using password-protected PDF documents supplied as part of the Networkwalks cybersecurity training program. Activities were conducted strictly for educational purposes within the assigned lab environment.
