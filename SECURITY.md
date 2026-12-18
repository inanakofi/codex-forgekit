# Security policy

ForgeKit is experimental documentation, not a security-audited installer. Treat generated prompts, shell commands, dependencies and MCP servers as untrusted until reviewed.

## Safe usage

- Start in a disposable local test environment or backed-up development account.
- Inspect diffs, dependency sources and installation scripts before authorizing them.
- Keep sandbox and approval controls enabled; use minimal permissions.
- Use reviewed versions where possible; avoid automatic unverified upgrades.
- Do not expose credentials, private repositories or production services to unfamiliar MCP servers.
- Do not commit generated `config.toml` files, logs or environment data containing secrets. Use redacted examples instead.
- Test backups and rollback before relying on them. Preserve post-install user changes during rollback.
- Never treat a successful build or an AI-generated audit as proof of security.

## Reporting vulnerabilities

If you discover a vulnerability in repository guidance, a dangerous generated command or a sensitive-data exposure, avoid posting exploit-ready details or secrets publicly. If private vulnerability reporting is enabled on the repository, use that feature; otherwise contact the maintainer through an available private channel. If no private channel is available, file a minimal, non-sensitive issue requesting one. Report affected versions, a sanitized reproduction, impact and mitigation suggestions where possible.

Third-party vulnerabilities should be reported to the relevant upstream maintainers. No response or patch timeline is guaranteed.
