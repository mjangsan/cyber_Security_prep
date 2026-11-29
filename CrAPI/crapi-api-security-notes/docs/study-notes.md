# Web & API Security Study Notes: Authentication Flaws

Study notes covering authentication weaknesses found while testing [OWASP crAPI](https://github.com/OWASP/crAPI), a deliberately vulnerable API built for training.

## Table of Contents

1. [Client-Side vs. Server-Side Password Validation](#1-client-side-vs-server-side-password-validation)
2. [Chaining Signup Endpoint Vulnerabilities](#2-chaining-signup-endpoint-vulnerabilities)
3. [Database Integrity & Verbose Error Handling](#3-database-integrity--verbose-error-handling-multipleobjectsreturned)
4. [crAPI Lab Notes: Password Reset & Email BOLA](#4-crapi-lab-notes-password-reset--email-bola)

---

## 1. Client-Side vs. Server-Side Password Validation

- **Core principle:** Frontend validation only improves user experience (UX) and is never a security boundary. Any user or attacker can intercept or replay HTTP requests using browser DevTools (Copy as cURL), Postman, or Burp Suite to bypass JavaScript checks.
- **Vulnerability:** Missing server-side password policy enforcement (CWE-521: Weak Password Requirements).
- **OWASP Top 10:2025 mapping:** A07:2025 – Authentication Failures.
- **Remediation:** Enforce identical minimum length and complexity checks on the backend before hashing or storing credentials in the database.

## 2. Chaining Signup Endpoint Vulnerabilities

Testing a single registration endpoint (`POST /api/signup`) can reveal three distinct weaknesses that combine into a higher-impact attack chain:

| # | Flaw | CWE | OWASP Top 10:2025 | Security Impact |
|---|------|-----|-------------------|-----------------|
| 1 | Weak backend password policy | CWE-521 | A07:2025 – Authentication Failures | Accounts created via direct API calls can use weak passwords (e.g. `1` or `1234`). |
| 2 | User / email enumeration | CWE-204 | A07:2025 – Authentication Failures | Distinct error responses ("Email already registered") confirm valid user accounts. |
| 3 | Missing rate limiting / bot controls | CWE-799 | A06:2025 – Insecure Design | Enables automated bulk account creation (OAT-019) and database resource exhaustion (DoS). |

### How the attack chain works

1. **Reconnaissance (user enumeration + no rate limit):** An attacker feeds a list of target emails into the signup API to harvest a verified list of active users.
2. **Account takeover (password spraying):** Using the verified email list, the attacker tests 2–3 common weak passwords (`1234`, `password`, `welcome1`) across all accounts without triggering account lockouts, compromising any user whose account bypassed frontend password rules.
3. **Platform abuse (mass signups):** Attackers script thousands of disposable or `+`-alias accounts (`attacker+1@gmail.com`) to spam, drain free tiers, or bloat the database.

## 3. Database Integrity & Verbose Error Handling (MultipleObjectsReturned)

**Scenario:** Sending `POST /forget-password` with `{"email": "target@example.com"}` returns an error stating the query matched more than one record.

**Root cause:**

1. The `email` column in the database lacks a `UNIQUE` constraint, allowing duplicate rows with identical email addresses.
2. The backend uses a single-object ORM lookup (e.g. Django's `.get()`), which throws an unhandled exception when two or more rows match.

**Can a normal HTTP request fetch just the first record?**
No. The `LIMIT` / `.first()` logic is hardcoded on the server and both rows share the exact same email value, so a standard JSON body `{"email": "..."}` cannot instruct the database to return only one row (unless the endpoint suffers from arbitrary ORM filter injection / mass assignment).

**Classification (bug vs. breach):**

- **Functional bug:** Permanently locks affected users out of resetting their passwords (denial of service).
- **Low-severity security finding:** Leaks internal framework details (CWE-209: Information Exposure Through an Error Message) and confirms account existence (CWE-204), though it is not a direct data breach.

## 4. crAPI Lab Notes: Password Reset & Email BOLA

### Root cause of the crAPI duplicate-email error

- In OWASP crAPI, the Change Email endpoint lacks both proper object-level authorization (BOLA) and a database uniqueness check.
- Updating two different user accounts to the same email address causes `POST /identity/api/auth/forget-password` to crash with a multi-record query error.
- **Recovery:** Change one of the two accounts back to a dummy email via the Change Email API, or reset the lab database:

  ```bash
  docker-compose down -v && docker-compose up -d
  ```

### Intended Challenge 3 walkthrough (account takeover via improper inventory management)

1. **Enumerate the victim email:** Locate another user's email address leaked in the Community API responses (e.g. `adam007@example.com`).
2. **Trigger OTP generation:** Send a `POST` to `/identity/api/auth/forget-password` with the victim's email to generate a 4-digit OTP (0000–9999).
3. **Bypass rate limiting via API version downgrade:**
   - The current endpoint `/identity/api/v3/auth/check-otp` enforces strict rate limiting.
   - Change `v3` to `v2` (`/identity/api/v2/auth/check-otp`) to exploit Improper Inventory Management (OWASP API9) and brute-force the 4-digit OTP without throttling, then set a new password for the victim account.
