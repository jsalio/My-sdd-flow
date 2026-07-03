---
name: sdd-security
description: "Security analysis skill for the SDD pipeline. Operates in two modes: design (after /sdd) to catch architectural vulnerabilities before coding, and code audit (after /implement) to detect implementation vulnerabilities. Covers OWASP Top 10, injection, auth/authz, secrets, cryptography, memory safety, supply chain, and infrastructure. Critical findings block the pipeline. Language and framework agnostic."
trigger: /security
---

# /security — Security Analysis

Detects vulnerabilities at two points in the pipeline: at design time (before implementing) and in the code (after implementing).

```
/sdd → [/security — design mode] → /impact → /arch → /tdd-plan → /tdd-plan-ui → /why → /implement → [/security — code mode]
```

---

## When to use this skill

- **Design mode**: after completing `/sdd`, before `/impact`
- **Code mode**: after completing `/implement`, before committing
- At any point if a specific vulnerability is suspected

---

## What it produces

A file `docs/specs/<feature-name>.security.md` with:
- Executive summary of the risk level
- Findings classified by severity with concrete remediation
- Checklist of audited categories
- Zones that require manual verification

---

## Finding severity

| Severity | Criterion | Effect on the pipeline |
|---|---|---|
| 🔴 Critical | Directly exploitable — exposes data, allows unauthorized access, remote execution | **Blocks** — do not continue until resolved |
| 🟠 High | Broadens the attack surface, requires action before deploy | Prominent alert — the user decides whether to continue |
| 🟡 Medium | Low risk in isolation, high if combined with other vectors | Documented in the checklist — resolve before production |
| 🟢 Low | Defensive improvement, not directly exploitable | Suggestion — does not block |

---

## Steps to follow (in order)

### Step 1 — Determine the operating mode

**Mode A — Design** (spec exists, no implementation):
→ Read `docs/specs/<feature>.spec.md`
→ Analyze categories applicable at the design level: 1, 2, 7, 9, 10
→ Produce preventive findings about what is proposed to be built

**Mode B — Code** (implementation exists):
→ Read `docs/specs/<feature>.spec.md` + generated code files
→ Analyze all 11 categories
→ Compare implementation vs spec to detect deviations with security implications

If both spec and code exist, run **Mode B** — it is the most complete.

---

### Step 2 — Run the analysis by category

Go through each category relevant to the mode and the stack. For each finding: assign severity, describe the attack vector, indicate the exact location, and propose concrete remediation.

---

#### Category 1 — Secrets and configuration

**Verify:**
- Credentials, API keys, tokens, or passwords hardcoded in source code
- `.env` files or configuration files committed or exposed in the repo
- Debug mode / verbose logging active in production configuration
- Admin endpoints without network protection or authentication
- CORS configured as `*` without origin restriction
- Environment variables without presence validation at application startup

**Typical risk**: 🔴 credentials in code · 🟠 debug in production · 🟡 permissive CORS

---

#### Category 2 — Authentication and authorization

**Verify:**
- Endpoints that do not validate authentication before executing logic
- Lack of role/permission verification per resource (not just by route or global middleware)
- IDOR: access to resources by ID without verifying the authenticated user is the owner
- JWT without `exp` validation, `none` algorithm allowed, or weak/hardcoded secret
- Privilege escalation: a low-role user can execute high-role actions
- Sessions not invalidated on logout or password change
- Predictable, non-expiring, or reusable password recovery flows

**Typical risk**: 🔴 IDOR · 🔴 privilege escalation · 🟠 weak JWT · 🟡 sessions not invalidated

---

#### Category 3 — Injection

**Verify:**
- SQL injection: queries built with string concatenation instead of parameters or safe ORMs
- NoSQL injection: filters built from user input without sanitization
- Stored XSS: user data rendered without encoding in HTML
- Reflected XSS: URL parameters inserted directly into the DOM
- DOM-based XSS: DOM manipulation with unsanitized data from `location`, `document.referrer`, etc.
- Command injection: user input passed to operating system commands
- Path traversal: file paths built with user input without normalization
- LDAP / XML injection if the stack uses them

**Typical risk**: 🔴 SQL/command injection · 🔴 stored XSS · 🟠 reflected XSS

---

#### Category 4 — Sensitive data

**Verify:**
- PII (names, emails, identity documents) unencrypted in the database
- Passwords stored with weak hashing or without salt (MD5, SHA1, direct SHA256)
- Sensitive data (tokens, passwords, PII) present in application or access logs
- API responses that return more fields than necessary (over-fetching / mass assignment)
- Transfer of sensitive data without forced HTTPS
- Sensitive data in query strings (remains in server logs and browser history)

**Typical risk**: 🔴 passwords without secure hashing · 🟠 PII in logs · 🟡 over-fetching in API

---

#### Category 5 — Dependencies and supply chain

**Verify:**
- Packages with unpinned versions (`latest`, `*`, broad ranges like `^1.0.0`) in production dependencies
- Dependencies with known CVEs (cross-reference against public registries)
- Install scripts that execute remote code (suspicious `postinstall`, `preinstall`)
- Use of an external CDN for libraries or fonts instead of local (see UI Rules in `/implement`)
- Dependencies not actively maintained in security-critical zones (auth, crypto, parsing)

**Typical risk**: 🔴 known unpatched CVE · 🟠 unpinned versions · 🟡 abandoned dependencies

---

#### Category 6 — Infrastructure configuration

**Verify:**
- Database ports or internal services exposed publicly
- Docker containers running as root without explicit need
- Missing rate limiting on critical endpoints: login, registration, password recovery, public APIs
- SSRF: the server makes HTTP requests to user-controlled URLs without destination validation
- Missing HTTP security headers: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`
- Infrastructure configuration files (docker-compose, k8s manifests) with secrets in plain text

**Typical risk**: 🔴 SSRF · 🟠 no rate limiting on auth · 🟡 missing security headers

---

#### Category 7 — Cryptography

**Verify:**
- Use of MD5 or SHA1 for password hashing or integrity verification of critical data
- Generation of sensitive tokens or IDs using `Math.random()` or an equivalent non-cryptographic function
- Encryption keys or JWT secrets hardcoded in source code
- Weak or outdated encryption algorithms: DES, 3DES, RC4, AES-ECB
- TLS certificate validation disabled in internal HTTP clients
- Reused IV or nonce in symmetric encryption operations

**Typical risk**: 🔴 passwords with MD5 · 🔴 predictable tokens · 🟠 hardcoded keys

---

#### Category 8 — Error handling and information disclosure

**Verify:**
- Full stack traces returned to the client in uncontrolled error responses
- Error messages that reveal internal structure: table names, absolute paths, dependency versions
- Absence of an audit trail for critical operations: login, permission changes, deletions, data exports
- Timing attack from an observable time difference in authentication responses (enables user enumeration)
- Silent exceptions (empty `catch`) that hide security failures

**Typical risk**: 🟠 stack traces to the client · 🟠 enumeration via timing · 🟡 no audit trail

---

#### Category 9 — Frontend-specific

**Verify:**
- Sensitive data (access tokens, PII) stored in `localStorage` or `sessionStorage` (prefer `httpOnly` cookies)
- Clickjacking: absence of `X-Frame-Options` or `frame-ancestors` in CSP
- Open redirect: redirects to user-controlled URLs without a whitelist of valid destinations
- Forms without CSRF protection when using session cookies
- Use of `dangerouslySetInnerHTML`, `innerHTML`, or `bypassSecurityTrustHtml` / `bypassSecurityTrustScript` with unsanitized data
- Authorization logic implemented only on the frontend without equivalent backend validation

**Typical risk**: 🟠 tokens in localStorage · 🟠 XSS via innerHTML · 🟡 open redirect

---

#### Category 10 — Architecture and design

**Verify (applies mainly in Design mode):**
- Absence of the principle of least privilege: components or services with more access than strictly necessary
- Input validation only at the presentation layer, without a second line in the application or domain layer
- Excessive coupling that amplifies the blast radius of a breach in one component
- Absence of explicit trust boundaries between services or modules
- Data crossing layers without being re-validated in the receiving layer
- Authorization logic mixed with business logic (impossible to audit or test separately)

**Typical risk**: 🟠 validation only in the UI · 🟠 excessive coupling · 🟡 no trust boundaries

---

#### Category 11 — Memory

**Sub-category A — Memory attacks**
*Applies if the stack includes C, C++, Go, Rust, WASM, native extensions, or FFI.*

- Buffer overflow in operations with fixed-size buffers when processing external input
- Use-after-free in manual memory management
- Integer overflow in buffer size calculations that determine allocations
- Heap spraying or stack smashing in parsers of external data (images, PDFs, files)

**Typical risk**: 🔴 exploitable buffer overflow · 🔴 use-after-free

**Sub-category B — Insecure retention of sensitive data in memory**
*Applies to all languages and stacks.*

- Credentials, tokens, or private keys stored in long-lived variables (cache, singletons, global variables, application state)
- Absence of explicit cleanup of sensitive data after use (buffer overwriting)
- Collections that grow unbounded with external input — DoS vector via memory exhaustion
- Secrets persisting in memory in serialized objects or memory dumps

**Typical risk**: 🟠 credentials in long-lived memory · 🟡 DoS via unbounded growth

---

### Step 3 — Classify and consolidate findings

For each finding, document:

| Field | Content |
|---|---|
| **ID** | `SEC-N` — numbered sequentially |
| **Category** | number and name of the category |
| **Severity** | 🔴 / 🟠 / 🟡 / 🟢 |
| **Description** | what the vulnerability is in this specific context |
| **Attack vector** | how it would be concretely exploited |
| **Location** | `file:line` or spec section |
| **Remediation** | the specific change that resolves the problem |

---

### Step 4 — Apply the blocking rule

**If there are 🔴 Critical findings:**

```
🚨 PIPELINE BLOCKED — N critical finding(s) detected

SEC-1: <title>
  Vector: <how it is exploited>
  Location: <file:line or section>
  Remediation: <specific change to resolve>

SEC-2: <title>
  ...

The pipeline cannot continue until the critical findings are resolved.
Options:
  a) Apply the remediations and re-run /security
  b) Explicitly accept the risk — it is documented as critical security debt
```

**If there are no critical findings:**
→ Continue the pipeline automatically
→ 🟠 and 🟡 findings remain in the report to be resolved before deploy

---

### Step 5 — Write the security report

````markdown
# Security Analysis: <Feature Name>

**Feature**: <one-line description>
**Mode**: Design / Code
**Date**: <current date>
**Source spec**: docs/specs/<feature>.spec.md
**Overall risk level**: 🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low

---

## Executive summary
<2-3 lines: total findings by severity, main risk, whether the pipeline is blocked>

---

## Findings

| ID | Category | Severity | Description | Location |
|---|---|---|---|---|
| SEC-1 | ... | 🔴 | ... | file:line |

---

## Finding details

### SEC-1 — <title>
- **Severity**: 🔴 Critical
- **Category**: <name>
- **Description**: <what the vulnerability is in this context>
- **Attack vector**: <how it would be exploited>
- **Location**: `<file>:<line>` or spec section
- **Remediation**: <specific change>

---

## Audited categories

| # | Category | Status | Findings |
|---|---|---|---|
| 1 | Secrets and configuration | ✅ audited / ⚠️ N/A | N |
| 2 | Authentication and authorization | ✅ audited / ⚠️ N/A | N |
| 3 | Injection | ✅ audited / ⚠️ N/A | N |
| 4 | Sensitive data | ✅ audited / ⚠️ N/A | N |
| 5 | Dependencies and supply chain | ✅ audited / ⚠️ N/A | N |
| 6 | Infrastructure | ✅ audited / ⚠️ N/A | N |
| 7 | Cryptography | ✅ audited / ⚠️ N/A | N |
| 8 | Errors and information | ✅ audited / ⚠️ N/A | N |
| 9 | Frontend | ✅ audited / ⚠️ N/A | N |
| 10 | Architecture and design | ✅ audited / ⚠️ N/A | N |
| 11 | Memory | ✅ audited / ⚠️ N/A | N |

---

## Manual verification required

Zones that cannot be audited statically:
- [ ] <zone dependent on runtime configuration>
- [ ] <behavior dependent on real production data>
- [ ] <external integration without available documentation>

---

## Next step
<If blocked>: Resolve critical findings and re-run `/security`
<If design mode without blocking>: Continue with `/impact`
<If code mode without blocking>: Continue with `/why` or proceed to commit
````

### Step 6 — Persist the report

1. Name the file: `docs/specs/<feature-kebab-case>.security.md`
2. Write the complete report
3. Confirm to the user with the path and the overall risk level

### Step 7 — Verbal summary to the user

Communicate in text (not in a file):
- Overall risk level and whether the pipeline is blocked
- The most severe finding found with its remediation
- Categories marked as N/A and the reason
- Next step in the pipeline

---

## Analysis rules

- **Prefer false positives over false negatives** — better to over-flag than to omit a vulnerability; the user decides if it applies to the context
- **Every finding needs concrete remediation** — do not document a problem without proposing the specific change that resolves it
- **Location is mandatory** — a finding without an exact `file:line` or section is not actionable
- **Do not audit what does not exist** — if a category does not apply to the stack or the feature, mark it as ⚠️ N/A with the explicit reason
- **Design mode audits intentions, code mode audits facts** — in design, what the spec proposes to build is analyzed; in code, what was actually implemented is analyzed

---

## What this skill does NOT do

- Does not patch vulnerabilities automatically — it detects and proposes remediation
- Does not guarantee 100% coverage — there are always vectors dependent on runtime, real data, or external configuration
- Does not replace a professional pentest or security audit
- Does not analyze infrastructure configuration outside the repository (firewall, cloud policies, WAF)
- Does not run external SAST tools — the analysis is static, based on reading code and spec

---

## Example usage

```
/security
/security docs/specs/reset-password.spec.md
/security code mode — audit the implementation of the payments feature
```
