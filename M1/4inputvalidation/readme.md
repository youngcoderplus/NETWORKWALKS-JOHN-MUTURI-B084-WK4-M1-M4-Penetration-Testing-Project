### 🔍 SQL Injection (SQLi) Vulnerability Testing

**Testing Method:** Single Quote (`'`) Injection

To test how the application handles user input, a single quote (`'`) was entered into the **Username** field to break out of the expected SQL string.

The application responded with the following verbose error message:

```text
Warning: mysqli_query():
You have an error in your SQL syntax....
```

#### ⚠️ Vulnerability Identified

This behaviour indicates a potential **SQL Injection (SQLi)** vulnerability.

The error suggests that the application may be directly concatenating raw user input into backend MySQL queries without properly using prepared statements or parameterized queries.

#### 🔴 Security Impact

- **Database Exposure:** An attacker may manipulate SQL queries.
- **Authentication Bypass:** Login mechanisms may be vulnerable to manipulation.
- **Data Disclosure:** Sensitive database information could potentially be exposed.
- **Database Manipulation:** Depending on database permissions, unauthorized changes may be possible.

#### 🛡️ Recommended Remediation

1. Implement prepared statements with parameterized queries.
2. Avoid directly concatenating user input into SQL queries.
3. Validate and sanitize user input.
4. Disable verbose database error messages in production.
5. Apply the principle of least privilege to database accounts.

**Conclusion:** The application exposes internal SQL error details when unexpected input is submitted. This is an indication of improper input handling and a potential SQL Injection vulnerability that requires further validation.