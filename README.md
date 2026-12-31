<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Zousan icon">
</p>

<h1 align="center">Zousan</h1>

<p align="center">A fast, native PostgreSQL client for macOS, Windows and Linux.<br>Browse and edit tables, write SQL, read query plans and ask AI, with guardrails that keep production safe.</p>

<p align="center">
  <a href="https://zousan.app/"><b>Website</b></a> ·
  <a href="https://github.com/shawnzxx/zousan-releases/releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center"><b>English</b> | <a href="README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.png">
  <img src="screenshots/hero-light.png" alt="Zousan's main window: the server's tables in the sidebar, the customers table in a grid, and the Row Inspector showing the chosen row's fields" width="100%">
</picture>

## See it in action

<p align="center">
  <img src="screenshots/demo.gif" alt="A short tour: browsing a table, running a query, reading a visual query plan, asking AI for SQL, and Quick Open" width="100%">
</p>

| Write SQL, see results | See why a query is slow |
| --- | --- |
| ![The SQL editor with a query and its results](screenshots/sql.png) | ![A visual query plan with its slowest step marked](screenshots/plan.png) |
| **Ask AI in plain words** | **Jump anywhere with ⌘P** |
| ![The AI panel answering with SQL and a preview of its rows](screenshots/ai.png) | ![Quick Open finding tables as you type](screenshots/quick-open.png) |

## Features

- **Native and fast.** A real desktop app, not a web page in a window. Big results stream in as they arrive, and deep pages of large tables open as fast as the first one.
- **Connect the way you need.** Save your servers with a name and a colour, or paste a `postgres://` URL. TLS with certificate checks, SSH tunnels with keys or certificates, and a Pre-Connect script for short-lived tokens. Passwords stay in the system keychain. A dropped connection reconnects on its own.
- **Browse and edit tables.** Filter, sort and page through rows. Follow foreign keys to the referenced row and back. Inspect a row as fields or JSON, stage your edits, and save them together when you are ready. Structure and DDL views show what a table is made of.
- **A SQL editor that helps.** Completion for tables and columns, formatting, comments, and errors marked before you run. Every run is kept in a history you can search and star. Open and save `.sql` files.
- **Visual query plans.** Explain and Explain Analyze show the plan as a tree. Each step shows its time and rows, and the hotspots are marked in plain words.
- **AI that asks before it acts.** Press ⌘K to ask about your data in plain words. The AI writes SQL, explains errors and plans, and fixes a failed statement. Nothing goes into your editor and the SQL it proposes runs only when you choose. With **Send sample data to the AI** on, it may first check its work with read-only queries, shown in the answer and never run on Production Protection servers. *Preview* tries a change in a transaction that is always rolled back. Use Claude Code, Codex, Gemini CLI, Ollama, OpenAI, Anthropic, DeepSeek, OpenRouter or any OpenAI-compatible service.
- **Guardrails for production.** Give each server an Execution Rule: **Read-only** blocks every write, and **Double-confirm** shows the whole batch before it is saved or run. DROP, TRUNCATE and DELETE without WHERE ask first. You can keep any server's schema and data away from AI.
- **Keyboard first.** Quick Open (⌘P) jumps to any table, view, query or server. The Command Palette (⇧⌘P) lists every command with its shortcut.
- **Import and export.** Export rows or results as CSV, JSON or SQL INSERT statements, and import CSV as new rows.
- **Server activity.** See who is connected, what is running and which session blocks which. Cancel or end a session from the list.
- **Automatic updates.** The app checks for new versions and downloads only what changed.

## System requirements

- **macOS:** Apple silicon or Intel.
- **Windows:** x64 or ARM64.
- **Linux:** x64 or ARM64, with WebKitGTK installed.
- **PostgreSQL:** any server you can reach from your computer, directly or through SSH.

## Download and install

You can install Zousan with one command or download an installer.

### Install with one command

**macOS and Linux:**

```sh
curl -fsSL https://github.com/shawnzxx/zousan-releases/releases/latest/download/install.sh | sh
```

On macOS, the command installs the app in `/Applications`, or in `~/Applications` when you cannot write there. On Linux, it installs the app in `~/.local` and adds it to your applications menu. You do not need administrator rights.

**Windows (PowerShell):**

```powershell
irm https://github.com/shawnzxx/zousan-releases/releases/latest/download/install.ps1 | iex
```

The command installs the app for your user in `%LOCALAPPDATA%\Programs\Zousan`.

### Download manually

Get the file for your computer from the [latest release](https://github.com/shawnzxx/zousan-releases/releases/latest).

| System | File |
| --- | --- |
| macOS (Apple silicon) | `zousan-<version>-arm64.dmg` |
| macOS (Intel) | `zousan-<version>-amd64.dmg` |
| Windows (x64) | `zousan-setup-<version>-amd64.exe` |
| Windows (ARM64) | `zousan-setup-<version>-arm64.exe` |
| Linux (x64), Debian or Ubuntu | `zousan_<version>_amd64.deb` |
| Linux (ARM64), Debian or Ubuntu | `zousan_<version>_arm64.deb` |
| Linux, other distributions | `zousan-<version>-linux-<arch>.tar.gz` |

`SHA256SUMS` in each release lists the checksum of every file.

> **NOTE:** The macOS app is signed and notarized by Apple. The Windows installer does not have a code signature yet, so Windows SmartScreen may warn you. Choose **More info**, then **Run anyway**.

## Updates

Zousan checks for updates while it runs. You can also choose **Check for Updates…** in Settings. When a new version is ready, the app downloads only what changed, and **Relaunch Now** starts the new version.

## Privacy

- Your passwords stay in the system keychain. They are never written to the app's files.
- AI is off until you set it up. The AI sees table and column names, not your rows, unless you turn on **Send sample data to the AI**.
- A server with **Don't send this Server's schema or data to AI** is never shown to the AI, or to AI agents.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/shawnzxx/zousan-releases/issues).
