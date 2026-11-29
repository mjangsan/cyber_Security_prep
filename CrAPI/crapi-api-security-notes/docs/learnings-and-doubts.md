# Key Learnings & Doubts Answered

Companion to [crapi-findings.md](crapi-findings.md). Part 1 lists the main lessons. Part 2 answers the recurring question while testing: **"Why did the server return this response, and what does it mean?"**

> Explanations are based on how crAPI and typical JWT/REST backends behave. Check them against the matching screenshot in your own lab.

---

## Part 1 – Key Learnings

1. **The frontend is not a security boundary.** Password rules, hidden buttons and disabled fields only guide honest users. The backend must re-check everything.
2. **A JWT is only trustworthy if its signature is verified.** Every claim (`sub`, `role`, `exp`) is attacker-controlled input until then. crAPI accepted unsigned and empty tokens and used only `sub` to identify the user.
3. **Authentication is not authorization.** "Who are you?" (valid token) and "are you allowed to do this to this object?" are separate checks. Missing the second one gives BOLA and BFLA.
4. **BOLA vs BFLA.**
   - BOLA (object level): I can access *someone else's object* (their vehicle, order, report) by changing an ID or token.
   - BFLA (function level): I can call a *function I should not have*, such as an admin endpoint, as a normal user.
5. **Error messages are an information source.** "Email already taken", "email not registered", `MultipleObjectsReturned` and "param doesn't belong to the user" each reveal how the backend works and which users exist.
6. **Findings chain.** Enumeration gives valid emails, the JWT flaw lets me impersonate them, weak passwords make reset trivial, and the admin API lets me delete their data. Low-severity findings become critical together.
7. **Never trust client-supplied fields.** `quantity` and `status` in an order update were accepted as-is (mass assignment). Server-side rules should decide allowed values and transitions.
8. **HTTP method matters.** The same URL can behave differently for `GET`, `POST` and `PUT`. Try all methods on an endpoint.
9. **Old API versions are attack surface.** `v2` lacked the rate limit that `v3` had, so the OTP could be brute-forced.
10. **Look for leaked identifiers.** Community posts, "contact mechanic" responses and dashboards leaked UUIDs, VINs and report IDs, which unlock other endpoints.
11. **Testing method:** map endpoints, change one thing at a time (token, ID, method, version, body field), and ask "what did the server trust that it shouldn't have?"

---

## Part 2 – Doubts: "Why did it return this response?"

### Signup

**Q1. Why does signup say "email already taken"? What does it mean for security?**
The server checks the database for the email and tells you the result. That is user enumeration: you can test any email and learn whether it has an account. A safer design returns a neutral message ("if this email is valid, we've sent a link").

**Q2. Why did the backend accept a weak password like `1234` when the website refused it?**
The strength check exists only in the JavaScript. Sending the request straight to the API skips the browser, and the backend has no matching check.

### JWT behaviour

**Q3. Why was an unsigned token accepted?**
The server decodes the token but does not verify the signature (or accepts `alg: none`). It trusts whatever the payload says, so I can edit the claims freely.

**Q4. Why does an empty token return "email not registered" instead of "unauthorized"?**
The server still decodes it and looks up the user from the `sub`/email value. There is nothing there, so the lookup fails with a *lookup* error, not an *authentication* error. That means authentication isn't enforced as a gate, only the later database lookup fails.

**Q5. What does "it only checks `sub`" mean?**
Of the claims (`iat`, `exp`, `role`, `sub`), the backend only uses `sub` to decide who you are. Changing `sub` to a victim's email makes the server treat you as them. Expiry and role are ignored, so old tokens and tampered roles still work.

**Q6. Why did the response for another user's dashboard include `role: ROLE_USER` and their email, phone and credit?**
The dashboard endpoint returns the profile of whoever the token says you are, with no extra check. Since I control the token, I get their full profile. The extra fields are excessive data exposure.

**Q7. Why did `/verify-email-token` say "Email address param doesn't belong to the user"?**
Here the server did compare the JWT's user with the email linked to the change-email token. A mismatch is rejected. The fix on the attacker side is to edit the JWT to match the victim, which shows the check relies on the JWT being trustworthy (and it isn't).

### Authorization

**Q8. Why could I call the admin API (delete a video) as a normal user?**
The admin route does not check the caller's role: BFLA. Normally a normal user should get `403 Forbidden`. The error message that listed the expected parameters shows the request reached the real handler, which means authorization happened (or didn't) before input validation.

**Q9. Why does changing an ID or token show another user's vehicles or orders?**
The server fetches the object by ID/`sub` and returns it without checking that it belongs to the caller: BOLA. Sequential IDs (order `4`, `report_id`) make guessing easy.

**Q10. Why can `GET /mechanic/mechanic_report?report_id={}` return other users' reports?**
The `report_id` is trusted as given. The server doesn't verify the report belongs to the caller. Fix: check ownership server-side and use unpredictable IDs.

### Orders & business logic

**Q11. Why did `POST /orders/{id}` fail but `PUT` worked?**
The route only defines `PUT` for updating an order. `POST` returns `405 Method Not Allowed` (or `404`). The method has to match what the server implements, so enumerate methods.

**Q12. Why did `return_processed` and `completed` not work, but `returned` did?**
Orders have a limited set of allowed statuses and transitions (a state machine). The server rejects unknown values or transitions that aren't valid from `return_pending`. Finding the valid value required trial and error, and the fact that I could set it at all shows a normal user shouldn't be allowed to set status.

**Q13. Why did increasing `quantity` raise my credit to 1000?**
The server trusts the client's `quantity`, then computes the refund/credit from it (mass assignment). Quantity and price should be fixed server-side from the original order.

### Password reset & database

**Q14. Why did `forget-password` return a "returned more than one record" error?**
Two accounts share the same email because the column has no `UNIQUE` constraint. The backend's single-row lookup (`.get()` in Django) crashes with `MultipleObjectsReturned`. Impact: affected users can't reset their password, and the error leaks framework details.

**Q15. Why did the OTP brute force work on `v2` and not `v3`?**
`v3` has rate limiting; the older `v2` route still exists and shares the same OTP logic without the limit. A 4-digit OTP has only 10,000 values, so it falls quickly (improper inventory management).

### Data exposure

**Q16. Why do community posts show UUID/VIN, and why does that matter?**
The API returns more fields than the UI displays. Those identifiers are inputs to other endpoints (location, mechanic reports), so one leak lets me reach other users' data.

---

## Quick Reference: What the response usually means

| Response | Usually means |
|----------|---------------|
| `401 Unauthorized` | Not authenticated (missing/invalid token) |
| `403 Forbidden` | Authenticated but not allowed (good authz) |
| `200 OK` on another user's object | BOLA |
| `200 OK` on an admin route as a normal user | BFLA |
| `404 Not Found` | Resource missing, or deliberately hidden |
| `405 Method Not Allowed` | Wrong HTTP method, try others |
| "Already taken" / "not registered" | User enumeration |
| Stack trace / ORM error | Verbose errors, unhandled exception |
