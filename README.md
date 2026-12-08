# GBF Catalog

A modular catalog of reusable AI agent plugins, skills, and MCP integration guides for software engineering and productivity.

## Getting started

Follow the installation guide for your preferred AI coding agent.

- [Codex](docs/installation/codex.md)
- [Claude Code](docs/installation/claude.md)
- [GitHub Copilot](docs/installation/copilot.md)

## Available plugins

| Plugin | Description |
|---|---|
| [essentials](docs/plugins/essentials.md) | Essential skills and workflows for AI-assisted software engineering and productivity. |

## Integrations

MCP integrations are documented rather than packaged as plugins to allow users to manage their own configuration, credentials, and permissions.

| Integration | Description |
|---|---|
| [GitHub](docs/integrations/github.md) | Read-only access to GitHub repositories, source code, issues, and pull requests. |

## Contributing

See [AGENTS.md](AGENTS.md) for development guidelines.

### Catalog releases

Use [Conventional Commits](https://www.conventionalcommits.org/) on `main`. Use `fix:` for a patch, `feat:` for a minor bump, or `feat!:` for a major bump.

Merge the generated release PR to **bump every plugin to the same catalog version**, even if only one plugin changed. Each release creates one Git tag.

## License

See [LICENSE](LICENSE) for details.
