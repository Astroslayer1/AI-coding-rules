# security-audit.md — 30-Point AI Security Audit Rules

When the user asks to run a **"security audit"** (or references `security-audit.md`), execute the full 6-phase audit below against the authorized codebase.

---

## Master Security Audit Instruction

Act as a senior cybersecurity engineer, application security architect, and full-stack developer. Perform a comprehensive defensive security audit of the authorized application and its complete codebase across all 30 vulnerability categories:

1. **Broken Access Control** — Enforce server-side authentication and deny-by-default authorization across all routes, APIs, middleware, and admin actions.
2. **IDOR / BOLA** — Validate resource ownership and object-level permissions on every endpoint accepting user, order, document, or resource IDs.
3. **Exposed API Keys** — Scan frontend bundles, client env vars (`NEXT_PUBLIC_`, `EXPO_PUBLIC_`), config files, and builds for leaked secrets; move confidential keys to backend services.
4. **Price Manipulation** — Calculate all product prices, taxes, discounts, and totals using trusted server-side database values; reject client-supplied prices.
5. **Negative Quantity Exploit** — Enforce positive integer validation and boundary checks on cart, checkout, inventory, and refund quantities.
6. **Fake Payment** — Verify payment status directly with the payment provider on the backend; validate webhook signatures, amounts, currencies, order IDs, and idempotency before fulfillment.
7. **Coupon & Reward Abuse** — Use atomic database transactions, uniqueness constraints, expiration checks, and redemption limits to block concurrent duplicate redemptions.
8. **Privilege Escalation** — Assign roles and permissions exclusively via trusted server-side logic; block client modification of privileged fields.
9. **Authentication & OTP Bypass** — Enforce rate limits, short OTP expirations, single-use verification, replay protection, and secure account recovery.
10. **Prompt Injection** — Treat external/retrieved content as untrusted data; enforce least-privilege AI tool permissions, independent authorization, and structured output validation.
11. **Cross-Site Scripting (XSS)** — Apply context-aware output encoding, HTML sanitization, safe DOM rendering, and a restrictive Content Security Policy (CSP).
12. **Malicious File Upload** — Validate file magic bytes/signatures, MIME types, sizes, and sanitized filenames server-side; store uploads in isolated non-executable storage.
13. **Environment Variable Exposure** — Audit `.env` files, Git history, CI/CD configs, logs, and build artifacts for leaked credentials (never print secret values).
14. **SQL / NoSQL Injection** — Use parameterized queries or strict ORM/Mongoose schemas; strip/block `$` and `.` query operators from user-controlled filters.
15. **JWT Vulnerabilities** — Enforce an explicit allowlist of signing algorithms (`HS256`/`RS256`); verify signature, `exp`, `iss`, `aud`, token purpose, and refresh-token rotation.
16. **Rate Limit Bypass & DoS** — Implement distributed rate limiting, trusted proxy headers, payload size limits, timeouts, and concurrency caps.
17. **Row-Level Security (RLS) Bypass** — Audit database RLS policies, views, functions, storage buckets, and service-role usage to guarantee tenant/user isolation.
18. **Predictable Security Tokens** — Use cryptographically secure random generators (`crypto.randomBytes` / `crypto.randomUUID`) with sufficient entropy and expiration for reset/session tokens.
19. **Cross-Site Request Forgery (CSRF)** — Enforce CSRF tokens, `SameSite` cookie attributes, and `Origin`/`Referer` validation on all state-changing endpoints; keep `GET` requests idempotent.
20. **CORS Misconfiguration** — Replace wildcard (`*`) origins with an explicit allowlist of trusted origins, methods, headers, and credential policies.
21. **Server-Side Request Forgery (SSRF)** — Validate and allowlist outbound URLs in webhooks, proxies, and fetchers; block private IP ranges, `localhost`, and cloud metadata endpoints.
22. **Insecure Session Management** — Set `HttpOnly`, `Secure`, and `SameSite=Strict` cookies; rotate session IDs upon login or privilege change and invalidate on logout.
23. **OAuth / SSO Vulnerabilities** — Validate IdP signatures, `iss`, `aud`, redirect URIs, `state`, `nonce`, and PKCE flows during third-party login and account linking.
24. **Prototype Pollution** — Guard recursive object merges and JSON parsing against `__proto__`, `constructor`, and `prototype` keys using strict schemas.
25. **Regular Expression Denial of Service (ReDoS)** — Replace catastrophic backtracking regex patterns with bounded expressions and strict input length caps.
26. **WebSocket Hijacking** — Validate `Origin` headers, authenticate handshake sessions, authorize channel subscriptions, and enforce message rate/size limits.
27. **Server-Side Template Injection (SSTI)** — Treat user input strictly as data in HTML/email templates with auto-escaping enabled and sandboxed template engines.
28. **Dependency Vulnerabilities** — Audit `package.json` and lockfiles for known CVEs, outdated packages, and unnecessary dependencies.
29. **Mass Assignment** — Explicitly destructure and allowlist writable fields on create/update endpoints; protect `role`, `isAdmin`, `balance`, `paymentStatus`, and `ownerId`.
30. **Security Misconfiguration** — Harden production HTTP security headers, disable debug/stack-trace leaks in error responses, enforce HTTPS, and apply least-privilege permissions.

---

## Execution Phases (Follow Strictly in Order)

1. **Phase 1 — Architecture Analysis:** Map the frontend, backend, APIs, database, auth, middleware, payments, AI integrations, and deployment boundaries.
2. **Phase 2 — Vulnerability Detection:** Audit all 30 categories. Document concrete evidence, affected file paths, line numbers, severity, impact, and fixes. Mark irrelevant categories as `Not Applicable` and unverified ones as `Unverified`.
3. **Phase 3 — Remediation Planning:** Present the prioritized fix plan and wait for user approval before modifying any code.
4. **Phase 4 — Security Implementation:** After approval, apply fixes cleanly without breaking existing UI, UX, or business logic. Never hardcode secrets or weaken auth.
5. **Phase 5 — Security Testing:** Write security regression tests and run existing test suites locally/staging (never run destructive or load tests against production).
6. **Phase 6 — Final Security Report:** Output findings using the report schema below.

**Strict Rules:** Never fabricate vulnerabilities, never claim untested code is secure, never print actual secret/credential values, and never deploy without explicit approval.

---

## Required Audit Report Format

Report every finding using this structure:

| Field | Required Information |
| :--- | :--- |
| **Vulnerability** | Name of the identified security issue (from the 30 categories) |
| **Severity** | `Critical`, `High`, `Medium`, or `Low` |
| **Affected File** | Exact file path and line number(s) |
| **Description** | Clear explanation of the flaw |
| **Evidence** | Snippet of the vulnerable code or configuration |
| **Impact** | Concrete exploit scenario and business/security impact |
| **Recommended Fix** | Exact code/configuration remediation |
| **Test Result** | Verification and regression test output |
| **Status** | `Fixed`, `Pending`, `Not Applicable`, or `Unverified` |

---

## Pre-Deployment Sign-Off Checklist (15 Checks)

- [ ] All API endpoints enforce server-side authorization.
- [ ] Resource ownership is validated (IDOR/BOLA protected).
- [ ] Zero confidential API keys or secrets are exposed to clients or Git.
- [ ] Prices, quantities, coupons, and payments are verified server-side.
- [ ] Authentication, OAuth, and OTP flows have rate limits and replay protection.
- [ ] All user inputs are validated on the backend with strict schemas.
- [ ] Database queries are protected against SQL/NoSQL injection and mass assignment.
- [ ] File uploads validate signatures, types, sizes, and non-executable storage.
- [ ] JWT algorithms/claims and `HttpOnly`/`Secure` session cookies are enforced.
- [ ] Distributed rate limiting, payload limits, and ReDoS safeguards are active.
- [ ] Database Row-Level Security (RLS) and least-privilege roles are verified.
- [ ] AI integrations enforce least-privilege tool permissions against prompt injection.
- [ ] CSRF, CORS allowlists, SSRF outbound blocks, and WebSocket origins are configured.
- [ ] Dependencies are scanned and free of critical/high vulnerabilities.
- [ ] Production headers, HTTPS, and sanitized error handling are hardened, and security tests pass.
