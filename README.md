<p align="center">
  <img src="assets/logo.svg" alt="Docsumo" width="240">
</p>

<h1 align="center">Docsumo plugin for Claude Code and Codex</h1>

<p align="center">
  Work with your Docsumo documents by asking your AI agent in plain language.<br>
  The hosted Docsumo MCP server and 12 Docsumo skills, installed together.
</p>

<p align="center">
  <a href="https://github.com/docsumo/docsumo-agent-plugin/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/docsumo/docsumo-agent-plugin?label=release&color=4D61FC"></a>
  <img alt="Works with Claude Code, Claude Desktop and Codex" src="https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Claude%20Desktop%20%7C%20Codex-4D61FC">
  <a href="https://scorecard.dev/viewer/?uri=github.com/docsumo/docsumo-agent-plugin"><img alt="OpenSSF Scorecard" src="https://api.scorecard.dev/projects/github.com/docsumo/docsumo-agent-plugin/badge"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="GUIDE.md"><b>User guide</b></a> ·
  <a href="#skills"><b>Skills</b></a> ·
  <a href="https://support.docsumo.com"><b>Docsumo docs</b></a>
</p>

---

Ask *"Which invoices are waiting for review?"* or *"Add a PO Number field to my Purchase Order document type"*, and
your agent does the work in your Docsumo account. It reads extracted data, reviews and approves documents, sets up
document types and fields, builds and runs workflows, triages Inbox emails, manages Records, and answers questions
from the [Docsumo documentation](https://support.docsumo.com).

## How it works

```mermaid
flowchart LR
    you(["You"]) -- "ask in plain language" --> agent["Claude Code,<br>Claude Desktop or Codex"]
    agent -- "follows" --> skills["Docsumo skills<br>how Docsumo works"]
    agent -- "calls tools with<br>your API key" --> mcp["Docsumo MCP server<br>mcp.docsumo.com"]
    mcp --> account[("Your Docsumo<br>account")]
```

- **The hosted Docsumo MCP server** (`https://mcp.docsumo.com/mcp`) acts in your Docsumo account with your own API
  key.
- **12 Docsumo skills** teach the agent Docsumo's screens, terms and steps. See [Skills](#skills).

## Install

> [!IMPORTANT]
> You need a Docsumo account and your API key. In Docsumo, open **Settings > Webhook & API** and copy the key. Keep
> it private, like a password.

### Claude Code

```bash
claude plugin marketplace add docsumo/docsumo-agent-plugin
claude plugin install docsumo@docsumo --config docsumo_api_key=<YOUR_API_KEY>
```

Run `/reload-plugins` in an open session, or start a new one. Claude Code keeps the key in your system's secure
storage, and the plugin also shows up in the Claude Desktop app's **Code** tab.

### Claude Desktop

Plugins run in the app's **Code** tab:

1. Open the **Code** tab, then **Customize › Plugins**.
2. Choose **+ Add › Add marketplace**, enter `docsumo/docsumo-agent-plugin`, choose
   **Use "docsumo/docsumo-agent-plugin"**, then **Sync**.
3. Open **Docsumo**, choose **Install**, then **Continue**.
4. Add your key: put it in a text file, attach the file to a new session and ask Claude to set up the Docsumo plugin
   with it. Then start a new session and delete the file. The key stays in that first session's history, so delete
   that session too.

Also use Claude Code? Run its commands instead: the two share one install, key included.

### Codex

```bash
codex plugin marketplace add docsumo/docsumo-agent-plugin
codex plugin add docsumo@docsumo
printf 'DOCSUMO_API_KEY=%s\n' '<YOUR_API_KEY>' >> ~/.codex/.env
```

Restart Codex. It reads the key from `~/.codex/.env` when it starts.

<details>
<summary><b>Or let your agent set it up</b></summary>

Paste this into Claude Code or Codex, with your API key in place of `<YOUR_API_KEY>`:

```text
Set up the Docsumo plugin for me from the docsumo/docsumo-agent-plugin GitHub repository
using my Docsumo API key: <YOUR_API_KEY>

In Claude Code, run:
  claude plugin marketplace add docsumo/docsumo-agent-plugin
  claude plugin install docsumo@docsumo --config docsumo_api_key=<the key>
In Codex, run:
  codex plugin marketplace add docsumo/docsumo-agent-plugin
  codex plugin add docsumo@docsumo
  then set DOCSUMO_API_KEY=<the key> in ~/.codex/.env (create the file if needed, replace any
  existing DOCSUMO_API_KEY line, keep the other lines).
Do not repeat the key back to me. When done, tell me to run /reload-plugins (Claude Code) or
restart Codex, then confirm the connected account with docsumo_get_account_user.
```

The key you paste stays in that conversation's history. To keep it out, run the commands yourself.

</details>

Then ask *"Which Docsumo account am I connected to?"* It should reply with your email and organization. To update,
pin a version, change your key or remove the plugin, see the [user guide](GUIDE.md).

## Try it

- "Show me the extracted values of the latest document in my Invoice document type."
- "Which documents are waiting in Review?"
- "Which emails in my Claims Inbox are waiting for review, and which case does each fit?"
- "Which emails in All Inbox need review, and where did the files from the Acme email go?"
- "Add a field for the PO number to my Purchase Order document type."
- "Why is the total on this document wrong?"

## Skills

The agent loads a skill when your question needs it. You don't have to name one.

| Area | Skill | Helps the agent with |
| --- | --- | --- |
| Work in Docsumo | `product-documents-review` | Documents and their statuses, Review and approvals, retries, uploads, downloads and exports |
| | `product-doctype-setup` | Edit Fields (fields, tables, prompts, dropdowns, lookups) and Configure (extraction mode, model, splitting, auto-classification) |
| | `product-workflows` | Building, testing, publishing and running workflows and cases, schedules and case stages |
| | `product-inbox` | A document type's Inbox, All Inbox and a case type's Inbox: what needs review and where an email's files went |
| | `product-tables` | Records (formerly Tables): columns, rows, imports and how lookups use them |
| | `product-account-settings` | Members and access, the API key, webhooks, credits and billing, SSO and activity logs |
| | `product-navigation` | Where screens and settings live: Home, Agents Hub, Inboxes and case types |
| Fix extraction | `extraction-triage` | The first step for a wrong or missing value: checks the inputs and learning references, then picks the next skill |
| | `extraction-fields` | Wrong, missing or misplaced field values, and better field prompts |
| | `extraction-tables` | Missing, extra, merged or shifted table rows and columns |
| | `extraction-visual` | Problems from the page image or OCR, such as poor scans, handwriting and checkboxes |
| Connect | `connection-setup` | Connecting, switching the API key or account, and fixing missing tools or credential errors |

## Good to know

- **It works as you.** Every action runs in your one account, with your permissions.
- **Credits work as in the app.** Uploads, retries and other actions that extract documents spend credits, and the
  agent asks before each one.
- **Uploading files.** The hosted server can't read files on your computer. The agent asks it for a short-lived upload
  link and sends the file with `curl` from your shell. Docsumo keeps the file only until it reaches your account. You
  can always upload in the Docsumo app or by email instead.

## Help and feedback

- **Using Docsumo or the plugin:** [support.docsumo.com](https://support.docsumo.com) or
  [support@docsumo.com](mailto:support@docsumo.com).
- **A bug or an idea:** [open an issue](https://github.com/docsumo/docsumo-agent-plugin/issues/new/choose). Never paste
  API keys or customer documents in an issue.
- **A security problem:** report it privately, as described in [SECURITY.md](SECURITY.md).
- **What changed:** [Releases](https://github.com/docsumo/docsumo-agent-plugin/releases).
- **Contributing:** see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE). The Docsumo name and logos are trademarks of Docsumo Inc. and are not licensed under MIT.
