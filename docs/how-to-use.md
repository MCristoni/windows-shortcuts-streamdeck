# How to use

This guide covers installing the plugin, putting its actions on keys, connecting your Micup account, and fixing common problems.

## Requirements

- Windows 11 (Windows 10 is untested).
- For the Micup actions: the Micup desktop app, and a Micup account if you want the keys to show the real state.
- One of these host apps:
  - **Elgato Stream Deck** 7.1 or newer, with any Elgato Stream Deck device.
  - **Fifine Control Deck** (Fifine AmpliGame decks), **Mirabox StreamDock** or another StreamDock-based app.
- Windows PowerShell 5.1, which ships with Windows. The plugin does not need administrator rights.

## Install

### Elgato Stream Deck

The [Elgato Marketplace listing](https://marketplace.elgato.com/product/shortcuts-for-windows-9ac4f217-bfaa-49c2-bcff-eca3f61d9ca3) is still the older 1.0.0.0 release, published as *Shortcuts for Windows*, and carries the Do Not Disturb action only. To get the Micup actions, install from the release instead:

1. Download `com.mcristoni.windows-shortcuts.streamDeckPlugin` from the [latest release](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest).
2. Double-click the file. Stream Deck opens and asks to install the plugin.

### Fifine AmpliGame (Fifine Control Deck) / StreamDock

These apps do not read Elgato's `.streamDeckPlugin` files. They use their own installer package: a single file named `com.mcristoni.windows-shortcuts.sdPlugin`, with nothing after `.sdPlugin`.

1. Download `com.mcristoni.windows-shortcuts.sdPlugin` from the [latest release](https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/latest).
2. Open it in the app. The actions then appear in the **Deck Controls** category.

**If your app does not offer to open the package**, install it by hand. The package is a zip archive, so:

1. Close the app (also from the system tray).
2. Rename the downloaded file to `com.mcristoni.windows-shortcuts.sdPlugin.zip`.
3. Open `%APPDATA%\HotSpot\StreamDock\plugins\` in File Explorer (paste the path into the address bar).
4. Extract the zip there. You should end up with:
   ```
   %APPDATA%\HotSpot\StreamDock\plugins\com.mcristoni.windows-shortcuts.sdPlugin\manifest.json
   ```
   If you see `...sdPlugin\com.mcristoni.windows-shortcuts.sdPlugin\manifest.json`, move the inner folder up one level.
5. Start the app again.

## Add a key

1. In the host app, find the **Deck Controls** category in the action list.
2. Drag an action onto a key.
3. The key immediately shows the current state.

### Do Not Disturb

| Key | Meaning |
| --- | --- |
| <img src="images/dnd-off.png" width="72" alt="Bell"> | Do Not Disturb is **off**: notifications show normally. |
| <img src="images/dnd-on.png" width="72" alt="Bell with a z"> | Do Not Disturb is **on**: notification banners are silenced. |

## Use it

- **Press the key** to switch Do Not Disturb on or off. The taskbar bell next to the clock changes at the same time.
- **Change it anywhere else** (Notification Center or *Settings → System → Notifications*) and the key follows within about 2 seconds.
- **Several keys** with this action, on any page or device, always show the same state.

### The Micup actions

The Micup keys need two one-time steps.

**1. Turn on Micup's global shortcuts.** Several keys act by pressing Micup's own shortcut, which by default only fires while Micup's window is focused. In Micup, open **Settings → Keyboard shortcuts** and, in the row menu of each shortcut you want to use, turn on **Global keybind**. The usual ones are *Mute or unmute microphone* (`Ctrl+Shift+M`) and *Turn audio on or off* (`Ctrl+Shift+D`). Every key's settings show the shortcut it sends and let you change it to match yours.

**2. Connect your account.** Open the key's settings and press **Connect**. A browser tab opens with a code to approve. The sign-in happens in your own browser through Micup's browser sign-in flow; the plugin never sees your password, only the session token Micup hands back.

Connecting is optional. Without it the keys still act, but they cannot read the real state, so they only flip their own image.

| Action | Notes |
| --- | --- |
| **Mute** / **Deafen** | Send Micup's shortcut; the state comes from Micup's gateway. |
| **Status** | Set through Micup's API, so it works whether or not the app is focused. |
| **Voice Channel** | Pick a server and a voice channel in the key's settings. Pressing the key while you are already in that channel leaves the call. |
| **Camera** | Sends Micup's camera shortcut. |
| **Micup Volume** | Changes Micup's volume in the Windows mixer, not your system volume. Set an exact level, step it up or down, or mute. |
| **Performance mode** | Sends Micup's performance mode shortcut. |

Any key can show live information in its title: type a placeholder such as `{state}` or `{volume}` into the key's **Title** field.

### What "on" means

Turning Do Not Disturb on selects the Windows **Priority only** profile, which is the same thing the Do Not Disturb button in the Windows 11 Notification Center does. Calls, reminders and apps you marked as priority in *Settings → System → Notifications → Set priority notifications* can still get through.

Turning it off selects the normal (unrestricted) profile.

## Troubleshooting

### A Micup key does nothing

- **The global shortcut is off.** This is the usual cause. Check step 1 above for that specific shortcut.
- **The shortcut in the key's settings does not match the one set in Micup.** Compare the two.
- **Micup is not running.** The shortcut has nowhere to land.

### A Micup key acts but shows the wrong state

Press **Connect** in the key's settings. Without a connected account the plugin cannot read your state, so the key only flips its own image.

### The Do Not Disturb key shows a warning icon when pressed

The plugin could not talk to Windows. Check the plugin log (see [Logs](#logs)) for a line starting with `Failed to toggle Do Not Disturb`. Common causes:

- **PowerShell is restricted by your organization.** Managed PCs sometimes block PowerShell or run it in *Constrained Language Mode*, which prevents the plugin's small helper script from loading. The plugin cannot work around that policy.
- **A Windows update changed the Do Not Disturb internals.** The plugin relies on an internal Windows interface (see [How it works](how-it-works.md#limitations)). Please [open an issue](https://github.com/MCristoni/windows-shortcuts-streamdeck/issues) with your Windows version (`winver`).

### The key does not appear or never reacts (Fifine Control Deck / StreamDock)

- Make sure the plugin folder landed in the right place, with `manifest.json` directly inside `...\plugins\com.mcristoni.windows-shortcuts.sdPlugin\`.
- Check the app log in `%APPDATA%\HotSpot\StreamDock\logs\`. A healthy start contains:
  ```
  Plugin ... com.mcristoni.windows-shortcuts.sdPlugin is now connected
  ```
  If you only see `restartPlugin` lines for this plugin every minute, the app cannot start it. Restart the app, and reinstall the plugin if the problem persists.

### The key shows the wrong state

The key is updated every 2 seconds from the real Windows setting. Do Not Disturb that Windows turns on by itself through automatic rules (for example while gaming, duplicating your display or during scheduled hours) may not be reflected, because those rules don't change the profile you selected. Press the key to take manual control.

### Logs

| Host app | Plugin log folder |
| --- | --- |
| Elgato Stream Deck | `%APPDATA%\Elgato\StreamDeck\Plugins\com.mcristoni.windows-shortcuts.sdPlugin\logs\` |
| Fifine Control Deck / StreamDock | `%APPDATA%\HotSpot\StreamDock\plugins\com.mcristoni.windows-shortcuts.sdPlugin\logs\` |

When reporting a problem, attach the newest `com.mcristoni.windows-shortcuts.0.log`.

## Uninstall

- **Elgato Stream Deck**: open *Preferences → Plugins*, select **Deck Controls** and uninstall it.
- **Fifine Control Deck / StreamDock**: close the app and delete the `com.mcristoni.windows-shortcuts.sdPlugin` folder from `%APPDATA%\HotSpot\StreamDock\plugins\`.

Uninstalling does not change your Windows Do Not Disturb setting, and does not revoke your Micup session. To revoke it, press **Sign out** in a key's settings before uninstalling, or remove the session from Micup's own session list.
