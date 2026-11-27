# 🛡️ Milestone 2: PDF Encryption Analysis and Password Recovery

## 1. Introduction

As part of Milestone 2 of the NetworkWalks Cybersecurity Program, I conducted an assessment of three password-protected PDF documents retrieved during the previous milestone.

The objective was to examine the encryption characteristics of the documents, extract their password hashes, attempt password recovery using suitable tools, and verify that the recovered passwords successfully unlocked the files.

The assessment was conducted in an authorised cybersecurity testing environment using Kali Linux.

## 2. Target Files

The assessment involved the following three PDF documents:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

The files were initially stored in the `~/pdfs` directory on Kali Linux.

## 3. Encryption Analysis

### 3.1 Initial File Inspection

The first stage involved identifying the file formats, sizes, and basic properties of the three documents.

**Commands used:**

```bash
ls -lh *.pdf
file *.pdf
```

**Findings:**

- All three files were identified as PDF documents.
- Each document contained one page.
- All files used PDF version 1.4.
- Their sizes ranged from approximately 3.6 KB to 3.7 KB.

### 3.2 Encryption Examination Using QPDF

QPDF was used to inspect the encryption properties of each document.

**Commands used:**

```bash
qpdf --show-encryption patient_report_1.pdf
qpdf --show-encryption patient_report_2.pdf
qpdf --show-encryption patient_report_3.pdf
```

**Findings:**

The three documents returned similar encryption information:

- Encryption revision (R): 3
- Permissions value (P): -4
- Password authentication was unsuccessful without the correct password.
- The subsequent analysis identified the encryption as Standard Security Handler, Revision 3, using 128-bit RC4 encryption.

The encryption analysis established that all three documents were password-protected and provided information needed for the recovery stage.

**Evidence:**

![PDF File Information](encryptionanalysis/screenshots/pdfsinfo.png)

![QPDF Encryption Analysis - PDF 1](encryptionanalysis/screenshots/qpdf1.png)

![QPDF Encryption Analysis - PDF 2](encryptionanalysis/screenshots/qpdf2.png)

## 4. Password Hash Extraction

### 4.1 Objective

The next stage involved extracting password hashes from the three PDF documents. These hashes would be used as input for password recovery attempts.

### 4.2 Tool Used

**PDF2John:** A utility included with John the Ripper that extracts password hashes from PDF documents into a format suitable for password recovery.

### 4.3 Commands Used

The following commands were executed:

**Patient Report 1**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_1.pdf
```

**Patient Report 2**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_2.pdf
```

**Patient Report 3**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_3.pdf
```

### 4.4 Hash Storage

The extracted hashes were saved in `hashes.txt`, with one hash corresponding to each PDF document.

The following commands were used:

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_1.pdf > hashes.txt

perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_2.pdf >> hashes.txt

perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_3.pdf >> hashes.txt
```

### 4.5 Results

- Patient Report 1: Hash extracted successfully.
- Patient Report 2: Hash extracted successfully.
- Patient Report 3: Hash extracted successfully.

All three hashes were saved for use in the password recovery stage.

**Evidence:**

![Extracted PDF Password Hashes](hashextraction/screenshots/hashes.png)

## 5. Password Recovery

### 5.1 Objective

The objective was to recover the passwords protecting the three PDF documents using suitable password recovery techniques.

### 5.2 Tools Used

- **PDFCrack:** A tool designed to recover passwords from password-protected PDF files.
- **RockYou wordlist:** A commonly used password wordlist available in Kali Linux.
- **QPDF:** Used to remove PDF encryption after successful password recovery.

### 5.3 Recovery Process

PDFCrack was used to attempt password recovery against the encrypted documents using the RockYou wordlist.

The command used for the first document was:

```bash
pdfcrack -f /home/victory/pdfs/patient_report_1.pdf -w /usr/share/wordlists/rockyou.txt
```

The recovery process was conducted against the three documents individually.

### 5.4 Results

Password recovery was successful for all three PDF documents:

- Patient Report 1: Password recovered.
- Patient Report 2: Password recovered.
- Patient Report 3: Password recovered.

The recovered credentials were recorded in the local `passwords.txt` file for verification and decryption.

**Evidence:**

![Password Recovery - Patient Report 1](passwordrecovery/screenshots/pdf1.png)

![Password Recovery - Patient Reports 2 and 3](passwordrecovery/screenshots/pdf2&3.png)

## 6. Verification and Decryption

### 6.1 Objective

The purpose of verification was to confirm that the recovered passwords were correct and that the PDF documents could be decrypted successfully.

### 6.2 Manual Password Verification

Each original encrypted PDF was opened in a PDF viewer, and its recovered password was entered when prompted.

All three documents opened successfully, confirming that the recovered passwords were valid.

### 6.3 PDF Decryption

QPDF was used to remove encryption from the documents after password recovery.

The resulting decrypted files were saved as:

- `decrypted_1.pdf`
- `decrypted_2.pdf`
- `decrypted_3.pdf`

### 6.4 Final Verification

The decrypted documents were opened again without entering passwords.

All three files opened successfully without password prompts, confirming that the decryption process had worked.

**Evidence:**

![PDF Decryption Process](verififcation/screenshots/decrypting.png)

![Patient Report 1 Verification](verififcation/screenshots/pdf1ver.png)

![Patient Report 2 Verification](verififcation/screenshots/pdf2ver.png)

![Patient Report 3 Verification](verififcation/screenshots/pdf3ver.png)

## 7. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity testing environment |
| QPDF | Encryption analysis and PDF decryption |
| PDF2John | PDF password hash extraction |
| John the Ripper utilities | Password hash preparation |
| PDFCrack | PDF password recovery |
| RockYou wordlist | Dictionary-based password recovery |
| Linux terminal utilities | File inspection and command execution |

## 8. Overall Findings

The assessment established the following:

1. Three password-protected PDF documents were successfully identified.
2. QPDF was used to examine their encryption characteristics.
3. All three PDF password hashes were successfully extracted using PDF2John.
4. PDFCrack and the RockYou wordlist were used in the password recovery process.
5. Password recovery was successful for all three documents.
6. The recovered passwords were manually tested against the original PDFs.
7. QPDF was used to decrypt the documents.
8. All three decrypted PDFs opened without requiring passwords.

## 9. Conclusion

Milestone 2 was successfully completed. The assessment demonstrated the process of examining PDF encryption, extracting password hashes, recovering passwords, and verifying successful decryption.

The exercise also demonstrated how weak or commonly used passwords can make encrypted documents vulnerable to dictionary-based password recovery techniques.

The successful recovery and verification of all three documents fulfilled the main objectives of Milestone 2.

## 10. Evidence and Project Structure

The project contains separate folders for each assessment stage:

**Evidence handling:** Passwords, extracted hashes, and decrypted patient reports are retained separately as assessment evidence. They should not be exposed in a public repository unless their contents have been confirmed as synthetic and approved for publication.

---

**Milestone 2 Status: COMPLETED**
