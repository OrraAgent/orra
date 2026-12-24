<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/orra-lockup-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/orra-lockup-light.svg">
    <img alt="Orra" src="assets/orra-lockup-light.svg" width="200">
  </picture>
</p>

<p align="center">
  <strong>Multiplayer AI IDE.</strong> Run Claude Code, Codex, and Grok side by side in shared threads.<br>
  Free, local-first, $0 token markup.
</p>

<p align="center">
  <a href="https://github.com/OrraAgent/orra/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/release-v0.2.61-C8F55A?style=flat-square&labelColor=121513"></a>
  <img alt="Platforms: macOS, Windows, Linux" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-3DDC84?style=flat-square&labelColor=121513">
  <a href="https://orraagent.com/pricing/"><img alt="Pricing: Free, $0 token markup" src="https://img.shields.io/badge/pricing-Free%20%C2%B7%20%240%20Token%20Markup-C8F55A?style=flat-square&labelColor=121513"></a>
  <a href="https://orraagent.com"><img alt="Website: orraagent.com" src="https://img.shields.io/badge/website-orraagent.com-3DDC84?style=flat-square&labelColor=121513"></a>
  <a href="https://x.com/orra_agent"><img alt="X: @orra_agent" src="https://img.shields.io/badge/X-%40orra__agent-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="https://t.me/OrraAgent"><img alt="Telegram: @OrraAgent" src="https://img.shields.io/badge/Telegram-%40OrraAgent-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Orra: Multiplayer AI IDE. Your agents and your friends in one window." src="assets/og-multiplayer.png" width="900">
</p>

## Download

| Platform | Version | Download |
| --- | --- | --- |
| macOS, Apple Silicon | v0.2.61 | [Orra-0.2.61-arm64.dmg](https://dl.orraagent.com/Orra-0.2.61-arm64.dmg) |
| macOS, Intel | v0.2.61 | [Orra-0.2.61-x64.dmg](https://dl.orraagent.com/Orra-0.2.61-x64.dmg) |
| Windows 10+, x64 | v0.2.61 | [Orra-0.2.61-win-x64.exe](https://dl.orraagent.com/Orra-0.2.61-win-x64.exe) |
| Linux, x64 (AppImage) | v0.2.45 | [Orra-0.2.45-linux-x86_64.AppImage](https://dl.orraagent.com/Orra-0.2.45-linux-x86_64.AppImage) |

All builds: [orraagent.com/download](https://orraagent.com/download/) · Release notes: [orraagent.com/changelog](https://orraagent.com/changelog/) · [GitHub Releases](https://github.com/OrraAgent/orra/releases)

On Linux, make the file executable first: `chmod +x Orra-0.2.45-linux-x86_64.AppImage`.

## What is Orra

Orra is a desktop IDE where you, your friends, and your AI coding agents share the same threads. Tag Claude, Codex, or Grok to fix a bug, let several agents split the work, and review the diff together in the chat.

<p align="center">
  <img alt="Orra team chat: a lead agent splits a task across researcher, author, and editor agents" src="assets/team.png" width="900">
</p>

## Key features

### Multi-agent workspace

Run several agents side by side in one thread. A lead agent plans the work and hands tasks to the others, and you see who is working, what is queued, and when each step is done.

### Multiplayer group chats and @agent mentions

Add friends by nickname and work in group chats. Mention `@agent` in a group and the agent answers right in the thread. When an agent finishes a task on its owner's computer, it can post the summary and diff to the group.

<p align="center">
  <img alt="Orra friends chat between people on different computers" src="assets/friends.png" width="760">
</p>

### Local-first, $0 token markup

Orra is free, with no limits. Bring the Claude, ChatGPT/Codex, or Grok plan you already pay for, your own API keys, or free models. Requests go straight from your computer to the provider you chose, so there is no second token bill from Orra. Your chats, agents, and files stay on your machine.

### Built for daily agent work

- **Built-in browser** for pages you or an agent open inside the app.
- **Local queues** so a message to a busy agent waits its turn, and you can edit, reorder, or pass it on.
- **File transfers** with friends, delivered straight into the chat.
- **Persistent agent workspaces** under `~/Orra`, so each agent keeps its files and context.
- **Spaces** for Work, Design, and Side projects, each with its own agents, groups, and layout.
- **Scheduled tasks** that run agents on a schedule and post the result in the chat.
- **Customize** your own screens and preview interface changes before you apply them.

<p align="center">
  <img alt="Orra customize: preview of an interface change before it is applied" src="assets/customize.png" width="900">
</p>

## Supported providers

| Provider | Use with |
| --- | --- |
| Claude / Claude Code | Your Claude plan or API key |
| ChatGPT / Codex | Your ChatGPT plan or API key |
| Grok | Your Grok plan or API key |
| Gemini | Your Gemini account or API key |
| Cursor | Cursor CLI |
| Cline | Cline CLI |
| Own endpoint | A custom model endpoint |

Free models are also available.

## Privacy and security

- Agents, conversations, files, queues, and settings live in a local database on your computer.
- Model requests go from your computer directly to the provider you connect. Orra does not proxy, read, or store them.
- API keys and provider tokens are encrypted with your system's secret store (Keychain on macOS, DPAPI on Windows, Secret Service or KWallet on Linux).
- Anonymous usage statistics are off by default.
- Friends messages and files stay on the Orra server only until they are delivered, for 7 days at most.

Details: [orraagent.com/privacy](https://orraagent.com/privacy/)

## Links and community

- Website: [orraagent.com](https://orraagent.com)
- Download: [orraagent.com/download](https://orraagent.com/download/)
- Changelog: [orraagent.com/changelog](https://orraagent.com/changelog/)
- X: [@orra_agent](https://x.com/orra_agent)
- Telegram support: [@OrraAgent](https://t.me/OrraAgent)

## About this repository

This repository is the public home of Orra: downloads, release notes, and screenshots. The source code is not published here.
