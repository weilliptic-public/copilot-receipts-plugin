# Weilliptic Copilot CLI Plugin

GitHub Copilot CLI plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt, and commit as a receipt — providing tamper-proof provenance for AI-generated code.

## Setup

### Prerequisites

- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli) 1.0.125 or later, signed in
- A Weilliptic account file (set as `WEILLIPTIC_ACCOUNT_FILE` environment variable)

```bash
export WEILLIPTIC_ACCOUNT_FILE="/path/to/your/wallet.wc"
```

### Install

```bash
copilot plugin marketplace add weilliptic-public/copilot-receipts-plugin
copilot plugin install weilliptic-receipts@weilliptic-copilot
```

Or test locally:

```bash
copilot --plugin-dir /path/to/copilot-receipts-plugin
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `copilot-pretooluse-hook` | Every Bash/Edit/Write/Create tool use (pre) | Checks token balance / audit quota before allowing tool execution |
| `copilot-audit-hook` | Every Bash/Edit/Write/Create tool use (post) | Records each file edit as a blockchain receipt and debits tokens |
| `copilot-user-prompt-submit-hook` | Prompt submitted | Records the prompt for the turn's receipts |
| `copilot-stop-hook` | End of turn | Debits the turn's remaining LLM calls and links the prompt to its receipts |
| `copilot-session-start-hook` | Session start | Installs the git hook in the project |
| `copilot-session-end-hook` | Session end | Session cleanup |
| `git-commit-hook` | Git post-commit | Persists receipt ledger on commit |

Hook logs are written to `/tmp/copilot-hooks.log`. Add `.weilliptic/` to your project's `.gitignore`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit — showing who changed what, when, and with which AI session.

## License

MIT
