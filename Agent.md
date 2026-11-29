# AGENTS.md — Production & Security Coding Rules

## 1. Tech Stack & Architecture
- **Web Frontend:** Next.js (App Router), React, TypeScript (`strict: true`), Tailwind CSS.
- **Mobile:** React Native (Expo / TypeScript).
- **Backend:** Node.js, Express.js, or Next.js Route Handlers / Server Actions.
- **Database:** MongoDB (Mongoose) or MySQL / PostgreSQL (Prisma / parameterized queries).
- **Separation of Concerns:** Keep route handlers and controllers thin. Extract all business logic, pricing calculations, and database queries into `/services` or `/lib`.

---

## 2. Non-Negotiable Coding Rules (NEVER Violate)
- **NO Placeholders:** NEVER output `// TODO`, `// implement later`, or truncated code. Always write complete, working implementations.
- **Strict TypeScript:** NEVER use `any` or `@ts-ignore`. Define explicit `interface` or `type` definitions for all payloads, props, and API responses.
- **Dependency Discipline:** NEVER install new packages or libraries without asking first. Use built-in Node/Web APIs or existing dependencies.
- **Error Handling:** Use early returns (`guard clauses`) instead of deeply nested `if/else` blocks. Never swallow errors silently or leak stack traces/internal DB errors to the client.
- **Single Responsibility:** Keep components and functions small and focused. If a file exceeds ~200 lines, split logic into reusable hooks or helper modules.

---

## 3. Built-In Security Guardrails (Prevent Vibe-Coding Vulnerabilities)
Every piece of code generated MUST satisfy these security rules by default:

### Access Control & Auth
- **Deny-by-Default:** Protect all private routes and API endpoints with server-side authentication middleware.
- **IDOR / BOLA Prevention:** NEVER trust client-sent `userId` or `ownerId` in request bodies/params. Always extract the authenticated user ID from the verified server session/JWT and verify resource ownership before reading, updating, or deleting records.
- **Role & Mass Assignment Protection:** Explicitly destructure and allowlist accepted fields from `req.body` (e.g., `const { name, bio } = parsedBody`). NEVER pass raw `req.body` directly into `Model.create()`, `findByIdAndUpdate()`, or ORM updates where `role`, `isAdmin`, or `balance` could be overwritten.
- **JWT & Sessions:** Explicitly enforce allowed signing algorithms (e.g., `HS256`/`RS256`), validate `exp`, `iss`, and `aud`, and store tokens in `HttpOnly`, `Secure`, `SameSite=Strict` cookies—never `localStorage`.

### Input Validation & Database Safety
- **Boundary Validation:** Validate all incoming API bodies, query params, and headers using **Zod** before executing logic.
- **Quantity & Pricing Integrity:** Never trust prices, discounts, or totals sent from the client. Calculate all prices, taxes, and totals server-side from trusted DB records, and enforce positive integer checks (`z.number().int().positive()`) on quantities.
- **Injection Prevention:** Use parameterized queries or strict Mongoose/ORM schemas. Sanitize or strip `$` and `.` operators from user inputs in MongoDB queries to prevent NoSQL injection.

### Secrets, Uploads & External Requests
- **Zero Exposed Secrets:** NEVER hardcode API keys, database URIs, or JWT secrets. Never prefix private keys with `NEXT_PUBLIC_` or `EXPO_PUBLIC_`.
- **Safe File Uploads:** Validate file MIME type, magic bytes, file size, and sanitize filenames on the server. Never execute uploaded files or store them in public executable directories.
- **SSRF & Rate Limiting:** Validate and allowlist external URLs before server-side `fetch` calls (block internal/private IP ranges and cloud metadata endpoints). Apply rate limiting to all auth, OTP, and public mutation endpoints.

---

## 4. Workflow Before Finishing Any Task
1. Verify all imports resolve cleanly and remove unused variables/imports.
2. Confirm every new API endpoint validates input with Zod and checks user ownership.
3. If asked to run a **"security audit"**, load and execute the 30-point audit workflow from `security-audit.md` in this repository.
