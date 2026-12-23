# Contributing

Thanks for helping make Windows MCP setup easier to understand.

## Good contributions

- Clearer beginner explanations.
- Verified Windows-specific setup steps.
- Troubleshooting steps with reproducible evidence.
- Updates when Windows-MCP, tunnel-client or ChatGPT UI changes.
- Safer defaults and better verification.

## Requirements

- Link to official upstream documentation for version-sensitive claims.
- State the Windows version and tool versions used to test a change.
- Separate verified results from assumptions or untested suggestions.
- Use placeholders for IDs, usernames, paths and secrets.
- Do not commit `.env`, credentials, real tunnel IDs, local profiles, private logs or personal PC configuration.
- Never recommend disabling security protections or exposing a local MCP server publicly as a shortcut.

## Pull request checklist

- [ ] Tested on a clean or clearly described Windows environment.
- [ ] Commands match current upstream help/docs.
- [ ] No personal data, credentials or private identifiers.
- [ ] Describes expected output and rollback.
- [ ] Distinguishes tested steps from untested notes.
