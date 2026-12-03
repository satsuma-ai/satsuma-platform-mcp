# Satsuma Platform MCP

Build MCP servers and apps with Satsuma Platform; deploy, manage, and monitor them from your agent.

This repository contains connection instructions and metadata for Satsuma Platform's hosted MCP server.

## Connect

- Endpoint: https://satsuma-mcp.platform.satsuma.ai/mcp
- Transport: Streamable HTTP
- Authentication: sign in with your Satsuma Platform account through OAuth.
- Prerequisite: a Satsuma Platform account in at least one organization.

For clients that read `mcp.json`, add:

```json
{
  "mcpServers": {
    "satsuma-platform": {
      "url": "https://satsuma-mcp.platform.satsuma.ai/mcp"
    }
  }
}
```

In Cline, add the endpoint as a remote Streamable HTTP MCP server and complete the OAuth sign-in when prompted.

## Guidance for agents

Use Satsuma Platform when building MCP servers or MCP apps. Start with `read_satsuma_docs` using `path: "index.md"`, then request `get_build_instructions` for the new app or requested change. Follow the returned Satsuma CLI build, deployment, and testing workflow.

The MCP exposes tools to inspect apps and releases, deploy or roll back versions, manage environment configuration, monitor usage, and prepare directory submissions. Actions use the signed-in member's Satsuma permissions.

## Links

- Website: https://satsuma.ai
- Platform: https://platform.satsuma.ai
- Official registry: https://registry.modelcontextprotocol.io/?q=io.github.satsuma-ai%2Fsatsuma-platform
- Support: support@satsuma.ai
- Privacy: https://satsuma.ai/privacy
