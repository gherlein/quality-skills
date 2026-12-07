# quality-skills

Language-neutral quality skills: testing guardrails, edge cases, security review, API canaries, refactoring and comment cleanup.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `test-as-guardrails` | Three-context testing workflow that prevents specification gaming, with edge-case categories for Go, web, embedded, distributed. |
| `edge-case-discovery` | Two-step systematic discovery of missing edge cases, with checklists for Go, web, embedded RP2040, and K8s. |
| `security-rules` | Threat modeling and a secure-coding checklist for reviewing or writing code: trust boundaries, STRIDE threats, input handling, authn/authz, secrets, crypto, files and paths, processes, dependencies, error handling, with Go, Rust and web/API specifics. |
| `api-canary` | Discover every externally exposed API endpoint, then generate a standalone black-box canary test framework that probes the live service from outside the deployment boundary. |
| `refactoring` | Safe incremental refactoring with continuous test verification and code-smell detection (Go, frontend, distributed). |
| `clean-comments` | Remove obvious, redundant, or process-narrating comments from code, following standard WHY-not-WHAT comment conventions. |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

Original works by Greg Herlein. `security-rules` uses the public [STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) threat model and the [OWASP Top 10](https://owasp.org/Top10/) categories as checklists.

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE).
