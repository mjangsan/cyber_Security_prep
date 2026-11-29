# OWASP crAPI – Lab Findings

Hands-on findings from testing a local instance of [OWASP crAPI](https://github.com/OWASP/crAPI) (Completely Ridiculous API), an intentionally vulnerable application. All testing was done in my own lab environment. Tools used: Burp Suite (with the JWT Editor extension).

## Summary

See also: [Key learnings & doubts answered](learnings-and-doubts.md).

| # | Finding | Endpoint(s) | Class |
|---|---------|-------------|-------|
| 1 | Weak password accepted by backend | signup | A07:2025 – Authentication Failures |
| 2 | No rate limit / CAPTCHA on signup | signup | A06:2025 – Insecure Design |
| 3 | User / email enumeration | signup | A07:2025 – Authentication Failures |
| 4 | JWT not properly validated (unsigned / empty token accepted, only `sub` checked) | all authenticated endpoints | Broken Authentication |
| 5 | BFLA – admin API reachable as a normal user | admin video delete | Broken Function Level Authorization |
| 6 | BOLA – other users' vehicles and dashboard | `/vehicle/vehicles`, `/user/dashboard` | Broken Object Level Authorization |
| 7 | Unrestricted file upload | `POST /identity/api/v2/user/videos` | Unrestricted Resource / File Upload |
| 8 | BOLA – other users' orders (return + refund abuse) | `/orders/{id}`, `/orders/all` | BOLA / business logic |
| 9 | Email change → account takeover | `/change_email`, `/verify-email-token` | BOLA / Broken Authentication |
| 10 | Password reset for any user via JWT manipulation | `/reset-password` | Broken Authentication |
| 11 | Mass assignment on order (quantity → credit inflation) | `PUT /orders/{id}` | Mass Assignment |
| 12 | Mechanic reports readable by any user | `GET /mechanic/mechanic_report?report_id={}` | BOLA |
| 13 | Excessive data exposure in community posts and video objects | community API, video object | Excessive Data Exposure |
| 14 | Duplicate email causes `MultipleObjectsReturned` on reset | `/forget-password` | Verbose errors / data integrity |
| 15 | OTP brute force via old API version | `/auth/v2/check-otp` | Improper Inventory Management |

---

## 1. Signup Weaknesses

Initial random test of the signup flow.

![Signup request and response](images/01.png)

![Signup frontend validation](images/02.png)

![Signup backend response](images/03.png)

![Signup weak password accepted](images/04.png)

**Observation:** The frontend enforces strong-password rules during signup, but the backend does not check them and accepts a simple password.

### Findings from the signup endpoint

| # | Vulnerability | What it lets an attacker do | OWASP Top 10:2025 |
|---|---------------|-----------------------------|-------------------|
| 1 | Weak password allowed on backend | Create accounts with `1234`, making account takeover easy | A07:2025 – Authentication Failures |
| 2 | No rate limit / CAPTCHA on signup | Script thousands of fake accounts (automation abuse / DoS) | A06:2025 – Insecure Design |
| 3 | User / email enumeration | Extract a list of valid registered users from error messages | A07:2025 – Authentication Failures |

---

## 2. BFLA – Deleting a User's Video via the Admin API

![Admin API video delete request](images/05.png)

![Admin API video delete response](images/06.png)

---

## 3. BFLA – Acting on Another User's Data (State-Dependent)

![Impersonating another user](images/07.png)

I impersonated another user by changing the email in the JWT using the JWT Editor extension. **Important note:** an *unsigned* token is accepted as valid.

![Unsigned token accepted](images/08.png)

### Unrestricted file upload

`POST /identity/api/v2/user/videos` accepts any type of file. This could allow uploading arbitrary malicious files (e.g. a vulnerable script).

![Upload request](images/09.png)

![Upload accepted](images/10.png)

![Upload response](images/11.png)

An error message revealed which action/parameters the endpoint expects.

![Error message leaking information](images/12.png)

### Admin API accessible as a normal user

The JWT is not checked at all for the admin API. The state-dependent role check is not implemented: I accessed the admin API as a regular user, with no need to forge an admin token.

---

## 4. BOLA – Vehicles and Dashboard of Other Users

I was able to see other users' vehicle details by manipulating the token.

**Endpoint:** `GET /identity/api/v2/vehicle/vehicles`

![Other user's vehicles](images/13.png)

I was also able to access another user's dashboard with `GET /identity/api/v2/user/dashboard`, which reveals (state-dependent) personal data:

```json
{"id":15,"name":"dfdafad","email":"testyou@example.com","number":"4654645645","picture_url":null,"video_url":null,"video_name":null,"available_credit":100.0,"video_id":0,"role":"ROLE_USER"}
```

### Token validation behaviour

The backend processes an **empty token**: it contains no user details, yet the response says "email not registered".

![Empty token processed](images/14.png)

The backend only checks the `sub` claim of the token, not the other claims (`iat`, `exp`, `role`).

![Only sub is checked](images/15.png)

### Impersonating an enumerated user

I used the signup enumeration ("email is already taken") to discover that `test@example.com` exists, then impersonated this user and accessed the dashboard.

![Impersonated dashboard](images/16.png)

The dashboard exposes the user's `video_id`, so their video can be deleted via the admin API (see section 2).

Likewise, I accessed the vehicle details:

![Impersonated vehicle details](images/17.png)

---

## 5. Multi-User BOLA – Orders

![Order discovery](images/18.png)

From the response above I learned that the test user has an order with ID `4`.

![Order return on victim account](images/19.png)

I then placed a return on the victim's account.

---

## 6. Account Takeover via Change Email

**Properties:** state-dependent, sequence-dependent, multi-user. The target user must exist, and their email can be obtained from the signup error message (see section 1).

`/change_email` is vulnerable: it can be called for any existing user to generate the token that changes their email. An attacker can set it to an address they control (e.g. `emailHijacking@attacker.com`), receive the token there, and use it to take over the account.

![Change email request](images/20.png)

Once the token is received by email, the new address is verified with the token via `/verify-email-token`.

![Verify email token](images/21.png)

![Verify email token – JWT error](images/22.png)

I encountered a JWT validation error ("Email address param doesn't belong to the user"), which confirms the endpoint does check the JWT during verification.

> **Note:** the JWT must also be modified to match the changed email when verifying the token.

---

## 7. Password Reset for Any User

**Vulnerable endpoint:** `/reset-password` (state-dependent)

Any existing user's password can be changed by manipulating the JWT, as shown below. Combined with the backend accepting weak passwords (section 1), this makes takeover trivial.

![Reset password via JWT manipulation](images/23.png)

---

## 8. Returning an Order and Getting a Refund

`/orders/all` lists all orders placed and their status.

The goal is to change the status from `return_pending` to `returned`. I was initially unsure whether it should be `return_processed` or `completed`; those did not work. `POST /orders/{id}` did not work either, but `PUT` did, with a JSON body `{"status": "returned"}`.

![Order status changed via PUT](images/24.png)

Additionally, I increased the `quantity` field to push my credit up to 1000 (mass assignment / business-logic flaw).

---

## 9. Accessing Mechanic Reports

The response of the *contact mechanic* endpoint exposed the report endpoint.

![Contact mechanic response](images/25.png)

`GET /mechanic/mechanic_report?report_id={}` returns other users' reports.

![Other user's report](images/26.png)

---

## 10. Sensitive Data Exposure

The community post endpoint exposes sensitive information about other users.

![Community post data](images/27.png)

From it we can obtain a user's UUID/VIN, then view that user's vehicle details through the location endpoint.

![Vehicle location via UUID](images/28.png)

Using the VIN, the mechanic reports of other users' vehicles can also be viewed.

![Mechanic reports via VIN](images/29.png)

A user can also see sensitive backend parameters of the video object.

![Sensitive video parameters](images/30.png)

---

## Remediation by Finding

| # | Finding | Root cause | Impact | Fix |
|---|---------|-----------|--------|-----|
| 1 | Weak password accepted | Password policy only in frontend | Easy account takeover / spraying | Enforce length and complexity on the server; check against breached-password lists |
| 2 | No rate limit / CAPTCHA on signup | No bot or abuse controls | Mass fake accounts, DB bloat (DoS) | Rate limit per IP/device, CAPTCHA, email verification |
| 3 | User / email enumeration | Distinct "already taken" / "not registered" errors | Harvest valid users, enables later attacks | Generic responses, uniform timing, rate limiting |
| 4 | JWT not validated | Signature not verified, `alg: none` / empty token accepted, only `sub` used | Impersonate any user | Verify signature with a fixed algorithm, reject unsigned/empty tokens, validate `exp`, `iss`, `role` |
| 5 | Admin API usable by normal users (BFLA) | No role check on admin routes | Delete other users' data | Server-side role-based access control; deny by default |
| 6 | Other users' vehicles / dashboard (BOLA) | Object returned without ownership check | PII and vehicle data leak | Derive the user from the *verified* token; check ownership on every object |
| 7 | Unrestricted file upload | No type/content validation | Malicious file upload, possible RCE or stored attacks | Allow-list extensions and MIME types, verify content, rename files, store outside web root, size limits |
| 8 | Order BOLA + status change | Client can set `status`; no ownership check | Fraudulent returns/refunds | Ownership check; state machine; users cannot set status directly |
| 9 | Change-email takeover | Token issued for any user; no authorization or re-auth | Full account takeover | Require auth + current password/OTP; send verification to the *current* email; unique email constraint |
| 10 | Reset password for any user via JWT | Trusts forged JWT; weak password accepted | Account takeover | Verify JWT; require valid reset token/OTP bound to user; enforce password policy |
| 11 | Mass assignment (`quantity` -> credit) | Server binds client fields directly | Credit inflation, fraud | Explicit request schemas/allow-lists; compute amounts server-side |
| 12 | Mechanic reports readable by anyone | `report_id` trusted without ownership check | Data leak | Ownership check; unpredictable IDs (UUID) |
| 13 | Excessive data exposure | API returns full objects | Leaks UUID/VIN, backend params | Return only needed fields (DTOs); don't expose internal IDs |
| 14 | Duplicate email / `MultipleObjectsReturned` | No `UNIQUE` constraint, unhandled exception | Reset lockout, info leak (CWE-209) | `UNIQUE` index, handle exceptions, generic error |
| 15 | OTP brute force via `v2` | Old API version lacks rate limit | Account takeover | Retire/guard old versions, API inventory, rate limit + lockout, longer OTP with short expiry |

## Disclaimer

These findings were produced against an intentionally vulnerable training application in a private lab, for educational purposes only. Do not test systems you do not own or have explicit permission to test.
