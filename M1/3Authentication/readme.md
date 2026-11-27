### 🔎 Authentication Endpoints Reconnaissance

During the reconnaissance phase, two distinct authentication entry points were identified within the application:

| Portal | Endpoint |
|---|---|
| Staff Portal | `/staff/login.php` |
| Patient Portal | `/patient/login.php` |

### 👤 Patient Portal Analysis

The **Patient Portal** was selected for the initial authentication analysis.

When a user submits the login form, the browser sends an HTTP **POST request** to the server containing the following parameters in the request body:

- `username` – The user's login identifier.
- `password` – The user's authentication password.

### ⚙️ Authentication Process

The application receives the submitted credentials and checks them against the records stored in its backend database.

Based on the verification results:

1. The server receives the submitted username and password.
2. The application validates the credentials against the backend database.
3. If the credentials are valid, the application grants access by establishing an authenticated session.
4. If the credentials are invalid, access is denied.

### 📌 Key Observation

The application uses separate login endpoints for staff and patients. This provides two distinct authentication entry points that can be examined independently during security testing.