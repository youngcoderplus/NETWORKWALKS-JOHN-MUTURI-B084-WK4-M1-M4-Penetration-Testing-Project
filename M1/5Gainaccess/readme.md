### 🚨 SQL Injection – Authentication Bypass

#### 🔓 Exploitation Method

The identified SQL Injection vulnerability was successfully exploited to bypass the login mechanism.

The following test credentials were submitted through the Patient Portal login form:

| Field | Payload |
|---|---|
| Username | `admin'-- -` |
| Password | `x` |

#### ⚙️ How the Payload Works

The payload works by manipulating the SQL query structure:

1. `admin` – Supplies the username value.
2. `'` – Closes the existing SQL string.
3. `-- -` – Introduces an SQL comment, causing the remaining query conditions to be ignored.

As a result, the password verification condition was bypassed.

#### 📡 Server Response

After submitting the payload, the server returned the following HTTP response:

```http
HTTP/1.1 302 Found
Location: portal.php
```

The `302 Found` response indicated that the application was redirecting the request to `portal.php`.

#### <badge color="danger">Critical Finding</badge> Unauthorized Dashboard Access

Following the redirect granted access to the restricted **Patient Portal dashboard** without providing valid authentication credentials.

This confirmed that the SQL Injection vulnerability could be used to bypass the application's authentication mechanism.

#### 🔴 Security Impact

- **Authentication Bypass:** Unauthorized users can access protected areas.
- **Unauthorized Access:** Restricted Patient Portal functionality becomes accessible.
- **Data Exposure:** Patient information may be at risk.
- **Access Control Failure:** The application fails to properly verify user credentials before granting access.

#### 🛡️ Recommended Remediation

1. Use prepared statements and parameterized SQL queries.
2. Implement secure server-side authentication checks.
3. Store passwords using strong password hashing algorithms.
4. Avoid exposing database errors to users.
5. Apply proper session management and access controls.

**Conclusion:** The successful authentication bypass demonstrates a critical SQL Injection vulnerability that allows unauthorized access to the Patient Portal dashboard.