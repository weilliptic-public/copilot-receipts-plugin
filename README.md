# Weilliptic Copilot CLI Plugin

GitHub Copilot CLI plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt, and commit as a receipt — providing tamper-proof provenance for AI-generated code. Works with the Copilot CLI and with Copilot in VS Code, which uses the plugins Copilot CLI installed.

This repository is two things:

- **The macOS plugin**, `weilliptic-receipts` (the files here: `bin/`, `hooks/`, `.github/plugin/plugin.json`).
- **The Weilliptic Copilot marketplace**, `weilliptic-copilot` (`.github/plugin/marketplace.json`). It lists the macOS plugin from this repository and the Windows and Linux plugins from their own repositories, pinned to a release tag:

| Plugin | For | Plugin repository |
|---|---|---|
| `weilliptic-receipts` | macOS (Apple silicon) | this repository |
| `weilliptic-receipts-windows` | Windows 10 and 11 (x64) | [`copilot-receipts-plugin-windows`](https://github.com/weilliptic-public/copilot-receipts-plugin-windows) |
| `weilliptic-receipts-linux` | Linux and WSL on Windows (x86_64 and arm64) | [`copilot-receipts-plugin-linux`](https://github.com/weilliptic-public/copilot-receipts-plugin-linux) |

Install the one for your operating system; the others won't run on your machine. In **WSL**, Copilot runs inside Linux (also for VS Code connected to WSL), so install the Linux plugin in the WSL terminal.

## Setup

### Prerequisites

- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli) 1.0.125 or later, signed in
- Your Weilliptic wallet, exported from the browser extension. The hooks find `wallet.wc` in your Downloads folder (in WSL, also in your Windows Downloads folder); to keep it elsewhere, set:

```bash
export WEILLIPTIC_ACCOUNT_FILE="/path/to/your/wallet.wc"
```

- Windows: PowerShell 7 (Copilot runs the hooks in it) and Git for Windows.

### Install

```bash
copilot plugin marketplace add weilliptic-public/copilot-receipts-plugin
```

then, on macOS:

```bash
copilot plugin install weilliptic-receipts@weilliptic-copilot
```

or on Windows:

```powershell
copilot plugin install weilliptic-receipts-windows@weilliptic-copilot
```

or on Linux and in WSL:

```bash
copilot plugin install weilliptic-receipts-linux@weilliptic-copilot
```

Restart VS Code afterwards if you use Copilot there.

**Copilot CLI on Windows:** Copilot CLI 1.0.129 doesn't run the plugin's session-start hook, which installs the git hooks in a repository, so commits made only with Copilot CLI aren't linked to their receipts yet. Copilot in VS Code, and the other Weilliptic plugins, install them. Receipts and billing for each change work either way.

### Update

```bash
copilot plugin marketplace update weilliptic-copilot
copilot plugin update weilliptic-receipts@weilliptic-copilot
```

(`weilliptic-receipts-windows@weilliptic-copilot` on Windows, `weilliptic-receipts-linux@weilliptic-copilot` on Linux.)

### Remove

```bash
copilot plugin uninstall weilliptic-receipts@weilliptic-copilot
```

### Moving from the earlier Windows marketplace

Windows plugin 0.1.0 came from a marketplace inside `copilot-receipts-plugin-windows` (`weilliptic-copilot-windows`). Move once:

```powershell
copilot plugin uninstall weilliptic-receipts@weilliptic-copilot-windows
copilot plugin marketplace remove weilliptic-copilot-windows
```

then install as above.

### Test locally

```bash
copilot --plugin-dir /path/to/copilot-receipts-plugin
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `copilot-pretooluse-hook` | Every Bash/Edit/Write/Create tool use (pre) | Checks token balance / audit quota before allowing tool execution |
| `copilot-audit-hook` | Every Bash/Edit/Write/Create tool use (post) | Records each file edit as a tamper-evident receipt and debits tokens |
| `copilot-user-prompt-submit-hook` | Prompt submitted | Records the prompt for the turn's receipts |
| `copilot-stop-hook` | End of turn | Debits the turn's remaining LLM calls and links the prompt to its receipts |
| `copilot-session-start-hook` | Session start | Installs the git hook in the project |
| `copilot-session-end-hook` | Session end | Session cleanup |
| `git-commit-hook` | Git post-commit | Persists receipt ledger on commit |

Hook logs are written to `/tmp/copilot-hooks.log` (`%TEMP%\copilot-hooks.log` on Windows). Add `.weilliptic/` to your project's `.gitignore`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit — showing who changed what, when, and with which AI session.

## License

MIT
