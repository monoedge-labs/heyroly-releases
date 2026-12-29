<div align="center">

<img src="docs/images/logo.webp" width="112" alt="The HeyRoly logo, a jellyfish with a service bell on its head">

# HeyRoly

**Talk to your Bots on Mac and iPhone. The work happens on your own computer.**

**[Download for Mac](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)** · [What it does](#what-it-does) · [Install](#install) · [Releases](https://github.com/monoedge-labs/heyroly-releases/releases) · [Chinese](README.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.webp">
  <img src="docs/images/hero-light.webp" alt="On the Mac, a Bot explains why the checkout page went blank and waits for two commands to be approved. The iPhone lists the same Bots.">
</picture>

</div>

Every Bot has a name, a job and one ongoing conversation. Ask your writing Bot why an opening reads awkwardly, hear the explanation, then have it revised. Open the same conversation the next day, say "make the second sentence shorter", and it still knows what came before.

Start on the Mac and carry on from your phone: both show the same Bots and the same conversations.

The app and its screenshots are in Chinese for now. Buttons and menus are translated below.

## What it does

<table>
  <tr>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/approve-dark.webp">
        <img src="docs/images/approve-light.webp" alt="An approval card in a conversation, listing the two commands to run">
      </picture>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/edit-dark.webp">
        <img src="docs/images/edit-light.webp" alt="A card that changes a Bot, showing its new name and job">
      </picture>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/card-dark.webp">
        <img src="docs/images/card-light.webp" alt="A card for choosing a place and the number of people">
      </picture>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>You approve what matters</b><br>When a Bot asks for approval, you see the full command and can answer on the Mac or the phone.</td>
    <td valign="top"><b>Manage Bots by asking</b><br>Create, rename, give a new job or delete. You see a card first, and nothing changes until you tap.</td>
    <td valign="top"><b>Answer with a tap</b><br>When it needs a choice or some details, a Bot shows a card and carries on once you tap.</td>
  </tr>
</table>

Try saying:

| You say | What happens |
| --- | --- |
| "Make a Bot that sorts my email" | Check the card, tap **Create**, and the new Bot is on the home screen |
| "Sum up yesterday's errors at 9 on workdays" | It runs on time and reports back in this conversation, as long as the computer is on |
| "Remember: weekly reports start with the conclusion" | This Bot keeps it in mind from now on. You can edit or delete it at any time |
| "`@Writer` how do I word a failed login more kindly" | The answer of the Bot named Writer comes back to this conversation |

You can also:

- **Connect several computers**: the phone groups the Bots by computer.
- **Make a call**: talk to a Bot on iPhone, and a record of the call stays in the conversation.
- **Find past sessions**: once enabled under **Settings → Plugins**, search earlier sessions on the computer and quote them in a conversation.

## Install

**Mac**

1. Download [HeyRoly.dmg](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg), open it and drag HeyRoly to Applications.
2. Open HeyRoly from Applications. The first time, it downloads a runtime component of about 90 MB. It is ready when its menu bar icon says that Poly is running.

New versions are announced in the app, and **Check for Updates** in the menu bar looks for one at once. Version 0.2.7 and older do not receive updates: download the new version and install it over the old one once.

**iPhone**: installed through a TestFlight invitation, which you can ask a maintainer for.

**What you need**

- A Mac with Apple silicon and macOS 12 or later.
- A command-line AI tool on that Mac, installed and signed in, such as Claude Code or Codex.
- iOS 17 or later, to use it on a phone.

**Connect the phone to the Mac** in one of two ways:

| Way | In the menu bar of the Mac | On the iPhone |
| --- | --- | --- |
| Account | Click the HeyRoly icon, choose **Sign In**, sign in on the web page and check the pairing code | Under **Settings → Add Computer**, sign in to the same account and pick the computer |
| QR code | Click the HeyRoly icon and choose **Connect Phone** | Scan the code with the camera, check the address and tap **Connect** |

The QR code needs Tailscale on both devices, signed in to the same Tailscale account.

## If the runtime component was not installed

The download was probably interrupted. Choose **Start Poly** in the menu bar to try again. If that fails too, run this line in Terminal and then choose **Start Poly**:

```bash
curl -fsSL https://github.com/monoedge-labs/heyroly-releases/releases/download/runtime/install.sh | bash
```

## Your data

- Conversations are stored on your computer and on the devices connected to it. Keys are stored on the computer only.
- What you say goes to the provider of the model you choose. In a real-time call, your voice goes to the speech service you choose.
- When a phone connects through the account, its requests pass through the account's gateway to your computer.

## Current limits

- New approval requests do not reach a phone that has been locked, or out of the app, for a while. Open the app to see them.
- The Mac app has no speech or notifications.

## Feedback

Report a problem or share an idea [here](https://github.com/monoedge-labs/heyroly-releases/issues).
