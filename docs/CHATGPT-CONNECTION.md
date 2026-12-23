# Connect Windows-MCP to ChatGPT

This section describes the private connection route using OpenAI Secure MCP Tunnel. Product UI and eligibility can change; use the current official documentation linked below as the source of truth.

## Before you start

You need:

- A Windows-MCP server that starts successfully.
- Access to an OpenAI Platform organization where you are permitted to create/use tunnels.
- A ChatGPT account/workspace that is permitted to add custom MCP servers.
- A supported tunnel-client release.
- A runtime API key with the required permissions. Treat it as a password.

The Platform tunnel permissions and ChatGPT workspace permissions are separate. The OpenAI documentation currently describes Tunnels Read + Manage for creating/editing tunnels and Tunnels Read + Use for running/selecting them. Workspace admins may separately control custom MCP app creation.

## 1. Read the current official setup

- Secure MCP Tunnel: https://developers.openai.com/api/docs/guides/secure-mcp-tunnels
- tunnel-client onboarding: https://github.com/openai/tunnel-client/blob/master/docs/onboarding.md
- tunnel-client releases: https://github.com/openai/tunnel-client/releases
- Platform tunnel settings: https://platform.openai.com/settings/organization/tunnels
- Runtime API keys: https://platform.openai.com/settings/organization/api-keys

Do not download tunnel-client binaries from unofficial mirrors.

## 2. Identify your local MCP transport

The tunnel client can connect to an MCP server over local stdio or a reachable HTTP MCP endpoint. Use the exact transport and command supported by your installed Windows-MCP version.

For a stdio setup, the upstream Windows-MCP launch command is currently:

```text
uvx windows-mcp serve
```

Use the current tunnel-client quickstart and help output to configure that command. Do not copy another person's tunnel ID, profile, organization, API key or local path.

## 3. Create or select a tunnel

In OpenAI Platform, create or select a tunnel for your own organization. Confirm that the ChatGPT workspace and Platform organization are the intended ones.

Create a restricted runtime API key for the tunnel client. Never put the literal key in:

- GitHub, source control, issue reports or public documentation.
- ChatGPT messages, prompts or screenshots.
- PowerShell command history or scripts.
- Logs, diagnostics, environment examples or shared configuration files.

Enter it locally using a method appropriate to your environment. If it may have been exposed, revoke it and create a replacement.

## 4. Configure and validate tunnel-client

Use the current CLI as the source of truth:

```powershell
tunnel-client help quickstart
tunnel-client profiles samples list
```

Follow the current OpenAI onboarding guide to initialize a profile with your tunnel ID and local MCP command. Then run the documented doctor command, for example:

```powershell
tunnel-client doctor --profile <your-profile-name> --explain
```

Replace the placeholder locally. Do not paste real identifiers or secrets into public issues.

Start the profile using the current documented command, commonly:

```powershell
tunnel-client run --profile <your-profile-name>
```

Keep the process running while discovering and testing tools. Confirm readiness/health in the current client diagnostics or local UI before moving on.

## 5. Add the custom MCP server in ChatGPT

Open ChatGPT on the web and follow the current OpenAI help article:

https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt

The current documented flow is through **Plugins → Add custom MCP server**, then select **Tunnel** as the connection, select/paste the correct tunnel, configure authentication if required, review the risk warning, and create the plugin. The UI and account permissions may differ.

OpenAI currently states that custom MCP server connections are configured on ChatGPT web, not mobile. Check the help article for changes.

## 6. Verify end to end

Do not call setup complete just because the tunnel client starts.

1. Confirm the tunnel client reports healthy/ready.
2. Confirm ChatGPT discovers the expected Windows-MCP tools.
3. Review tool names and descriptions before enabling or using them.
4. Make one harmless read-only test call first, if available.
5. Only test write/control tools after understanding their effect and approving the specific action.

If any checkpoint fails, stop and capture the exact error with secrets removed.

## Common blockers

- **Tunnel not visible:** check organization/workspace association and Tunnels Read + Use permission.
- **Runtime key rejected:** verify it is a runtime key for the correct organization; rotate it if exposed.
- **Server command fails:** run the local Windows-MCP command directly and verify it before involving the tunnel.
- **Tools not discovered:** keep tunnel-client running and check its diagnostics, local MCP transport and server logs.
- **ChatGPT does not show custom MCP options:** check account/workspace eligibility and administrator policy; do not try to bypass restrictions.

## Important distinction

Secure MCP Tunnel is intended to connect private MCP servers to supported OpenAI products without making the server public. OpenAI's documentation says it does not support public plugin submission/distribution. A public-facing MCP service is a separate deployment model and needs its own security design.
