---
name: security-rules
description: "Threat modeling and a secure-coding checklist for reviewing or writing code: trust boundaries, STRIDE threats, input handling, authn/authz, secrets, crypto, files and paths, processes, dependencies, error handling, with Go, Rust and web/API specifics. Triggers on: security review, threat model, is this secure, audit this code, secure coding, OWASP, before shipping a service or CLI that handles untrusted input, review for vulnerabilities, harden this."
---

# Security Rules

Two tools: a **threat model** (what can go wrong, where) and a **checklist**
(how code goes wrong). Do the threat model first for anything new or changed at
a trust boundary; run the checklist on every change that touches one.

Language and domain specifics live in `references/`; read the ones that match
the stack:

| File | Read when |
| --- | --- |
| `references/owasp-top-10.md` | Always, for a service or anything reachable over a network |
| `references/go.md` | Go code |
| `references/rust.md` | Rust code |
| `references/web-api.md` | HTTP services, browsers, REST/JSON APIs |

## Part 1: Threat model

Write it down; a threat model in someone's head does not survive review. Put it
in `.llm/reviews/threat-model.md` (or the project's docs) using the template
below. Keep it short: one page for a small tool is right.

1. **Scope.** One paragraph: what the system does and what this model covers
   (a feature, a release, the whole tool).
2. **Assets.** What an attacker wants or what must not break: credentials,
   user data, the integrity of files the tool writes, availability, the host.
3. **Actors.** Who touches it, and how much each is trusted: the local user,
   other local users, a remote client, an admin, a dependency's author, a CI job.
4. **Trust boundaries and entry points.** Every place data or control crosses
   from less trusted to more trusted: CLI args and env vars, config files,
   files read from disk (especially in shared or world-writable dirs), network
   requests, IPC, plugin or skill content, dependencies, build and release.
   A diagram helps once there are more than three.
5. **Threats per boundary (STRIDE).** For each entry point ask:

   | Letter | Threat | Question |
   | --- | --- | --- |
   | S | Spoofing | Can someone pretend to be another user, host or component? |
   | T | Tampering | Can input, files, or messages be modified in transit or at rest? |
   | R | Repudiation | Could an action be denied later for lack of a record? |
   | I | Information disclosure | Can data leak through output, logs, errors, timing, or permissions? |
   | D | Denial of service | Can input exhaust memory, CPU, disk, file handles, or block forever? |
   | E | Elevation of privilege | Can a less trusted actor make the code act with more authority? |

6. **Mitigations.** For each real threat: the control that stops it, and where
   it lives in the code (file and function), or `none` with a reason.
7. **Residual risk.** What is accepted and why. Unstated accepted risk is the
   one that ends up in an incident.

```markdown
# Threat model: <scope>
Date: <yyyy-mm-dd>   Version/commit: <ref>

## Assets
## Actors and trust
## Entry points and trust boundaries
## Threats
| ID | Boundary | STRIDE | Threat | Likelihood | Impact | Mitigation (where) | Status |
## Residual risks (accepted)
```

## Part 2: Secure-coding checklist

Each item is a question about the change under review. "No" or "unsure" is a
finding.

### Input and injection
- [ ] Is every external input validated at the boundary against an allow-list
      (type, length, range, charset), not a deny-list?
- [ ] Are SQL, shell, LDAP, template and path strings built with parameters or
      typed APIs, never by string concatenation of input?
- [ ] Is a subprocess started with an argument vector (no shell), with a fixed
      program path, and with `--` before user-supplied arguments?
- [ ] Is untrusted data that is printed to a terminal escaped (control
      characters, ANSI sequences, bidi overrides)?
- [ ] Are parsers for untrusted formats (JSON, YAML, XML, archives, images)
      bounded in size and depth? XML external entities disabled?

### Authentication and authorization
- [ ] Is every privileged action checked for authorization on the server side,
      per request, against the object being acted on (not just "logged in")?
- [ ] Are default-deny rules used, so a missing rule refuses rather than allows?
- [ ] Are passwords hashed with a slow KDF (argon2id, scrypt, bcrypt), and
      sessions/tokens random, expiring and revocable?
- [ ] Are comparisons of secrets constant-time?

### Secrets
- [ ] Are there no secrets in source, tests, fixtures, logs, error messages,
      URLs, command lines (visible in `ps`) or crash dumps?
- [ ] Are secrets read from env vars, files with `0600`, or a secret manager,
      and never echoed back?
- [ ] Do `.gitignore` and the release packaging exclude `.env`, keys and local
      config? (see `gitignore-policy`)

### Cryptography
- [ ] Only standard library or vetted crypto; no home-grown algorithms or
      modes. AEAD (AES-GCM, ChaCha20-Poly1305) for encryption.
- [ ] Random values for keys, tokens and nonces come from a CSPRNG.
- [ ] TLS certificate verification is on; no `InsecureSkipVerify` / disabled
      verification outside an explicit, test-only path.

### Files, paths and the filesystem
- [ ] Are paths built from input confined to a base directory after cleaning
      and symlink resolution (no `..`, absolute, or symlink escape)?
- [ ] Is check-then-use avoided (TOCTOU)? Prefer opening once and acting on the
      handle (`O_NOFOLLOW`, `openat`/`os.Root`, `fstat` on the open file).
- [ ] Are files created with restrictive modes and `O_EXCL` where a planted
      file would matter, and written atomically (temp file + rename)?
- [ ] Are temp files and dirs created with random names (`mkstemp`,
      `os.MkdirTemp`), never predictable ones in shared dirs?
- [ ] Is a world-writable or other-user-owned directory treated as hostile?
- [ ] Is a delete or overwrite limited to entries the program can prove it
      created?

### Error handling and logging
- [ ] Do errors fail closed (deny, stop, change nothing) rather than fall back
      to a permissive default?
- [ ] Are errors returned to clients generic, with detail only in server logs?
- [ ] Do logs record security events (auth failures, permission denials,
      configuration changes) without secrets or personal data?
- [ ] Is every error checked? An ignored error on write, close, or verify is a
      silent integrity bug.

### Resource limits and denial of service
- [ ] Are request bodies, uploads, decompression, recursion, loops over input
      and concurrent work bounded?
- [ ] Do network calls and locks have timeouts? Can any input make the program
      block forever (FIFOs, slow clients)?

### Concurrency
- [ ] Is shared state protected, and is the race detector / sanitizer clean?
- [ ] Are security decisions made on a snapshot that cannot change before use?

### Dependencies and supply chain
- [ ] Are dependencies pinned (lock file committed) and scanned for known
      vulnerabilities in CI?
- [ ] Is a new dependency justified, maintained, and minimal in its own
      dependencies and permissions (build scripts, proc macros, `init`)?
- [ ] Are CI actions and release tooling pinned to versions or digests, and are
      release tokens scoped to what they publish?

### Configuration and defaults
- [ ] Is the default configuration the safe one (least privilege, debug off,
      bind to localhost, TLS on)?
- [ ] Does an explicitly empty or malformed setting fail loudly instead of
      silently widening scope?

## Part 3: Running a review

1. Read the threat model (write one if missing) and the change's diff.
2. Walk each entry point the change touches through Part 2.
3. Run the stack's tools (see the references); treat their findings as leads to
   verify, not verdicts.
4. Record each finding:

```markdown
### <ID>: <title>
Severity: Critical | High | Medium | Low | Info
Location: path/to/file.go:123 (function)
Scenario: who, with what input, gets what outcome
Evidence: test, command, or reasoning that shows it
Fix: the smallest change that closes it, and the test that proves it
```

| Severity | Meaning |
| --- | --- |
| Critical | Remote or unauthenticated compromise, data loss, or secret disclosure with no special conditions |
| High | Same impact needing a plausible precondition (authenticated user, local access, specific config) |
| Medium | Limited impact or an unlikely precondition; defense in depth missing at a real boundary |
| Low | Hardening; hard to exploit, small impact |
| Info | Not a vulnerability; worth knowing |

5. Every fix gets a test that fails without it (see `test-as-guardrails`).
   Re-run the tools. Update the threat model's status column.

Write the review to `.llm/reviews/security-review.md` when working under
`build-autonomous`.

## Related skills

- `test-as-guardrails`, `edge-case-discovery` - tests that pin each fix
- `go-code-quality` - gosec, govulncheck, staticcheck in a Makefile audit target
- `rust-dev-tooling` - clippy, cargo-audit, cargo-deny, miri
- `api-canary` - discover every exposed endpoint before reviewing them
- `reverse-engineer` - component inventory for an unfamiliar codebase
- `rest-api-design` - auth, status codes and error format for APIs
- `gitignore-policy` - keep secrets out of the repository
