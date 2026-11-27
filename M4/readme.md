# NETWORKWALKS CYBERSECURITY PROGRAM
# MILESTONE 4: FINAL PENETRATION TESTING REPORT

**Prepared by:** John Muturi  
**Target:** Mediroza General Hospital (`medirozahospital.com`)  
**Assessment Type:** Simulated Penetration Testing Exercise  
**Milestones Covered:** M1, M2 and M3  
**Testing Environment:** Kali Linux and Windows  
**Programme:** NetworkWalks Cybersecurity Program  
**Report Status:** Completed

> **Educational Disclaimer:** This report documents a simulated penetration-testing exercise conducted as part of cybersecurity training through NetworkWalks. Mediroza General Hospital is a fictional training target, and the records referenced are understood to be synthetic training data. All activities were conducted within the authorised training scope.

---

# 01. EXECUTIVE SUMMARY

## 1.1 Overview

This report presents the findings of a penetration-testing exercise conducted as part of the NetworkWalks Cybersecurity Program. The assessment focused on the simulated Mediroza General Hospital website (`medirozahospital.com`).

The exercise was conducted across three milestones, beginning with reconnaissance and initial access testing, followed by PDF encryption analysis and password recovery, and finally metadata investigation and database exposure analysis.

The main objective was to identify security weaknesses, demonstrate their potential impact within the training environment, and recommend appropriate security improvements.

## 1.2 Key Findings

The assessment identified the following security weaknesses:

1. **SQL Injection:** The Patient Portal returned a MySQL syntax error when unexpected input was submitted.
2. **Authentication Bypass:** SQL Injection was successfully used to bypass the Patient Portal login mechanism.
3. **Weak PDF Password Protection:** Password recovery was successful for all three password-protected PDF documents using PDFCrack and the RockYou wordlist.
4. **Metadata Information Disclosure:** A developer comment in the third decrypted PDF revealed information pointing to an `/old/` server directory.
5. **Exposed Database Backup:** A database backup was discovered in a publicly accessible directory with directory listing enabled.
6. **Sensitive Information Exposure:** The database contained staff information, including salary records, and shareholder ownership information.

## 1.3 Overall Security Assessment

The most significant findings were the SQL Injection authentication bypass and the publicly accessible database backup.

These weaknesses demonstrated how inadequate input validation, weak authentication controls, poor document protection and improper file storage can expose restricted application functionality and confidential information.

The overall assessment indicates a **Critical security risk** within the simulated environment because the demonstrated vulnerabilities could allow unauthorised access and disclosure of sensitive information.

---

# 02. SCOPE AND METHODOLOGY

## 2.1 Assessment Scope

The assessment focused on the simulated Mediroza General Hospital website and the resources discovered during the authorised training exercise.

The work covered three main milestones:

| Milestone | Assessment Area | Main Objective |
|---|---|---|
| M1 | Reconnaissance and Initial Access | Identify the target infrastructure, login endpoints and authentication weaknesses |
| M2 | PDF Encryption Analysis and Password Recovery | Examine PDF encryption, extract password hashes and recover passwords |
| M3 | Data Extraction and Server Exposure | Examine document metadata, investigate server exposure and analyse the database backup |

## 2.2 Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Main cybersecurity testing environment |
| WHOIS | Domain registration information gathering |
| Nslookup | DNS resolution |
| cURL | HTTP analysis and database backup download |
| WhatWeb | Website technology identification |
| Wafw00f | Web Application Firewall detection |
| DNSRecon | DNS information gathering |
| Burp Suite Community Edition | Intercepting and analysing HTTP requests and responses |
| QPDF | PDF encryption examination and decryption |
| PDF2John | Extracting password hashes from PDF documents |
| PDFCrack | Recovering PDF passwords |
| RockYou Wordlist | Dictionary-based password recovery |
| ExifTool | Examining PDF metadata |
| grep | Searching the SQL database dump for relevant records |
| Linux Terminal Utilities | File inspection and command execution |

## 2.3 Methodology

The assessment followed a structured approach across the three milestones.

### Stage 1: Reconnaissance and Initial Access – M1

- Gathered domain registration and DNS information.
- Identified the web server technology and examined HTTP responses.
- Identified the Staff Portal and Patient Portal login endpoints.
- Examined login requests using Burp Suite.
- Tested input handling and investigated the SQL error.
- Tested the SQL Injection vulnerability.
- Demonstrated the authentication bypass and confirmed access to the Patient Portal dashboard.

### Stage 2: PDF Encryption Analysis – M2

- Identified the three downloaded PDF documents.
- Examined their encryption characteristics using QPDF.
- Extracted password hashes using PDF2John.
- Attempted password recovery using PDFCrack and the RockYou wordlist.
- Manually verified the recovered passwords.
- Decrypted the documents using QPDF and confirmed they opened without password prompts.

### Stage 3: Metadata Analysis and Data Extraction – M3

- Examined the decrypted PDF documents using ExifTool.
- Identified an internal developer comment in the third PDF.
- Investigated the `/old/` directory mentioned in the metadata.
- Identified and downloaded the exposed SQL database backup.
- Examined the `staff` and `shareholders` tables.
- Documented the security implications of the exposed information.

## 2.4 Challenges Encountered and Troubleshooting

During M1, I encountered a loading problem when attempting to access the Patient Portal page containing the three PDF reports.

After submitting the SQL Injection test request through Burp Suite Repeater, the server returned an HTTP `302 Found` response with a redirect to `portal.php`.

However, when I attempted to return to the browser and view the Patient Portal, the page was taking an unusually long time to load.

### Cause of the Problem

After investigating the issue, I realised that Burp Suite Proxy Intercept was still enabled.

With Intercept enabled, browser requests passing through the proxy could be held until they were manually forwarded. This prevented the browser from loading the requested page normally.

### Solution Applied

I switched the Burp Suite Proxy Intercept option off and then returned to the browser.

The Patient Portal loaded successfully, allowing me to access the dashboard and view the three available PDF reports.

### Lesson Learned

This experience demonstrated the importance of understanding how Burp Suite Proxy Intercept affects browser traffic.

When using Burp Suite for testing, Intercept should be enabled when inspecting or modifying requests and disabled when normal browser navigation is required.

The issue was resolved by adjusting the proxy interception setting rather than changing the SQL Injection test or repeating the authentication process.

## 2.5 Assessment Limitations

- Wafw00f encountered a connection timeout, so WAF identification remained inconclusive.
- Password recovery was conducted using the available RockYou wordlist; the exercise did not establish whether every possible password could be recovered.
- The assessment was limited to the simulated target and authorised training activities.
- The report focuses on the findings demonstrated during M1, M2 and M3.

---

# 03. FINDINGS AND PROOF OF EXPLOITATION

## 3.1 Finding 1: SQL Injection Vulnerability

**Milestone:** M1 – Initial Access  
**Affected Component:** Patient Portal login  
**Endpoint:** `/patient/login.php`  
**Risk Rating:** Critical

### Description

During input validation testing, a single quote (`'`) was entered into the Patient Portal username field.

The application returned a verbose MySQL error:

```text
Warning: mysqli_query():
You have an error in your SQL syntax....
```

This indicated that the application was exposing internal database errors and suggested that user input was being handled unsafely in backend SQL queries.

### Proof of Exploitation

The vulnerability was investigated further using Burp Suite Repeater. A SQL Injection test payload was submitted through the login request.

The testing demonstrated that the login mechanism could be manipulated to bypass authentication.

### Security Impact

- An attacker could potentially manipulate database queries.
- Authentication controls could be bypassed.
- Database information could be exposed.
- Depending on database permissions, unauthorised database operations could be possible.

### Evidence

**SQL Injection Error**

![SQL Error](screenshots/M1/sqlerror.png)

**Burp Suite Repeater**

![Burp Suite Repeater](screenshots/M1/repeater.png)

**Burp Suite Response**

![Burp Suite Response](screenshots/M1/burpresponse.png)

### Recommended Remediation

1. Use prepared statements and parameterized SQL queries.
2. Avoid directly concatenating user input into SQL statements.
3. Validate all user input on the server side.
4. Disable verbose database errors in production.
5. Apply the principle of least privilege to database accounts.

---

## 3.2 Finding 2: Patient Portal Authentication Bypass

**Milestone:** M1 – Initial Access  
**Affected Component:** Patient Portal authentication  
**Endpoint:** `/patient/login.php`  
**Risk Rating:** Critical

### Description

Further testing confirmed that the SQL Injection weakness could be used to bypass the Patient Portal login mechanism.

The following test inputs were submitted through Burp Suite Repeater:

| Field | Test Input |
|---|---|
| Username | `admin'-- -` |
| Password | `x` |

The payload altered the SQL query structure by closing the username string and introducing an SQL comment. This caused the remaining query conditions, including password verification, to be ignored.

### Proof of Exploitation

After submitting the test request, the server returned:

```http
HTTP/1.1 302 Found
Location: portal.php
```

The response indicated that the application was redirecting the request to `portal.php`.

After resolving the browser loading issue caused by Burp Suite Proxy Intercept, I was able to follow the redirect and access the restricted Patient Portal dashboard.

The lab reports section contained three downloadable PDF documents:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

This confirmed that the authentication bypass had succeeded in the training environment.

### Security Impact

- Unauthorised users could gain access to restricted portal functionality.
- Patient report documents could be exposed.
- The application's authentication and access control mechanisms could be compromised.

### Evidence

**Burp Suite Repeater**

![Authentication Bypass Request](screenshots/M1/repeater.png)

**Burp Suite Response**

![Authentication Bypass Response](screenshots/M1/burpresponse.png)

**Patient Portal lab reports page screenshot.**

<!-- Insert the actual Patient Portal screenshot path here when available. -->

### Recommended Remediation

1. Correct the SQL Injection vulnerability using prepared statements.
2. Implement secure server-side authentication checks.
3. Enforce authorization checks on every restricted page and downloadable document.
4. Use secure session management.
5. Store passwords using strong, modern password hashing algorithms.
6. Log and monitor suspicious login attempts.

---

## 3.3 Finding 3: Weak PDF Password Protection

**Milestone:** M2 – PDF Encryption Analysis and Password Recovery  
**Affected Files:**

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

**Risk Rating:** High

### Description

Three password-protected PDF documents obtained during M1 were examined using QPDF.

The analysis identified the following encryption characteristics:

| Property | Finding |
|---|---|
| PDF Version | 1.4 |
| Encryption Handler | Standard Security Handler |
| Encryption Revision | R3 |
| Encryption Algorithm | 128-bit RC4 |
| Permissions Value | -4 |

PDF2John was then used to extract password hashes from all three documents. The hashes were saved in a local `hashes.txt` file.

### Proof of Exploitation

PDFCrack was used with the RockYou wordlist to attempt password recovery against the encrypted PDFs.

The recovery process was successful for all three documents.

The recovered passwords were manually tested against the original files. QPDF was then used to decrypt the documents, producing:

- `decrypted_1.pdf`
- `decrypted_2.pdf`
- `decrypted_3.pdf`

All three decrypted files opened without requiring passwords.

### Security Impact

- Common or weak passwords can be recovered through dictionary-based attacks.
- Password-protected documents may be exposed if their passwords are insufficiently strong.
- Sensitive information contained in the documents could become accessible.

### Evidence

**Initial PDF File Information**

![PDF Information](screenshots/M2/pdfsinfo.png)

**QPDF Encryption Examination**

![QPDF Encryption Analysis](screenshots/M2/qpdf1.png)

**Password Hash Extraction**

![Extracted PDF Password Hashes](screenshots/M2/hashes.png)

**Password Recovery – Patient Report 1**

![PDF Password Recovery](screenshots/M2/pdf1.png)

**PDF Decryption Process**

![PDF Decryption](screenshots/M2/decrypting.png)

Additional PDF recovery and verification screenshots are included in the M2 evidence folder.

### Recommended Remediation

1. Use strong, unique passwords for protected PDF documents.
2. Avoid common passwords that may appear in dictionary wordlists.
3. Use modern encryption standards supported by current PDF security tools.
4. Restrict access to sensitive documents through proper access controls.
5. Avoid relying on PDF passwords as the only protection for confidential records.
6. Review and replace outdated encryption configurations where supported.

---

## 3.4 Finding 4: Sensitive Information Disclosure Through PDF Metadata

**Milestone:** M3 – Data Extraction and Server Exposure  
**Affected File:** `decrypted_3.pdf`  
**Risk Rating:** Medium

### Description

ExifTool was used to inspect metadata embedded in the decrypted PDF documents.

During the examination of `decrypted_3.pdf`, the following metadata was identified:

| Metadata Field | Finding |
|---|---|
| Author | `j.malik` |
| Comments | `DB backup moved to /old before site migration, do not delete` |

The developer comment revealed a possible server directory containing an old database backup.

### Security Impact

Metadata can unintentionally disclose internal information, including:

- Developer usernames.
- Internal directory names.
- Server-related information.
- Comments and operational notes.

In this assessment, the comment provided a clue that guided further investigation of the server.

### Evidence

**ExifTool Metadata Examination**

![ExifTool Metadata](screenshots/M3/exiftool.png)

### Recommended Remediation

1. Inspect documents for unnecessary metadata before publication.
2. Remove internal comments and sensitive author information where appropriate.
3. Establish document sanitization procedures.
4. Train employees to check document properties before sharing files externally.

---

## 3.5 Finding 5: Publicly Accessible Database Backup

**Milestone:** M3 – Data Extraction and Server Exposure  
**Affected Location:** `/old/` directory  
**Exposed File:** `mediroza_db_backup_2019.sql`  
**Risk Rating:** Critical

### Description

Following the clue discovered in the PDF metadata, the `/old/` directory was investigated through a web browser.

The directory was accessible, and directory listing was enabled. This made files stored within the directory visible.

The investigation identified a database backup named:

`mediroza_db_backup_2019.sql`

The SQL backup was downloaded using cURL for examination in the authorised testing environment.

### Proof of Exploitation

The downloaded SQL file was searched using command-line utilities, including `grep`.

The investigation identified the `mediroza_hr` database and two relevant tables:

- `staff`
- `shareholders`

This demonstrated that a sensitive database backup was accessible through the web server without adequate protection.

### Security Impact

- Unauthorised individuals could obtain internal database backups.
- Confidential organisational information could be disclosed.
- Employee and shareholder information could be exposed.
- Attackers could use the information for targeted phishing, social engineering or other malicious activities.

### Evidence

**Exposed Database Backup**

![Exposed Database Backup](screenshots/M3/dbbackup.png)

**Metadata Clue Leading to the Directory**

![Metadata Evidence](screenshots/M3/exiftool.png)

### Recommended Remediation

1. Remove database backups from publicly accessible web directories.
2. Store backups outside the web root.
3. Disable directory listing on the web server.
4. Apply strict access controls to backup files.
5. Encrypt database backups at rest.
6. Regularly scan web directories for accidentally exposed files.
7. Monitor access to sensitive backup locations.

---

## 3.6 Finding 6: Exposure of Employee and Shareholder Information

**Milestone:** M3 – Data Extraction and Server Exposure  
**Affected Database:** `mediroza_hr`  
**Risk Rating:** Critical

### Description

The exposed SQL backup contained employee and shareholder information.

The `staff` table contained records relating to 30 employees. The available fields included:

- Employee names.
- Email addresses.
- Phone numbers.
- National identification numbers.
- Job titles and departments.
- Monthly salaries.
- Employment details.

The `shareholders` table contained:

- Shareholder names.
- Shareholding percentages.
- Number of shares held.
- Ownership distribution.

### Proof of Exploitation

The two tables were examined locally after downloading the exposed SQL backup.

The results demonstrated that the publicly accessible database backup contained personal, financial and corporate information.

### Security Impact

The exposure of these records could result in:

- Identity theft.
- Targeted phishing and social engineering.
- Disclosure of confidential salary information.
- Financial fraud.
- Unauthorised disclosure of corporate ownership information.

### Evidence

**Staff Records and Salary Information**

![Staff Salary Records](screenshots/M3/staffsalaries.png)

**Shareholder and Ownership Information**

![Shareholder Information](screenshots/M3/shareholders.png)

### Recommended Remediation

1. Remove exposed database backups from public directories.
2. Restrict access to employee and shareholder records to authorised personnel.
3. Encrypt sensitive information at rest and during transmission.
4. Apply role-based access control.
5. Monitor and audit access to confidential records.
6. Establish secure backup storage and retention policies.
7. Redact personal information when preparing reports or sharing evidence.

---

# 04. RISK RATING

## 4.1 Risk Assessment Summary

The following table summarises the vulnerabilities identified during the assessment and their proposed risk ratings.

| No. | Vulnerability | Milestone | Risk Rating |
|---|---|---|---|
| 1 | SQL Injection | M1 | Critical |
| 2 | Patient Portal Authentication Bypass | M1 | Critical |
| 3 | Weak PDF Password Protection | M2 | High |
| 4 | Sensitive Information Disclosure Through Metadata | M3 | Medium |
| 5 | Publicly Accessible Database Backup | M3 | Critical |
| 6 | Exposure of Employee and Shareholder Information | M3 | Critical |

## 4.2 Justification of Risk Ratings

### Critical

The SQL Injection, authentication bypass and exposed database backup were rated Critical because they demonstrated the ability to access restricted application functionality or obtain sensitive information without appropriate protection.

The exposure of employee and shareholder records was also rated Critical because the information included personal, financial and corporate details.

### High

The PDF password protection weakness was rated High because all three documents were successfully recovered using a dictionary-based password recovery approach. This demonstrated that the existing password protection could be defeated.

### Medium

The metadata disclosure was rated Medium because the developer comment exposed internal information that could assist further investigation. Although the metadata itself did not directly grant access to the database, it provided a useful clue that led to the exposed directory.

*Note: These are qualitative training-assessment ratings based on the demonstrated impact and evidence. They are not presented as formal CVSS scores.*

---

# 05. RECOMMENDATIONS AND REMEDIATION

## 5.1 Secure SQL Queries

The application should use prepared statements and parameterized queries to prevent user input from changing the structure of SQL statements.

Direct concatenation of user input into database queries should be avoided.

## 5.2 Strengthen Authentication and Authorization

The Patient Portal should enforce secure authentication checks before granting access to restricted pages.

Authorization should also be checked whenever users attempt to access or download patient documents.

## 5.3 Improve Password and PDF Security

The organisation should enforce strong, unique passwords for protected documents and use modern encryption standards.

Sensitive documents should also be protected through access controls rather than relying only on PDF passwords.

## 5.4 Remove Sensitive Metadata

Documents should be inspected before being published or shared externally.

Unnecessary internal comments, usernames and other sensitive metadata should be removed.

## 5.5 Secure Database Backups

Database backups should never be stored in publicly accessible directories.

Backups should be stored outside the web root, encrypted and protected through strict access controls.

## 5.6 Disable Directory Listing

The web server should be configured to prevent visitors from viewing directory contents.

This reduces the risk of accidental exposure of backup files and other internal resources.

## 5.7 Protect Employee and Shareholder Information

Sensitive records should only be accessible to authorised personnel.

The organisation should implement role-based access control, encryption, monitoring and regular security audits.

## 5.8 Conduct Regular Security Assessments

The organisation should perform regular vulnerability assessments and penetration tests to identify weaknesses before they can be exploited.

Security testing should include authentication, input validation, access control, file exposure and backup protection.

---

# CONCLUSION

The NetworkWalks Cybersecurity Program assessment successfully demonstrated how multiple security weaknesses can be connected to create a wider security risk.

The exercise began with reconnaissance and identification of the target's authentication entry points. During M1, SQL Injection was identified and successfully exploited to bypass the Patient Portal login mechanism.

During M2, three password-protected PDF documents were examined. Their password hashes were extracted, their passwords were successfully recovered, and the documents were decrypted and verified.

During M3, metadata analysis revealed an internal developer comment that pointed to the `/old/` directory. Further investigation identified an exposed SQL database backup containing employee salary records and shareholder information.

The assessment also provided practical experience in troubleshooting Burp Suite Proxy Intercept, demonstrating the importance of understanding how proxy settings affect browser requests during penetration testing.

The findings demonstrate the importance of secure coding, strong authentication, proper document protection, metadata sanitization and secure database backup management.

Addressing the identified weaknesses would significantly improve the security of the simulated environment and reduce the risk of unauthorised access and information disclosure.

**Overall Assessment:** Critical Risk

**Milestone 4 Status:** Final Penetration Testing Report Prepared

---

# APPENDIX A: SCREENSHOT EVIDENCE DIRECTORY

The screenshots are organised into separate folders according to the milestone in which they were collected.

## M1 – Initial Access

Evidence includes reconnaissance, DNS enumeration, HTTP analysis, entry-point identification, SQL Injection testing, Burp Suite Repeater requests, server responses and Patient Portal access.

Directory:

`screenshots/M1/`

## M2 – PDF Encryption Analysis

Evidence includes PDF file inspection, encryption examination, password hash extraction, password recovery, decryption and final verification.

Directory:

`screenshots/M2/`

## M3 – Data Extraction and Server Exposure

Evidence includes PDF metadata examination, discovery and download of the exposed database backup, employee salary extraction and shareholder information extraction.

Directory:

`screenshots/M3/`

---

# APPENDIX B: EVIDENCE HANDLING

Passwords, extracted hashes, decrypted PDF documents and the downloaded SQL database backup are retained separately as assessment evidence.

They have not been reproduced in this report. Before publishing the repository, screenshots should be checked to ensure that they do not reveal passwords, hashes, personal information or other material that the training provider has not approved for public sharing.

---

**END OF MILESTONE 4 REPORT**
