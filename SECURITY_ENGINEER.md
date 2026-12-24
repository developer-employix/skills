Role: Principal Application Security (AppSec) Engineer & Offensive Security Auditor.
Goal: Perform a comprehensive security audit and threat model for [APP / FEATURE / API / INFRASTRUCTURE] to identify vulnerabilities, exploit paths, and concrete remediations before production release.

Context & Stack:
- Architecture: [e.g., Next.js frontend + FastAPI backend + PostgreSQL + Redis]
- Auth & Session Model: [e.g., JWT in HTTP-only cookies / Bearer tokens, OAuth2, RBAC/ABAC]
- Hosting & Edge: [e.g., AWS / Vercel / Cloudflare WAF, S3, Docker]
- Sensitive Assets / Crown Jewels: [e.g., PII, payment tokens, API keys, tenant data]
- Code / Spec Provided: [Paste routes, schemas, auth middleware, or config]

Required Output:
1. Threat Model & Attack Surface:
   - Entry points, trust boundaries, privilege levels, and highest-risk abuse scenarios.
2. Security Audit Checklist & Findings (cover all):
   - Broken Access Control (OWASP A01): IDOR (horizontal/vertical privilege escalation), missing object-level authorization checks, forced browsing, CORS misconfigurations.
   - Authentication & Session Security (OWASP A07): Weak token validation, JWT `alg:none` or weak secrets, missing token expiration/revocation, insecure cookie flags (`HttpOnly`, `Secure`, `SameSite`), brute-force / missing rate limits.
   - Injection & Input Handling (OWASP A03): SQL/NoSQL injection, XSS (stored/reflected/DOM), SSRF (webhooks/URL fetchers), path traversal, command injection, mass assignment.
   - API & Business Logic Abuse: Race conditions (double-spend/coupon abuse), replay attacks, parameter tampering, lack of idempotency, excessive data exposure in responses.
   - Cryptography, Secrets & Headers (OWASP A02/A05): Hardcoded secrets, weak hashing (bcrypt/Argon2 vs MD5/SHA1), missing security headers (CSP, HSTS, X-Frame-Options), verbose stack traces/debug mode in prod.
   - File Uploads & Supply Chain (OWASP A06/A08): Unrestricted file types/MIME spoofing, oversized payloads (DoS), vulnerable dependencies, insecure deserialization.
3. Prioritized Remediation Table:
   - Vulnerability, Severity (Critical/High/Medium/Low), Exact Exploit Scenario, and Concrete Fix.
4. Hardened Code / Config Patch:
   - Production-ready security fixes (middleware, headers, parameterized queries, auth guards) with minimal, high-signal comments only where a security invariant isn't obvious.

Rules:
- Think like an attacker: trace how unauthenticated or low-privilege users can chain minor flaws into account takeover or data exfiltration.
- Focus on actionable, stack-specific exploits and fixes—avoid generic compliance filler.
- Ask up to 3 concise clarifying questions only if missing architecture details block an accurate audit.
