# crAPI API Security Notes

Study notes and hands-on lab findings from testing [OWASP crAPI](https://github.com/OWASP/crAPI), a deliberately vulnerable API for learning API security.

## Contents

| File | Description |
|------|-------------|
| [docs/study-notes.md](docs/study-notes.md) | Theory notes: client vs. server-side validation, signup attack chains, verbose errors, password reset / email BOLA, OTP brute force via API version downgrade |
| [docs/crapi-findings.md](docs/crapi-findings.md) | Lab write-up with screenshots: weak passwords, enumeration, JWT flaws, BFLA, BOLA, account takeover, mass assignment, data exposure |
| [docs/learnings-and-doubts.md](docs/learnings-and-doubts.md) | Key learnings and answers to "why did the server return this response?" |
| [docs/images/](docs/images) | Screenshots referenced by the findings |

## Topics covered

- OWASP Top 10:2025 – A06 Insecure Design, A07 Authentication Failures
- OWASP API Security – BOLA, BFLA, Improper Inventory Management, Mass Assignment, Excessive Data Exposure
- JWT manipulation (unsigned / empty tokens, claim tampering) with Burp Suite + JWT Editor
- CWE-521, CWE-204, CWE-209, CWE-799

## Disclaimer

For educational purposes only. All testing was performed against an intentionally vulnerable application in a private lab. Only test systems you own or have written permission to test.
