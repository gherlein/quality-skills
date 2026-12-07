# OWASP Top 10 (2025) as review questions

The 2025 edition of the OWASP Top 10 for web applications. Each entry maps to
the checklist in `SKILL.md`; use it to make sure a review of a networked service
covered every class.

| ID | Category | Ask |
| --- | --- | --- |
| A01 | Broken Access Control | Is authorization checked server-side, per request, per object, default-deny? Can IDs be swapped (IDOR)? Is SSRF possible from URLs the server fetches? |
| A02 | Security Misconfiguration | Are defaults safe, debug and sample endpoints off, error pages generic, headers set, cloud storage private? |
| A03 | Software Supply Chain Failures | Are dependencies, build tools and CI actions pinned, scanned and from trusted sources? Is the release signed or checksummed? |
| A04 | Cryptographic Failures | Is sensitive data encrypted in transit and at rest with vetted algorithms, keys managed outside the code, TLS verified? |
| A05 | Injection | Are queries, commands, templates and paths built with parameters, not string concatenation? Is output encoded for its context (XSS)? |
| A06 | Insecure Design | Is there a threat model? Are abuse cases (rate limits, business-logic misuse) designed for, not bolted on? |
| A07 | Authentication Failures | Are credentials hashed with a slow KDF, brute force limited, sessions random/expiring/revocable, MFA available where it matters? |
| A08 | Software or Data Integrity Failures | Is untrusted data deserialized safely? Are updates, plugins and artifacts verified before use? |
| A09 | Security Logging and Alerting Failures | Are security events logged without secrets, and would anyone notice an attack? |
| A10 | Mishandling of Exceptional Conditions | Do errors fail closed? Are all errors checked? Can a malformed input crash, hang, or leave a half-done state? |

If the project targets an older baseline (the 2021 list), the categories map
closely: 2021's "Vulnerable and Outdated Components" became A03 (broadened to
the whole supply chain), and "Server-Side Request Forgery" folded into A01.
