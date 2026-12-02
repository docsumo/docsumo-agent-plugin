# Contributing

Thanks for helping improve the Docsumo plugin. Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Issues: anyone

[Open an issue](https://github.com/docsumo/docsumo-agent-plugin/issues/new/choose) for a bug, a wrong or unclear answer
from a skill, or an idea. Issues are public: never include an API key, customer documents or extracted data. For help
with your own account, contact [support@docsumo.com](mailto:support@docsumo.com). Report security problems privately,
as [SECURITY.md](SECURITY.md) describes.

## Pull requests: maintainers only

Code changes come from Docsumo's maintainers, so only collaborators on this repository can open pull requests. If you
have a fix in mind, describe it in an issue and a maintainer will make the change.

## For maintainers

### Branches

| Branch | What it is |
| --- | --- |
| `main` | The default branch. Every user installs it, and a merge with a new version releases it. |
| `staging` | Where changes land first. Testers can install it with `#staging` (Claude Code) or `@staging` (Codex). |
| `feature/…`, `bugfix/…`, `hotfix/…` | Work branches, cut from `staging` (a hotfix from `main`). The organization only allows these prefixes, plus `experiment/`, `security/` and `dependabot/`. |

### Pull requests

- Into `staging`: 1 approval, then **Squash and merge**. Bringing `main` back into `staging` after a hotfix uses
  **Create a merge commit** instead, so the history stays shared.
- Into `main`: 2 approvals, one of them from [`@docsumo/plugin-maintainers`](.github/CODEOWNERS), then
  **Create a merge commit**. Your own approval doesn't count.
- The `Validate / plugin` check must pass. It validates the plugin and the marketplace with Claude Code, checks that
  both `plugin.json` files carry the same version and, on pull requests into `main`, that the version is higher than
  the one on `main` and every release.
- Suggested titles, not enforced:
  - A pull request that ships or tests a version names its target and the version, so everyone can see what it
    releases: `[Merge Main] v0.1.3: …` for a release, `[Merge Staging] v0.1.3: …` or
    `[Merge Staging] v0.1.3-rc1: …` for `staging`.
  - Other pull requests use the Conventional Commits style the history uses, for example `feat(skills): …` or
    `fix(ci): …`.

Dependabot opens its monthly update into `staging`, but a security update always targets `main`: change that pull
request's base to `staging`.

Versions, pre-releases and releases are in [RELEASING.md](.github/RELEASING.md).

### Repository layout

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code plugin manifest and MCP server |
| `.claude-plugin/marketplace.json` | Marketplace entry, read by both Claude Code and Codex |
| `.codex-plugin/plugin.json`, `.codex-plugin/mcp.json` | Codex plugin manifest and MCP server |
| `skills/` | Skills shared by every client |
| `assets/` | Docsumo icon and logo |
| `.github/` | Workflows, the version script, code owners, issue forms and the release steps |

### Keep private data out

The repository is public. `.gitignore` ignores every top-level path except the ones the plugin ships, and blocks
documents, exports and key files everywhere, so a stray file can't be committed by accident. Add a new top-level path
to it on purpose.
