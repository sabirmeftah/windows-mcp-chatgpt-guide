# Security checklist

Windows automation can access sensitive files and perform consequential actions. Treat an MCP server as privileged software.

## Never publish

- Runtime API keys, admin keys, passwords, OAuth tokens, session cookies or recovery codes.
- Real tunnel IDs or private profile configuration.
- Personal machine names, usernames, local directory paths, internal IP addresses or private hostnames.
- Unredacted logs, screenshots, environment files or exported account data.
- Personal scripts/configurations unless they have been reviewed and deliberately generalized.

## Least privilege

- Enable only the tools you need.
- Prefer read-only tools while learning.
- Keep local servers bound to loopback/private interfaces unless there is a reviewed reason not to.
- Do not create inbound firewall rules or router port forwards as a shortcut.
- Use Secure MCP Tunnel for the private connection path where supported.
- Keep Windows, Python, uv, Windows-MCP and tunnel-client updated from their official sources.
- Review every tool's description and impact before approving its use.

## Human approval

Ask ChatGPT to explain a proposed action before it runs. Require explicit approval for file deletion/modification, application installation, settings changes, account access, sending messages, purchases, or other external side effects.

A setup assistant should never silently:
- Disable Windows security controls.
- Run unknown scripts as Administrator.
- Expose a local server to the internet.
- Reuse credentials or tunnel identifiers from another machine.
- Change an unrelated MCP, Codex, IDE or application configuration.

## Secret handling

Use a dedicated restricted runtime key. Keep it local and out of version control. Do not place secrets in command-line arguments if they can be exposed through process listings or shell history. Use an appropriate local secret-entry mechanism and follow OpenAI's current key-handling guidance.

If a secret appears in a public repository, treat it as compromised: revoke/rotate it immediately. Removing it in a later commit does not make the exposed secret safe again.

## Before publishing a contribution

- Search for token-like strings and private identifiers.
- Inspect scripts for embedded credentials and personal paths.
- Remove local logs and machine-specific settings.
- Confirm the change is generic and safe for an unfamiliar Windows user.
