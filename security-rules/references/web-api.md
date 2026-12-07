# Web and API specifics

- **Authorization:** check object ownership on every request (`GET
  /orders/{id}` must verify the order belongs to the caller). Never trust IDs,
  roles, or prices sent by the client.
- **Sessions:** cookies `Secure`, `HttpOnly`, `SameSite=Lax` or `Strict`;
  rotate the session ID on login; server-side expiry and logout.
- **Tokens:** short-lived access tokens; verify signature, `exp`, `aud`, `iss`;
  reject `alg: none` and algorithm switching; keep refresh tokens server-revocable.
- **CSRF:** `SameSite` cookies plus a token for state-changing requests from
  browsers; APIs using bearer tokens in headers are not CSRF-prone.
- **XSS:** contextual output encoding (templating engines that auto-escape);
  `Content-Security-Policy` without `unsafe-inline`; never insert untrusted
  HTML with `innerHTML` / `dangerouslySetInnerHTML`.
- **CORS:** explicit origin allow-list; never reflect the `Origin` header with
  `Access-Control-Allow-Credentials: true`.
- **Headers:** `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`,
  `Referrer-Policy`, `frame-ancestors` in CSP (or `X-Frame-Options`).
- **SSRF:** a server that fetches user-supplied URLs resolves and checks the
  address (no loopback, link-local `169.254.0.0/16`, private ranges, metadata
  endpoints), re-checks after redirects, and prefers an allow-list of hosts.
- **Rate limiting and abuse:** per-user and per-IP limits on login, signup,
  password reset and expensive endpoints; lockout or backoff on auth failure.
- **Errors:** a consistent error body with no stack traces, SQL, or internal
  paths (see `rest-api-design`); detail goes to logs with a request ID.
- **Uploads:** limit size, check content by parsing not by extension, store
  outside the web root with generated names, serve with
  `Content-Disposition: attachment` when not meant to render.
- **Mass assignment:** bind request bodies to explicit DTOs, not to database
  models.
- **Inventory:** list every exposed endpoint before reviewing (see
  `api-canary`); an endpoint nobody remembers is the one that is unprotected.
