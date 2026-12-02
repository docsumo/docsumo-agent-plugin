# Security policy

## Report a vulnerability

Report it privately through
[GitHub's private vulnerability reporting](https://github.com/docsumo/docsumo-agent-plugin/security/advisories/new).
Don't open a public issue, and don't include API keys, customer documents or extracted data in the report.

Include what you found, how to reproduce it and what it could affect. The maintainers reply on the advisory.

## What this covers

- This repository: the skills, the plugin and marketplace manifests, the MCP server configuration and the workflows.
- The hosted Docsumo MCP server (`mcp.docsumo.com`) as this plugin uses it.

Problems in your own Docsumo account, such as unexpected access, go to [support@docsumo.com](mailto:support@docsumo.com).

## Supported versions

Fixes go into the next release. Only the latest release on the
[Releases page](https://github.com/docsumo/docsumo-agent-plugin/releases) is supported, so update rather than staying
on an older tag.

## If your API key was exposed

Regenerate it in Docsumo under **Settings > Webhook & API**, then enter the new key as the
[user guide](GUIDE.md#install) describes.
