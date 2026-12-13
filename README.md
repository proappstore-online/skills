# ProAppStore skills and support

This repository is the public home of two things:

- **The ProAppStore plugin for AI clients:** seven [Agent Skills](https://agentskills.io/specification) and the
  ProAppStore MCP server, for creating, securing, shipping, upgrading and auditing
  [ProAppStore](https://proappstore.online) apps.
- **Support:** questions, bug reports and suggestions about ProAppStore.

## Install the plugin

| Client | Command |
|---|---|
| Claude Code | `/plugin marketplace add proappstore-online/skills`, then `/plugin install proappstore@proappstore` |
| Codex | `codex plugin marketplace add proappstore-online/skills`, then install `proappstore@proappstore-local` |
| Other clients | Copy a `skills/<name>/` directory and connect `https://mcp.proappstore.online/mcp` |

The plugin carries no credentials: you sign in with your own account. See [`skills/README.md`](./skills/README.md) for
each skill, and the [documentation](https://docs.proappstore.online/skills/) for updating and removing it.

## Get help

[Open an issue](https://github.com/proappstore-online/skills/issues). Issues are public, so leave out passwords, keys
and personal details. For privacy requests, use the contact in the [privacy policy](https://proappstore.online/privacy).

## Contributing

The plugin files are developed and tested in the ProAppStore platform repository, then released here. Please open an
issue rather than a pull request.
