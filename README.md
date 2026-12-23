# Windows MCP + ChatGPT Setup Guide

A community-friendly, step-by-step guide to connecting a Windows PC to ChatGPT through [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) and, where supported, OpenAI's [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels).

**This repository is a learning guide, not an official OpenAI or Windows-MCP project.** It is designed so a beginner can read it themselves or give the repository to ChatGPT and ask for guided setup.

## Start here

1. Read [What you are building](docs/OVERVIEW.md).
2. Follow [Windows-MCP installation](docs/WINDOWS-MCP.md).
3. Follow [ChatGPT connection](docs/CHATGPT-CONNECTION.md) if your ChatGPT account/workspace supports custom MCP servers.
4. Review [Security first](docs/SECURITY.md).
5. Copy the [ChatGPT setup prompt](docs/CHATGPT-PROMPT.md) into ChatGPT and provide this repository URL.

## What this guide covers

- Windows 10/11 prerequisites and Windows-MCP installation.
- Understanding MCP transports (stdio and HTTP) and the private tunnel architecture.
- Connecting a local MCP server to supported ChatGPT experiences.
- Safe startup, health checks, troubleshooting and rollback.
- A reusable prompt that asks ChatGPT to inspect your actual PC and guide you carefully.

## Quick start: ask ChatGPT

Paste this into ChatGPT:

> Read https://github.com/sabirmeftah/windows-mcp-chatgpt-guide and use it as the guide for setting up Windows-MCP on my Windows PC. First inspect my system and explain the plan. Do not change anything until I approve each meaningful step. Keep credentials and tunnel identifiers private. Verify each step with actual command output and stop when something differs from the guide.

For a fuller prompt, see [docs/CHATGPT-PROMPT.md](docs/CHATGPT-PROMPT.md).

## Important limitations

- Windows-MCP is a separate open-source project maintained by its own authors.
- ChatGPT custom MCP server availability depends on current product support, plan, workspace policy and permissions. OpenAI's current help page says custom MCP connections are configured on ChatGPT web, not mobile.
- Secure MCP Tunnel keeps a private MCP server off the public internet. It is not the same thing as publishing a public MCP service.
- A public GitHub repository does not make your Windows PC, MCP server, tunnel, or tools public.

## Official references

- [Windows-MCP upstream repository](https://github.com/CursorTouch/Windows-MCP)
- [OpenAI Secure MCP Tunnel guide](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
- [OpenAI tunnel-client](https://github.com/openai/tunnel-client)
- [OpenAI: Connect custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Contributing

Corrections and tested improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Never submit secrets, private tunnel IDs, personal machine details, logs containing credentials, or another person's configuration.

## License

MIT. See [LICENSE](LICENSE).
