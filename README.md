# PDF Password Auditing & Recovery
### Networkwalks Cybersecurity Training Program – Week 3

**Program:** Networkwalks Cybersecurity Training Program  
**Batch:** B084  
**Modules:** W3-PM1 & W3-PM2  
**Platform:** Windows  
**Status:** Successfully Completed

---

## 1. Introduction

As part of Week 3 of the Networkwalks Cybersecurity Training Program, I completed two practical modules focused on PDF password auditing and recovery.

The exercises involved working with **John the Ripper Jumbo and its graphical interface, Johnny**, alongside Networkwalks' browser-based password auditing tools.

The practical work covered PDF password hash extraction, hash processing, password recovery, and verification of recovered credentials by accessing protected documents.

In addition to the assigned exercise, I performed password recovery on three PDF documents using John the Ripper to further explore the tool's capabilities and document the workflow.

## 2. Objectives

- Understand PDF password protection and password auditing.
- Extract password hashes from encrypted PDF documents.
- Configure and operate John the Ripper Jumbo on Windows.
- Use Johnny GUI to manage and execute password recovery operations.
- Explore Networkwalks' Hash Calculator and Password Cracker.
- Understand different approaches to password recovery.
- Verify recovered passwords by successfully opening protected PDF documents.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| John the Ripper Jumbo | Password auditing and recovery |
| Johnny GUI | Graphical interface for John the Ripper |
| PDF Hash Extractor | Extraction of PDF password hashes |
| Networkwalks Hash Calculator | Browser-based PDF hash generation |
| Networkwalks Password Cracker | Browser-based password recovery |
| Windows | Operating environment |
| Command Prompt | File and directory management |

---

## 4. Project Module 1 – Password Cracking with John the Ripper

### 4.1 Environment Configuration

Downloaded and extracted John the Ripper Jumbo for Windows and installed Johnny GUI.

Configured Johnny to use the `john.exe` executable from the John the Ripper installation directory, establishing the connection between the graphical interface and the password auditing engine.

### 4.2 PDF Hash Extraction

Selected the password-protected PDF documents and used an online PDF hash extraction utility to obtain their corresponding password hashes.

The extracted hashes were generated in a John the Ripper-compatible `$pdf$` format.

### 4.3 Hash File Preparation

Copied the extracted hash values into individual text files for processing.

Prepared the hash files and loaded them into Johnny for password auditing.

### 4.4 Password Recovery Using Johnny

Used Johnny GUI to load the extracted PDF password hashes and initiate password recovery operations through John the Ripper.

Performed the recovery process on three separate PDF documents and monitored the results through the graphical interface.

**Evidence – John the Ripper / Johnny GUI**

**PDF 1 – Password Recovery**

![PDF 1 John the Ripper](screenshots/pdf1_john.png)

**PDF 2 – Password Recovery**

![PDF 2 John the Ripper](screenshots/pdf2_john.png)

**PDF 3 – Password Recovery**

![PDF 3 John the Ripper](screenshots/pdf3_john.png)

### 4.5 Verification of Recovered PDFs

Verified the recovered passwords by opening their corresponding password-protected PDF documents.

Successful document access confirmed that the password recovery operations were effective.

**Evidence – Unlocked PDF Documents**

**PDF 1**

![Unlocked PDF 1](screenshots/unlocked_pdf1.png)

**PDF 2**

![Unlocked PDF 2](screenshots/unlocked_pdf2.png)

**PDF 3**

![Unlocked PDF 3](screenshots/unlocked_pdf3.png)

---

## 5. Project Module 2 – Password Cracking with Networkwalks Tools

### 5.1 Hash Generation

Selected the password-protected PDF provided for the Networkwalks Project Module 2 exercise.

Accessed the Networkwalks Hash Calculator and uploaded the encrypted PDF to generate its corresponding password hash.

### 5.2 Password Recovery

Copied the generated hash and accessed the Networkwalks Password Cracker.

Submitted the hash to the tool and initiated the password recovery process.

### 5.3 Verification

Used the recovered password to access the protected PDF and verified that the document opened successfully.

This exercise provided practical exposure to Networkwalks' integrated browser-based password auditing workflow.

---

## 6. Results & Verification

Both project modules were successfully completed using their respective password recovery approaches.

| Module | Tools Used | Outcome |
|---|---|---|
| W3-PM1 | John the Ripper Jumbo + Johnny GUI | Password recovery and verification across three PDF documents |
| W3-PM2 | Networkwalks Hash Calculator + Password Cracker | Successfully completed |

The verification process involved opening the protected PDF documents using their recovered passwords.

---

## 7. Key Learnings

Through these exercises, I gained practical experience in:

- Understanding PDF password protection and hash extraction.
- Working with PDF hashes in John the Ripper-compatible formats.
- Configuring John the Ripper Jumbo on Windows.
- Using Johnny GUI to manage password auditing operations.
- Processing multiple PDF password hashes.
- Generating PDF hashes using Networkwalks Hash Calculator.
- Performing password recovery using Networkwalks Password Cracker.
- Comparing locally executed and browser-based password recovery workflows.
- Validating recovery results through successful document access.

## 8. Conclusion

Completing both Week 3 modules provided hands-on exposure to different approaches to PDF password auditing and recovery.

Working with John the Ripper Jumbo and Johnny GUI helped develop an understanding of configuring and operating an open-source password auditing tool. The additional PDF recovery exercises provided further practical experience with hash processing and password recovery.

The Networkwalks tools demonstrated an alternative browser-based approach to the same general process.

Overall, these exercises strengthened my practical understanding of password security, PDF hash extraction, password auditing, and recovery verification.

## 9. Disclaimer

All exercises were performed using password-protected PDF documents supplied as part of the Networkwalks cybersecurity training program.

Activities were conducted strictly for educational purposes within the assigned lab environment.
