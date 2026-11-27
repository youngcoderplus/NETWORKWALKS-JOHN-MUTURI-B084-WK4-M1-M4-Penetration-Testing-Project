# MILESTONE 1: INITIAL ACCESS
## 1.1 RECONNAISSANCE

**Target:** medirozahospital.com

**Objective:** To gather publicly available information about the target domain, identify its DNS infrastructure, determine its web server technology and examine its HTTP responses.

### 1. WHOIS
**Tool:** WHOIS

**Findings:**
- Registrar: Namecheap Inc.
- Domain creation date: 14 August 2026.
- Domain expiry date: 14 August 2027.
- Name servers: DNS1.NAMECHEAPHOSTING.COM and DNS2.NAMECHEAPHOSTING.COM.
- Domain status: clientTransferProhibited.
- DNSSEC: Unsigned.

### 2. DNS Enumeration
**Tool:** Nslookup

**Findings:**
- Resolved IP address: 199.188.201.16.
- DNS server used: 8.8.8.8.

### 3. HTTP Header Analysis
**Tool:** cURL

**Findings:**
- HTTP response: 200 OK.
- Web server: LiteSpeed.
- Content type: text/html.

### 4. Website Technology Identification
**Tool:** WhatWeb

**Findings:**
- Identified technology: LiteSpeed.
- Response received: 403 Forbidden.

### 5. Web Application Firewall Detection
**Tool:** Wafw00f

**Findings:**
- Assessment encountered a connection timeout.
- WAF identification: Inconclusive.

### 6. DNS Enumeration
**Tool:** DNSRecon

**Findings:**
- DNSSEC: Not configured.
- SOA record identified.
- Name server identified.
- MX record identified.
- DMARC record identified with policy p=none.
- No SRV records found.

### 7. Conclusion

The reconnaissance phase identified the domain registrar, DNS infrastructure, resolved IP address and web server technology. Some assessments returned restricted responses or connection timeouts, which were recorded for further consideration.

Further investigation is required to identify the application's exposed entry points and assess its security controls.