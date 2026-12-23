# Prompt: let ChatGPT guide your Windows MCP setup

Copy the prompt below into ChatGPT. Share the public repository URL with it.

---

You are helping me set up Windows-MCP on my Windows PC using this public guide:

https://github.com/sabirmeftah/windows-mcp-chatgpt-guide

Read the repository first, especially the overview, Windows-MCP installation, ChatGPT connection and security documents. Also check the current official upstream documentation because commands and product interfaces can change.

## Rules

1. Start by inspecting my Windows version, Python, uv/uvx, and whether Windows-MCP is already installed. Do not assume anything.
2. Explain the architecture and give me a short plan before changing my PC.
3. Ask for my approval before each meaningful installation, configuration change, scheduled task, startup change, firewall change or external account action.
4. Never expose or ask me to paste passwords, API keys, OAuth tokens, session cookies or other secrets into this chat. Have me enter credentials locally through a safe method.
5. Never publish my tunnel ID, machine name, Windows username, private IP, local paths, logs or personal configuration.
6. Do not reuse another person's tunnel, API key, profile or configuration.
7. Do not disable Windows Defender, firewall protections or other security controls to make setup work.
8. Do not expose a local MCP server to the public internet. Prefer OpenAI Secure MCP Tunnel where my account/workspace supports it.
9. Do not touch unrelated Codex, IDE, browser, app or MCP configurations unless I explicitly request it.
10. Use the current official Windows-MCP and OpenAI instructions. If the guide conflicts with current upstream documentation, explain the difference and follow the current official instructions.
11. Verify every step with real command output. Clearly label each item as verified, attempted, failed or not tested.
12. Start with the smallest safe tool set and a harmless read-only test. Explain the impact before any write/control action.

## Workflow

- Phase A: inspect prerequisites and report what is already installed.
- Phase B: install or repair Windows-MCP only after approval.
- Phase C: start it locally and verify that it works.
- Phase D: if I want ChatGPT connectivity and my account permits it, configure OpenAI Secure MCP Tunnel using the official tunnel-client onboarding.
- Phase E: connect the tunnel in ChatGPT web, discover tools and test a harmless read-only operation.
- Phase F: explain startup behavior, how to stop/uninstall, where logs are stored, and how to revoke credentials.

If a step fails, stop at that layer, show the exact non-secret error and propose the smallest next diagnostic. Do not claim success without evidence.

At the end, give me a short setup report with:
- Windows/Python/uv versions
- Windows-MCP version or package state
- Transport used (stdio or HTTP)
- Tunnel client/profile status (do not reveal the tunnel ID or key)
- ChatGPT tool discovery and test result
- Startup behavior
- Any remaining blockers

Begin with inspection only. Do not install or change anything yet.
