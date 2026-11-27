# 🛡️ Milestone 2: Password Recovery (PDF Decryption)

## 📌 Objective
The objective of this milestone is to analyze the encryption applied to the three retrieved PDF lab reports and recover their contents using appropriate password-cracking tools and wordlists.

## 🔍 Vulnerability Analysis
During the initial access phase (M1), three PDF lab reports were downloaded from the patient portal. Upon inspection, it was identified that all three files were protected using **Standard Security Handler (Revision 3, 128-bit RC4 encryption)**. 

Standard PDF encryption relies on a user password to restrict access. Because these passwords were likely created by humans, they are susceptible to dictionary and brute-force attacks.

## 🛠️ Tools Used
*   **`pdfcrack`**: A lightweight tool designed specifically to recover passwords from PDF files using wordlists or brute-force.
*   **`rockyou.txt`**: A famous, comprehensive password wordlist included in Kali Linux.
*   **`qpdf`**: A command-line tool used to decrypt and repair PDF files once the password is known.

---

## 🚀 Execution Steps

### 1. Cracking the PDF Passwords
Instead of extracting hashes and using John the Ripper (which can sometimes struggle with older PDF structures), `pdfcrack` was used directly against the files with the `rockyou.txt` wordlist.

**Command executed:**
```bash
pdfcrack -f /home/victory/pdfs/patient_report_1.pdf -w /usr/share/wordlists/rockyou.txt