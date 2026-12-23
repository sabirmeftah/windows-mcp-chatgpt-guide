# What you are building

## The pieces

- **Windows PC:** the computer you want an AI assistant to interact with.
- **Windows-MCP:** an MCP server that exposes Windows capabilities as tools. Its available tools and permissions depend on the upstream project version and configuration.
- **MCP client/connector:** the AI application that discovers and calls MCP tools.
- **Secure MCP Tunnel (optional):** an outbound connection path for supported OpenAI products to reach a private MCP server without opening inbound firewall ports or exposing the server to the public internet.

## Request flow

```text
ChatGPT (supported web experience)
        |
        | MCP request
        v
OpenAI-hosted Secure MCP Tunnel
        ^
        | outbound HTTPS polling / responses
        |
tunnel-client running on your Windows PC
        |
        | local stdio or private HTTP connection
        v
Windows-MCP server
        |
        v
Windows operating system
```

The tunnel client runs inside the same trust boundary as the local MCP server. It forwards approved MCP requests to the configured local server and returns the results through the tunnel. The local MCP server does not need to listen on a public internet address.

## Choose the right connection model

| Model | When to use it | Exposure |
|---|---|---|
| Local stdio | A local MCP client launches the server on the same machine | No network listener required |
| Local HTTP | A client on the same machine/network calls an HTTP MCP endpoint | Keep it bound to loopback or a trusted private interface |
| Secure MCP Tunnel | A supported OpenAI product needs to reach a private/local MCP server | Outbound tunnel; server remains private |
| Public HTTPS MCP endpoint | A service is intentionally designed for public/reachable hosting | Requires deliberate hosting, authentication, monitoring and security review |

Do not expose a Windows automation server directly to the internet just to make setup easier.

## What this guide does not assume

- That every ChatGPT account can create custom MCP connections.
- That the mobile ChatGPT app can configure custom MCP servers.
- That a tunnel ID, runtime API key or profile from one person can be reused by another.
- That all tools should be enabled. Start with the smallest useful set and review permissions.

## Sources

- [OpenAI Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
- [Windows-MCP](https://github.com/CursorTouch/Windows-MCP)
