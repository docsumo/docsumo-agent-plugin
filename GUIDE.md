# Docsumo plugin user guide

The Docsumo plugin connects your AI assistant to your Docsumo account, so you can work with your documents by asking
in plain language. It works in **Claude Code**, the **Claude Desktop** app (in its Code tab) and **Codex**.

> [!NOTE]
> Support for claude.ai and ChatGPT is coming soon.

**Contents:** [What you can do](#what-you-can-do) · [Before you start](#before-you-start) · [Install](#install) ·
[Check that it works](#check-that-it-works) · [Update](#update) · [Use an earlier version](#use-an-earlier-version) ·
[Remove](#remove) · [Good to know](#good-to-know) · [Troubleshooting](#troubleshooting) · [Get help](#get-help)

## What you can do

| You want to | Try asking |
| --- | --- |
| **Check documents:** see extracted values, find what's waiting in Review, approve, download and export | "Which documents are waiting in Review?" |
| **Set up document types:** add or change fields, tables, prompts and processing settings | "Add a PO Number field to my Purchase Order document type." |
| **Fix extraction issues:** find why a value is wrong and how to fix it | "Why is the total on this document wrong?" |
| **Run workflows and cases:** build, test, publish and run workflows, and sort a case type's Inbox | "Which emails in my Claims Inbox are waiting for review, and which case does each fit?" |
| **Check your Inboxes:** see which emails need review in All Inbox or a document type's Inbox, where each email's files went, and archive, restore or retry them (owners and admins) | "Which emails in All Inbox need review, and where did the files from the Acme email go?" |
| **Manage Records:** look up and update the reference data your lookups use | "Show me the rows in my Vendors Records table." |
| **Get answers:** ask how a Docsumo feature works, from the official documentation | "How does auto-classification work in Docsumo?" |

## How it works

The plugin gives your assistant two things:

- **A secure connection to your Docsumo account.** It uses your API key, so the assistant can see and do only what
  you can in the app.
- **Docsumo know-how.** Built-in guides teach the assistant how Docsumo works, so it uses the right screens, terms
  and steps.

## Before you start

You need a Docsumo account and your **API key**. In Docsumo, open **Settings > Webhook & API** and copy it.

> [!IMPORTANT]
> Keep your API key private, like a password. Anyone with it can act in your Docsumo account.

## Install

### Claude Code

Run this in a terminal, with your key in place of `<YOUR_API_KEY>`:

```bash
claude plugin marketplace add docsumo/docsumo-agent-plugin
claude plugin install docsumo@docsumo --config docsumo_api_key=<YOUR_API_KEY>
```

Then start a new Claude Code session, or run `/reload-plugins` in an open one. Your key is stored in your system's
secure storage. To change it later, run `/plugin`, open **Docsumo** on the **Installed** tab and choose
**Configure options**.

### Claude Desktop

Plugins run in the app's **Code** tab. It shares Claude Code's plugins, so if you use Claude Code too, install there
instead: the two share one install, key included.

1. Open the **Code** tab, then **Customize › Plugins**.
2. Choose **+ Add › Add marketplace**, enter `docsumo/docsumo-agent-plugin`, choose
   **Use "docsumo/docsumo-agent-plugin"**, then **Sync**.
3. Open **Docsumo**, choose **Install**, then **Continue**.
4. Add your key: put it in a text file, attach the file to a new session and ask Claude to set up the Docsumo plugin
   with it. Then start a new session and delete the file. The key stays in that first session's history, so delete
   that session too.

### Codex

Run this in a terminal, with your key in place of `<YOUR_API_KEY>`:

```bash
codex plugin marketplace add docsumo/docsumo-agent-plugin
codex plugin add docsumo@docsumo
printf 'DOCSUMO_API_KEY=%s\n' '<YOUR_API_KEY>' >> ~/.codex/.env
```

Then restart Codex. It reads the key when it starts. To change the key later, edit the `DOCSUMO_API_KEY` line in
`~/.codex/.env` and restart Codex.

## Check that it works

Ask your assistant:

> Which Docsumo account am I connected to?

It should reply with your email and organization. If it doesn't, see [Troubleshooting](#troubleshooting).

## Update

New versions add features and fixes. Update from time to time:

| Claude Code and Claude Desktop | Codex |
| --- | --- |
| `claude plugin marketplace update docsumo`<br>`claude plugin update docsumo@docsumo` | `codex plugin marketplace upgrade docsumo` |

Then start a new session (in Claude Desktop, in the Code tab) or restart Codex.

> [!TIP]
> Claude Code can update the plugin for you. Run `/plugin`, open **docsumo** on the **Marketplaces** tab and choose
> **Enable auto-update**.

## Use an earlier version

Each release has a version tag, such as `v0.1.1`, on the
[Releases page](https://github.com/docsumo/docsumo-agent-plugin/releases). If a new version causes a problem, install
an earlier one. The same steps install a specific version for the first time.

<details>
<summary><b>Claude Code and Claude Desktop</b></summary>

```bash
claude plugin marketplace remove docsumo
claude plugin marketplace add docsumo/docsumo-agent-plugin#v0.1.1
claude plugin install docsumo@docsumo --config docsumo_api_key=<YOUR_API_KEY>
```

Skip the first line for a new install. Removing the marketplace also removes the plugin and your saved key, so enter
the key again. Then start a new session.

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin remove docsumo@docsumo
codex plugin marketplace remove docsumo
codex plugin marketplace add docsumo/docsumo-agent-plugin@v0.1.1
codex plugin add docsumo@docsumo
```

Skip the first two lines for a new install, and add your key as described under [Install](#install). An existing key
stays in `~/.codex/.env`. Then restart Codex.

</details>

A pinned version gets no updates. To return to the latest version, run the same steps without `#v0.1.1` or
`@v0.1.1`.

## Remove

| Claude Code | Claude Desktop | Codex (in this order) |
| --- | --- | --- |
| `claude plugin uninstall docsumo@docsumo`<br>`claude plugin marketplace remove docsumo` | Open **Customize › Plugins › Docsumo** in the Code tab and choose **Remove**. | `codex plugin remove docsumo@docsumo`<br>`codex plugin marketplace remove docsumo` |
| This also deletes your saved API key. Then start a new session. | Then start a new session. | Then delete the `DOCSUMO_API_KEY` line from `~/.codex/.env` and restart Codex. |

## Good to know

- **It works as you.** Everything happens in your account, with your permissions.
- **One key, one account.** To work in a different Docsumo account, use that account's API key.
- **If you regenerate your API key** in Docsumo, enter the new one as described under [Install](#install).

> [!WARNING]
> Credits work as in the app. Uploads, retries, changing a document's type, applying field changes to documents and
> workflow runs that extract documents all spend credits. The assistant asks you before each one.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The assistant can't find Docsumo | **Claude Code:** run `/reload-plugins` or start a new session. `claude plugin list` should show `docsumo@docsumo` as enabled. **Claude Desktop:** start a new session in the Code tab, and check that Docsumo is installed under **Customize › Plugins**. **Codex:** restart Codex. `codex plugin list` should show `docsumo@docsumo` as installed and enabled. |
| "Invalid or expired credential", or a missing API key | Copy your current key from **Settings > Webhook & API** and enter it again as described under [Install](#install). In Codex, check that `~/.codex/.env` has exactly one `DOCSUMO_API_KEY` line, then restart Codex. |
| Results don't match what you see in the app | Your key belongs to another account. Ask *"Which Docsumo account am I connected to?"* |
| "Too many requests" | Your account's API limit is shared with your other integrations. Wait a moment and try again. |
| Docsumo still works after you removed it | **Claude Code or Claude Desktop:** start a new session. **Codex:** run `codex plugin remove docsumo@docsumo` (it works even after the marketplace is removed), then restart Codex. |

## Get help

- Documentation: [support.docsumo.com](https://support.docsumo.com)
- Support: [support@docsumo.com](mailto:support@docsumo.com)
- A bug or an idea: [open an issue](https://github.com/docsumo/docsumo-agent-plugin/issues/new/choose)
- Privacy policy: [docsumo.com/privacy-policy](https://www.docsumo.com/privacy-policy)
