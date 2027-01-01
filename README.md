<p align="center">
  <a href="https://orraagent.com/">
    <img src="assets/og-multiplayer.png" width="100%" alt="Orra — a multiplayer AI IDE. In a group chat, Maya asks Claude to fix a login loop and Leo can review the diff.">
  </a>
</p>

<p align="center">
  <a href="https://orraagent.com/download/"><strong>Download Orra</strong></a> &nbsp;·&nbsp;
  <a href="https://orraagent.com/media/hero-checkout-fix.mp4">Watch the 16s demo</a> &nbsp;·&nbsp;
  <a href="docs/tour.md">Product tour</a> &nbsp;·&nbsp;
  <a href="https://orraagent.com/changelog/">What's new</a>
</p>

Bring **Claude Code, Codex and Grok** into a group chat with a friend. You can each mention your own agents by name. When an agent proposes a change, you can review the diff together in the same thread.

Orra runs on **macOS, Windows and Linux**. The app is free. Use a supported AI plan or choose a free model. Your provider's usage limits still apply.

## Try the $50 checkout bug

A customer adds exactly $50 to their cart. The store promises free shipping, but checkout still adds a fee.

> **You** · `@Dev` Reproduce this with a failing test. Make the smallest fix and show us the diff.

```diff
- return totalCents > 5000
+ return totalCents >= 5000
```

> **Your friend** · What if a $5 coupon brings a $54.99 cart down to $49.99?

The discounted total is one cent below the threshold, so shipping should still cost extra. [Run the example with your agent](docs/first-review.md) or [try a coding challenge in your browser](https://orraagent.com/pair/#playlist).

## Why did New Year’s Day move?

You and a friend share an all-day event. In Warsaw it shows up on January 1. In Los Angeles it shows up on December 31. Can you spot the bug?

```js
const day = new Date('2027-01-01')
for (const timeZone of ['Europe/Warsaw', 'America/Los_Angeles']) {
  console.log(timeZone, day.toLocaleDateString('en-US', { timeZone }))
}
```

[Test three fixes in your browser](https://orraagent.com/pair/?utm_source=github&utm_medium=referral&utm_campaign=pair-calendar&utm_content=readme-play#calendar) or [try it together in Orra](https://orraagent.com/download/?utm_source=github&utm_medium=referral&utm_campaign=pair-calendar&utm_content=readme-date). Ask Claude to reproduce the bug. Have your friend ask Codex for a fix in the same group chat. Does the fix still work in Kiritimati, 14 hours ahead of UTC?

## Get started

1. **[Install Orra](docs/install.md)** and sign in. Pick a model and open an agent chat.
2. **[Invite a friend](docs/tour.md#work-with-a-friend)** or start solo. Ask one agent to write a test and another to review the change.
3. **[Continue on another computer](docs/computers.md)** by opening the same agent under its computer and Space. Its files stay on the host.

<details>
<summary><strong>See how a lead agent hands off work</strong></summary>

In this example, a researcher reads customer feedback and a writer drafts an announcement. The lead combines both replies and asks before publishing.

[![Orra Lead collects replies from Researcher and Author in one conversation](assets/team.png)](docs/tour.md#give-agents-different-jobs)

</details>

## Guides and support

- [Use Claude Code and Codex together](https://orraagent.com/guides/use-claude-code-and-codex-together/)
- [Give parallel agents separate Git worktrees](https://orraagent.com/guides/git-worktrees-for-ai-agents/)
- [Review a change with a friend](https://orraagent.com/guides/share-ai-agent-result/)

**Need help?** [Report a bug or suggest a feature](https://github.com/OrraAgent/orra/issues/new/choose). For account questions, [contact support privately](SUPPORT.md).

This repository contains Orra’s public documentation and issue tracker. The desktop source code is private.

<p align="center">
  <a href="https://orraagent.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://orraagent.com/privacy/">Privacy</a> &nbsp;·&nbsp;
  <a href="https://orraagent.com/terms/">Terms</a> &nbsp;·&nbsp;
  <a href="https://x.com/orra_agent">X</a> &nbsp;·&nbsp;
  <a href="https://t.me/OrraAgent">Telegram</a>
</p>
