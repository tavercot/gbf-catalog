# GitHub

Access GitHub repositories, source code, issues and pull requests through the official GitHub MCP server with read-only access.

## Prerequisites

Create a [GitHub personal access token](https://github.com/settings/personal-access-tokens) and configure the `GITHUB_MCP_TOKEN` environment variable.

## Codex

Add the following to `~/.codex/config.toml`:

```toml
[mcp_servers.github]
url = "https://api.githubcopilot.com/mcp/readonly"
bearer_token_env_var = "GITHUB_MCP_TOKEN"
```

## Claude Code

Add the following to `.mcp.json`:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/readonly",
      "headers": {
        "Authorization": "Bearer ${GITHUB_MCP_TOKEN}"
      }
    }
  }
}
```

## GitHub Copilot

GitHub Copilot CLI includes the GitHub MCP server by default.

## References

- [GitHub MCP Server](https://github.com/github/github-mcp-server)
