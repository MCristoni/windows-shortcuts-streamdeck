# Deck Controls: Windows & Micup plugin for Stream Deck and StreamDock

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/MCristoni/windows-shortcuts-streamdeck)](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest)

A native plugin that puts Windows and [Micup](https://micup.gg) controls on your deck. Every key shows the **real** state, read from Windows or live from Micup, so it stays right when you change things from the app, a headset button or another device.

Built and tested on StreamDock-based decks such as the **Fifine AmpliGame** series; it also runs on Elgato Stream Deck 7.1+.

<p>
  <img src="docs/images/dnd-off.png" width="96" alt="Key image when Do Not Disturb is off">
  &nbsp;
  <img src="docs/images/dnd-on.png" width="96" alt="Key image when Do Not Disturb is on">
</p>

> 🇧🇷 [Leia em português](README.pt-BR.md)

## Actions

**Windows**

| Action | What it does |
| --- | --- |
| **Do Not Disturb Toggle** | Turns Windows 11 Do Not Disturb on or off. The key follows changes made in the Notification Center or the Settings app. |

**Micup**

| Action | What it does |
| --- | --- |
| **Mute** | Mutes or unmutes your microphone. The key shows whether you are muted. |
| **Deafen** | Deafens or undeafens your audio. |
| **Status** | Sets your status: online, idle, do not disturb or invisible. The key lights up when that status is the current one. |
| **Voice Channel** | Joins a voice channel you pick. Pressing it while you are already in that channel leaves the call. |
| **Camera** | Turns your camera on or off. |
| **Micup Volume** | Sets, steps or mutes Micup's volume in the Windows mixer, so it does not touch your system volume. |
| **Performance mode** | Turns Micup's performance mode on or off. |

Keys can show live information in their title. Write a placeholder such as `{state}` or `{volume}` in the key's **Title** field and the plugin fills it in.

## Setup

The Windows action works out of the box. The Micup actions need two things.

### 1. Turn on Micup's global shortcuts

Several keys work by pressing Micup's own shortcut, so the shortcut has to respond while Micup is in the background. Micup ships these shortcuts, but by default they only fire when its window is focused.

In Micup, go to **Settings → Keyboard shortcuts** and turn on **Global keybind** in the row menu of each shortcut you want to drive from the deck — for example *Mute or unmute microphone* (`Ctrl+Shift+M`) and *Turn audio on or off* (`Ctrl+Shift+D`). Each key's settings in the deck app show which shortcut it sends, and you can change it there to match yours.

### 2. Connect your Micup account

Drag any Micup action onto a key and press **Connect** in its settings. A browser tab opens with a code to approve. The plugin never sees your password: your own browser does the sign-in through Micup's browser sign-in flow.

Connecting is optional. Without it the keys still act, but they cannot read the real state, so they only flip their own image.

## Compatibility

| | Status |
| --- | --- |
| Windows 11 (tested on 25H2, build 26200) | ✅ Supported |
| Windows 10 | ⚠️ Untested (Do Not Disturb should drive Focus Assist "Priority only") |
| macOS | ❌ Not supported (the actions use Windows-only APIs) |
| Fifine AmpliGame (tested on the AmpliGame D6) with Fifine Control Deck 3.10 | ✅ Tested |
| Mirabox StreamDock and other StreamDock-based apps | ⚠️ Expected to work (same host as Fifine Control Deck) |
| Elgato Stream Deck 7.1+ | ✅ Supported |

The [Elgato Marketplace listing](https://marketplace.elgato.com/product/shortcuts-for-windows-9ac4f217-bfaa-49c2-bcff-eca3f61d9ca3) is the older 1.0.0.0 release, published under the name *Shortcuts for Windows*, and carries the Do Not Disturb action only. For the Micup actions, install from the [Releases page](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest).

## Installation

- **Fifine AmpliGame / Fifine Control Deck / StreamDock**: download the installer package `com.mcristoni.windows-shortcuts.sdPlugin` from the [Releases page](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest) and open it in the app.
- **Elgato Stream Deck**: download `com.mcristoni.windows-shortcuts.streamDeckPlugin` from the [Releases page](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest) and double-click it.

Step-by-step instructions, including uninstalling and troubleshooting, are in [How to use](docs/how-to-use.md).

## Documentation

| Document | What's inside |
| --- | --- |
| [How to use](docs/how-to-use.md) | Installing, adding keys, connecting Micup, what each state means, troubleshooting |
| [How it works](docs/how-it-works.md) | Architecture, the Windows and Micup interfaces behind each action, design decisions and known limitations |
| [Development](docs/development.md) | Building from source, project layout, scripts, debugging |
| [Changelog](CHANGELOG.md) | Version history |

## Building from source

Requires Windows and Node.js 20 or newer.

```bash
npm install
npm run pack
```

The installers are written to `dist/`. See [Development](docs/development.md) for the full workflow.

## Privacy

The plugin talks to Windows and to the Micup instance you choose. No telemetry, no accounts of its own, no third-party services. Your Micup session token is kept in the host app's global settings and is used for one thing: reading your live state. Revoke it any time from Micup's session list, or press **Sign out** in a key's settings.

## License

[MIT](LICENSE). The plugin and category icons are based on [Lucide](https://lucide.dev) (ISC) and the Micup action icons on [Phosphor Icons](https://phosphoricons.com) (MIT); see [Third-party notices](THIRD_PARTY_NOTICES.md).

This project is not affiliated with or endorsed by Microsoft, Micup, Elgato (Corsair), Mirabox or Fifine.
