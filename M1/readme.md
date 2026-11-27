> **Educational Disclaimer:** This project documents a simulated penetration-testing exercise conducted as part of cybersecurity training through NetworkWalks. Mediroza General Hospital (`medirozahospital.com`) is presented as a fictional training target, and the records referenced in this assessment are understood to be synthetic training data. Testing activities were limited to the authorized training scope.



# MILESTONE 1: INITIAL ACCESS
## Security Assessment Report

**Target:** `medirozahospital.com`  
**Milestone:** M1 – Initial Access  
**Assessment Areas:** Reconnaissance, Entry Point Identification, Authentication Testing, Input Validation and Gaining Access.

---

## Table of Contents

1. [Reconnaissance](#1-reconnaissance)
2. [Entry Points Identification](#2-entry-points-identification)
3. [Authentication Testing](#3-authentication-testing)
4. [Input Validation](#4-input-validation)
5. [Gaining Access](#5-gaining-access)
6. [Overall Findings](#6-overall-findings)
7. [Conclusion](#7-conclusion)

---

# 1. RECONNAISSANCE

**Target:** `medirozahospital.com`

**Objective:** To gather publicly available information about the target domain, identify its DNS infrastructure, determine its web server technology and examine its HTTP responses.

### 1.1 WHOIS Enumeration

**Tool:** WHOIS

**Findings:**

- Registrar: Namecheap Inc.
- Domain creation date: 14 August 2026.
- Domain expiry date: 14 August 2027.
- Name servers: DNS1.NAMECHEAPHOSTING.COM and DNS2.NAMECHEAPHOSTING.COM.
- Domain status: `clientTransferProhibited`.
- DNSSEC: Unsigned.

**Evidence:**

![WHOIS Enumeration](1Reconnaissance/Screenshots/whois.png)

### 1.2 DNS Enumeration

**Tool:** Nslookup

**Findings:**

- Resolved IP address: `199.188.201.16`.
- DNS server used: `8.8.8.8`.

**Evidence:**

![Nslookup Results](1Reconnaissance/Screenshots/nslookup.png)

### 1.3 HTTP Header Analysis

**Tool:** cURL

**Findings:**

- HTTP response: `200 OK`.
- Web server: LiteSpeed.
- Content type: `text/html`.

**Evidence:**

![cURL HTTP Header Analysis](1Reconnaissance/Screenshots/curl.png)

### 1.4 Website Technology Identification

**Tool:** WhatWeb

**Findings:**

- Identified technology: LiteSpeed.
- Response received: `403 Forbidden`.

**Evidence:**

![WhatWeb Results](1Reconnaissance/Screenshots/whatweb.png)

### 1.5 Web Application Firewall Detection

**Tool:** Wafw00f

**Findings:**

- Assessment encountered a connection timeout.
- WAF identification: Inconclusive.

**Evidence:**

![Wafw00f Results](1Reconnaissance/Screenshots/wafw00f.png)

### 1.6 DNS Enumeration

**Tool:** DNSRecon

**Findings:**

- DNSSEC: Not configured.
- SOA record identified.
- Name server identified.
- MX record identified.
- DMARC record identified with policy `p=none`.
- No SRV records found.

**Evidence:**

![DNSRecon Results](1Reconnaissance/Screenshots/dnsrecon.png)

### 1.7 Reconnaissance Conclusion

The reconnaissance phase identified the domain registrar, DNS infrastructure, resolved IP address and web server technology.

Some assessments returned restricted responses or connection timeouts, which were recorded for further consideration.

The collected information provided a foundation for identifying the application's exposed entry points and examining its authentication mechanisms.

---

# 2. ENTRY POINTS IDENTIFICATION

**Objective:** To identify accessible authentication entry points and examine the HTTP requests and responses associated with the application's login functionality.

**Tool:** Burp Suite Community Edition

### 2.1 Patient Portal – Entry Point Identification

**Endpoint:** `/patient/login.php`  
**HTTP Method:** GET  
**Response Status:** `200 OK`

**Observations:**

- The Patient Portal login page is accessible from the hospital homepage.
- The endpoint uses a PHP file (`login.php`).
- The request uses HTTPS and HTTP/2.
- The server returned a successful response.

**Evidence:**

![Burp Suite HTTP Proxy History](2Entrypoints/Screenshots/burpsuitproxthttphistory.png)

![Patient Portal HTTP History](2Entrypoints/Screenshots/patientburphttphistory.png)

### 2.2 Staff Portal – Entry Point Identification

A second authentication endpoint was identified for staff members.

**Endpoint:** `/staff/login.php`

**Observations:**

- A separate login endpoint exists for staff authentication.
- The application maintains distinct login entry points for patients and staff.

**Evidence:**

![Staff Portal HTTP History](2Entrypoints/Screenshots/staffburphttphistory.png)

### 2.3 Entry Points Conclusion

Two distinct authentication entry points were identified:

| Portal | Endpoint |
|---|---|
| Staff Portal | `/staff/login.php` |
| Patient Portal | `/patient/login.php` |

The Patient Portal was selected for further authentication testing.

---

# 3. AUTHENTICATION TESTING

**Objective:** To understand how the application processes login requests and evaluates submitted credentials.

### 3.1 Authentication Endpoints Reconnaissance

During the assessment, two distinct authentication entry points were identified within the application.

| Portal | Endpoint |
|---|---|
| Staff Portal | `/staff/login.php` |
| Patient Portal | `/patient/login.php` |

### 3.2 Patient Portal Analysis

The Patient Portal was selected for the initial authentication analysis.

When a user submits the login form, the browser sends an HTTP **POST request** to the server containing the following parameters in the request body:

- `username` – The user's login identifier.
- `password` – The user's authentication password.

### 3.3 Authentication Process

The application's authentication process involves the following steps:

1. The server receives the submitted username and password.
2. The application checks the credentials against its backend database.
3. If the credentials are valid, the application establishes an authenticated session.
4. If the credentials are invalid, access should be denied.

### 3.4 Key Observation

The application uses separate login endpoints for staff and patients. These represent two distinct authentication entry points that can be examined independently.

The Patient Portal was selected for subsequent input validation and authentication security testing.

---

# 4. INPUT VALIDATION

**Objective:** To examine how the application handles unexpected user input and determine whether its authentication form properly protects against SQL Injection.

### 4.1 SQL Injection (SQLi) Vulnerability Testing

**Testing Method:** Single Quote (`'`) Injection

To test how the application handles user input, a single quote (`'`) was entered into the username field.

The application returned the following verbose error message:

```text
Warning: mysqli_query():
You have an error in your SQL syntax....
```

**Evidence:**

![SQL Injection Error Message](4inputvalidation/sqlerror.png)

### 4.2 Vulnerability Identified

The database error indicates a potential **SQL Injection (SQLi)** vulnerability.

The response suggests that user input may be incorporated into backend MySQL queries without adequate parameterization.

This behaviour exposes internal database error information and indicates improper input handling.

### 4.3 Potential Security Impact

- **Database Exposure:** An attacker may manipulate SQL queries.
- **Authentication Bypass:** Login mechanisms may be vulnerable to manipulation.
- **Data Disclosure:** Sensitive database information could potentially be exposed.
- **Database Manipulation:** Depending on database permissions, unauthorized changes may be possible.

### 4.4 Recommended Remediation

1. Implement prepared statements with parameterized queries.
2. Avoid directly concatenating user input into SQL queries.
3. Validate user input on the server side.
4. Disable verbose database error messages in production.
5. Apply the principle of least privilege to database accounts.

### 4.5 Input Validation Conclusion

The application exposed an internal SQL syntax error after unexpected input was submitted.

This finding indicated a potential SQL Injection vulnerability, which was subsequently investigated during authentication testing.

---

# 5. GAINING ACCESS

**Objective:** To evaluate whether the identified SQL Injection vulnerability could compromise the Patient Portal authentication mechanism and expose restricted application functionality.

### 5.1 SQL Injection – Authentication Bypass

The identified SQL Injection vulnerability was successfully exploited to bypass the login mechanism in the assessed environment.

The following test inputs were submitted through the Patient Portal login form:

| Field | Test Input |
|---|---|
| Username | `admin'-- -` |
| Password | `x` |

### 5.2 How the Payload Works

The payload manipulates the structure of the SQL query:

1. `admin` – Supplies the username value.
2. `'` – Closes the existing SQL string.
3. `-- -` – Introduces an SQL comment, causing the remaining query conditions to be ignored.

This resulted in the password verification condition being bypassed.

### 5.3 Server Response

After submitting the test inputs, the server returned the following HTTP response:

```http
HTTP/1.1 302 Found
Location: portal.php
```

The `302 Found` response indicated that the application was redirecting the request to `portal.php`.

### 5.4 Unauthorized Dashboard Access

Following the redirect granted access to the restricted Patient Portal dashboard without providing valid authentication credentials.

This confirmed that the SQL Injection vulnerability could be used to bypass the application's authentication mechanism.

**Evidence 1: Burp Suite Response**

![Burp Suite Server Response](5Gainaccess/screenshots/burpresponse.png)

**Evidence 2: Burp Suite Repeater**

![Burp Suite Repeater](5Gainaccess/screenshots/repeater.png)

**Evidence 3: Patient Portal Lab Reports Page**

![Lab Reports Page](5Gainaccess/screenshots/labreportpage.png)

### 5.4.1 Patient Lab Reports – Evidence of Access

Following the successful authentication bypass, access to the Patient Portal's lab reports section was observed.

Three PDF documents were identified in the lab reports directory:

| Document | File |
|---|---|
| Patient Report 1 | `patient_report_1.pdf` |
| Patient Report 2 | `patient_report_2.pdf` |
| Patient Report 3 | `patient_report_3.pdf` |

**Available PDF Evidence:**

- [View Patient Report 1](pdfs/patient_report_1.pdf)
- [View Patient Report 2](pdfs/patient_report_2.pdf)
- [View Patient Report 3](pdfs/patient_report_3.pdf)

**Observation:**

The presence of these documents demonstrates that the Patient Portal exposes downloadable laboratory report resources following access to the restricted area.

**Security Concern:**

If these documents contain real patient information, unauthorized access could result in exposure of confidential medical records. Appropriate authentication and authorization controls should protect every report.

### 5.5 Security Impact

- **Authentication Bypass:** Unauthorized users may access protected areas.
- **Unauthorized Access:** Restricted Patient Portal functionality becomes accessible.
- **Data Exposure:** Patient information and medical records may be at risk.
- **Access Control Failure:** The application fails to properly verify user credentials before granting access.

### 5.6 Recommended Remediation

1. Use prepared statements and parameterized SQL queries.
2. Implement secure server-side authentication checks.
3. Store passwords using strong password hashing algorithms.
4. Avoid exposing database errors to users.
5. Apply proper session management and access controls.
6. Enforce appropriate authorization checks before displaying sensitive patient information.

### 5.7 Gaining Access Conclusion

The assessment demonstrated that the identified SQL Injection vulnerability could be exploited to bypass Patient Portal authentication.

The application redirected the request to `portal.php`, and access to the restricted dashboard was observed.

This represents a critical authentication security weakness requiring immediate remediation.

---

# 6. OVERALL FINDINGS

The following table summarizes the key observations made during Milestone 1.

| Assessment Area | Finding | Result |
|---|---|---|
| WHOIS | Domain registration information identified | Completed |
| DNS Enumeration | DNS infrastructure identified | Completed |
| HTTP Analysis | LiteSpeed server identified | Completed |
| Technology Identification | LiteSpeed identified; 403 response | Completed |
| WAF Detection | Connection timeout | Inconclusive |
| Entry Points | Staff and Patient login endpoints identified | Completed |
| Authentication | POST-based login mechanism examined | Completed |
| Input Validation | SQL syntax error exposed | Potential SQLi |
| Gaining Access | Authentication bypass demonstrated | Confirmed |

### Key Security Findings

**1. SQL Injection Vulnerability**

The application returned an internal MySQL syntax error when unexpected input was submitted.

**2. Authentication Bypass**

The login mechanism was bypassed through SQL Injection, allowing access to a restricted Patient Portal dashboard.

**3. Information Disclosure**

Verbose database errors exposed internal application implementation details.

**4. Insufficient Authentication Controls**

The observed authentication behaviour indicates inadequate protection against SQL query manipulation.

---

# 7. CONCLUSION

Milestone 1 focused on the initial assessment of `medirozahospital.com`, beginning with reconnaissance and progressing through entry point identification, authentication testing, input validation and gaining access.

The reconnaissance phase identified important information about the target's domain registration, DNS infrastructure and web server technology.

Two authentication entry points were identified: the Staff Portal and Patient Portal. Further testing focused on the Patient Portal, where an SQL Injection weakness was identified through an exposed database error.

Subsequent testing demonstrated that the vulnerability could be exploited to bypass authentication and access the restricted Patient Portal dashboard.

The findings highlight significant weaknesses in input handling and authentication security. Immediate remediation through prepared statements, secure authentication controls and proper session management is recommended.

**Milestone 1 Result:** Initial access was demonstrated through an authentication bypass associated with SQL Injection.

---

*End of Milestone 1 Report.*