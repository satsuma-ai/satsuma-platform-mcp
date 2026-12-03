# Connect Satsuma Platform MCP

Use the hosted Streamable HTTP endpoint `https://satsuma-mcp.platform.satsuma.ai/mcp`. A Satsuma Platform account in at least one organization is required.

For clients that support `mcp.json`, use `mcp.json` from this repository. For Cline, add the endpoint as a remote Streamable HTTP MCP server. Complete the client's OAuth sign-in with the member's Satsuma Platform account. Verify the connection by calling `read_satsuma_docs` with `path: "index.md"`.

When building MCP servers or MCP apps, request Satsuma's build instructions and follow its documented CLI workflow.
