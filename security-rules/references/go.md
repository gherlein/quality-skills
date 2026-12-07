# Go security specifics

## Tools (run through the project's Makefile; see `go-code-quality`)

| Tool | Finds | Command |
| --- | --- | --- |
| govulncheck | Known vulnerabilities in code that is actually called | `go run golang.org/x/vuln/cmd/govulncheck@latest ./...` |
| gosec | Insecure patterns (G101 secrets, G204 exec, G304 path, G402 TLS, ...) | `go run github.com/securego/gosec/v2/cmd/gosec@latest ./...` |
| staticcheck | Bugs that become vulnerabilities | `go run honnef.co/go/tools/cmd/staticcheck@latest -checks=all ./...` |
| race detector | Data races | `make test-race` (`go test -race ./...`) |
| fuzzing | Parser and decoder crashes | `go test -fuzz=FuzzX -fuzztime=60s ./pkg` |

A `#nosec` needs a comment saying why it is safe.

## Patterns

- **Exec:** `exec.Command(path, args...)`, never `exec.Command("sh", "-c", s)`
  with input in `s`. Pass `--` before user-supplied args to tools that parse flags.
- **Paths:** `filepath.Clean` does not confine. Use `os.Root` (Go 1.24+) to
  open files under a directory without escaping it, or resolve with
  `filepath.EvalSymlinks` and check the prefix with a trailing separator.
- **TOCTOU:** open once (`os.OpenFile` with `syscall.O_NOFOLLOW` where a link
  would matter), then `f.Stat()`; do not `os.Stat` then `os.Open`.
- **Temp files:** `os.CreateTemp` / `os.MkdirTemp`; write then `os.Rename`
  within the same directory for atomic replacement.
- **SQL:** `db.Query("... WHERE id = $1", id)`; never `fmt.Sprintf` into SQL.
- **Templates:** `html/template` for HTML (contextual escaping), never
  `text/template` for anything a browser renders.
- **HTTP server:** set `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`,
  `IdleTimeout`; wrap bodies in `http.MaxBytesReader`; the zero-value
  `http.Server` has no timeouts.
- **HTTP client:** set `Timeout`; never `InsecureSkipVerify: true` outside tests;
  validate redirect targets and fetched URLs against an allow-list (SSRF).
- **Crypto:** `crypto/rand` for anything secret (`math/rand` is predictable);
  `crypto/subtle.ConstantTimeCompare` for secrets; `golang.org/x/crypto/argon2`
  or `bcrypt` for passwords.
- **Errors:** check every error, including `Close` on written files (it can
  report the failed write); `errcheck` / `staticcheck` catch the ignored ones.
- **Integer conversions:** `int64` to `int32`/`uint` narrowing from input can
  wrap; check ranges before converting (gosec G115).
- **Terminal output:** escape untrusted strings with `strconv.Quote` or an
  equivalent before printing.
