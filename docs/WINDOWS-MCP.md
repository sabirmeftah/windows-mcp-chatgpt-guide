# Install Windows-MCP

This guide uses the upstream Windows-MCP project. Always check its current README and release notes before installing because prerequisites and commands can change.

Upstream: https://github.com/CursorTouch/Windows-MCP

## 1. Check Windows and Python

Open PowerShell (not necessarily as Administrator) and check:

```powershell
winver
py --version
```

The upstream README currently lists Windows 10/11 and Python 3.14+ as prerequisites. If your Python version is older, install a supported version from the official Python distribution and re-check.

## 2. Install uv

Windows-MCP is distributed on PyPI and the upstream guide uses Astral's `uv` / `uvx` tooling.

Install uv using the official instructions:
https://docs.astral.sh/uv/getting-started/installation/

Then open a new PowerShell window and verify:

```powershell
uv --version
uvx --version
```

If PowerShell cannot find the commands, follow Astral's PATH troubleshooting instructions and reopen the terminal.

## 3. Check the Windows-MCP command

Run:

```powershell
uvx windows-mcp serve --help
```

The first run may take longer while dependencies are downloaded. Read any error carefully; do not assume a timeout means installation succeeded.

## 4. Start the server for a local test

The upstream quick-start command is:

```powershell
uvx windows-mcp serve
```

Keep this terminal open while testing. Stop it with Ctrl+C.

This command is a local server process; it does not by itself connect ChatGPT to your PC. The client/connector and network path must also be configured.

## 5. Optional: start at Windows sign-in

The upstream project documents a built-in `windows-mcp install` command that creates a per-user Scheduled Task, and `windows-mcp uninstall` to remove it. Check the current upstream help before using it:

```powershell
windows-mcp install --help
windows-mcp uninstall --help
```

Only enable automatic startup after a manual run works and you understand what the task will launch. Inspect the Scheduled Task and its command before relying on it.

## 6. Verify before connecting

Record the actual results of:

- Windows version.
- Python version.
- uv and uvx versions.
- Windows-MCP help output.
- Whether the server starts and remains running.
- Any error text, with secrets and personal paths removed before sharing.

Do not post full logs publicly without reviewing them.

## 7. Next step

If the target is ChatGPT, continue to [ChatGPT connection](CHATGPT-CONNECTION.md). If the target is another MCP client, follow that client's current official MCP setup instructions instead.

## Troubleshooting

- **First launch is slow:** dependencies may be downloading. Wait for completion and inspect the final output.
- **Command not found:** verify uv installation and PATH, then reopen PowerShell.
- **Python version rejected:** install a version supported by the current upstream Windows-MCP release.
- **Server exits:** preserve the exact error, check upstream issues/releases, and troubleshoot one layer at a time.
