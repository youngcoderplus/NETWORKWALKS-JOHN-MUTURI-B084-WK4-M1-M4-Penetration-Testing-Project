### Patient Portal – Entry Point Identification

**Tool:** Burp Suite Community Edition  
**Endpoint:** `/patient/login.php`  
**HTTP Method:** GET  
**Response Status:** 200 OK

**Observations:**
- The Patient Portal login page is accessible from the hospital homepage.
- The endpoint uses a PHP file (`login.php`).
- The request uses HTTPS and HTTP/2.
- The server returned a successful response.

**Conclusion:**

The Patient Portal login page is an identified entry point to the website. 
Further authentication testing would require an approved test account and confirmation of the permitted testing environment.