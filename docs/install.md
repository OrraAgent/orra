[← Orra](../README.md) · [First task](first-review.md) · [Connect computers](computers.md)

# Install Orra

[Choose your download](https://orraagent.com/download/). The download page lists the builds available for each platform.

| Computer | System | How to open Orra |
| --- | --- | --- |
| Mac with Apple silicon | macOS 14 or later | Open the Apple silicon DMG, drag Orra to Applications and open it there. |
| Intel Mac | macOS 15 or later | Choose the Intel DMG and drag Orra to Applications. |
| Windows PC | Windows 10 or later, x64 | Open the downloaded EXE and follow the installer. |
| Linux PC | x64 | Allow the AppImage to run as a program and open it. Linux follows a separate release track. |

On a Mac, **Apple menu → About This Mac** shows the chip or processor. Choose Apple silicon for an Apple M-series chip.

## Start a chat

Sign in when you first open Orra. Connect a supported provider or choose a free model. Orra is free to use. Your AI provider controls its own usage limits and pricing.

Open a chat with an agent. For a first task that needs no project files, paste this example.

```text
A chat has message IDs [71, 72]. On reconnect it receives [72, 73].
Messages 72 and 73 have identical text but different IDs.
Write a JavaScript function that keeps each ID once, in arrival order.
Show a test that proves both messages survive.
```

The expected result is `[71, 72, 73]`. If the agent drops 73, ask how it decided that two messages were the same.

## Updates

Use **Check for Updates** on Mac or Windows. [Read the changelog](https://orraagent.com/changelog/) to see which features your version includes. The [multi-computer agent list](computers.md) requires Orra 0.2.70 or later on each Mac or Windows PC.

For help with an installation, [email support](mailto:support@orroagent.run) with your operating system, Orra version and the step where you got stuck. Omit personal files and credentials.
