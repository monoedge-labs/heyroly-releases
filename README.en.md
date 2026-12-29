<div align="center">

# HeyRoly

**Talk to your Bots on Mac and iPhone. The work happens on your own computer.**

**[Download for Mac](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)** · [Releases](https://github.com/monoedge-labs/heyroly-releases/releases) · [Report a problem](https://github.com/monoedge-labs/heyroly-releases/issues) · [Chinese](README.md)

</div>

Every Bot has a name, a job and one ongoing conversation. Start on the Mac and carry on from your phone.

The app is in Chinese for now. Buttons and menus are translated below.

## Install

**What you need**

- A Mac with Apple silicon and macOS 12 or later.
- A command-line AI tool on that Mac, installed and signed in, such as Claude Code or Codex.
- iOS 17 or later, to use it on a phone.

**Mac**

1. Download [HeyRoly.dmg](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg), open it and drag HeyRoly to Applications.
2. Open HeyRoly from Applications. The first time, it downloads a runtime component of about 90 MB. It is ready when its menu bar icon says that Poly is running.

New versions are announced in the app, and **Check for Updates** in the menu bar looks for one at once. Version 0.2.7 and older do not receive updates: download the new version and install it over the old one once.

**iPhone**: in private testing, installed through a TestFlight invitation, which you can ask a maintainer for.

## Connect the phone to the Mac

Choose one of two ways:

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
