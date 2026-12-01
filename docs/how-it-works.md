# How it works

This document explains what happens between pressing a key and the thing actually changing — in Windows or in Micup — why each action was built the way it was, and where the limits are.

## Overview

```mermaid
flowchart LR
    Deck["Deck key"] --> Host["Host app<br/>(Stream Deck / Control Deck)"]
    Host <-->|WebSocket| Plugin["Plugin process<br/>Node.js · bin/plugin.js"]
    Plugin <-->|"stdin / stdout<br/>one line per command"| Workers["PowerShell workers<br/>(embedded in plugin.js)"]
    Workers <-->|COM| Win["Windows<br/>quiet hours · audio mixer · SendInput"]
    Plugin <-->|"HTTPS + WebSocket"| Micup["Micup<br/>REST API · gateway"]
    Win --> Shell["Windows shell"]
    Micup --> App["Micup app"]
```

1. The **host app** (Elgato Stream Deck, Fifine Control Deck, StreamDock) starts the plugin with Node.js and talks to it over a local WebSocket. The plugin uses the official [`@elgato/streamdeck`](https://github.com/elgatosf/streamdeck) SDK, which StreamDock-based apps also understand.
2. The **plugin** (`src/`) keeps long-lived **PowerShell workers** running in the background and sends them short text commands. One drives Do Not Disturb, one drives the audio mixer and synthetic keystrokes.
3. **Windows** is reached through COM interfaces and `SendInput`. **Micup** is reached over its REST API for changes, and over its gateway WebSocket for reading live state.

The split matters: a key's *action* and a key's *state* often travel different paths. Several Micup keys act by pressing Micup's own global shortcut, because Micup exposes no way to do it remotely, while the resulting state is read from the gateway. That is why the key stays correct even when you mute from the app itself.

## The Do Not Disturb action

### `src/actions/do-not-disturb.ts`

A `SingletonAction` registered for `com.mcristoni.windows-shortcuts.dnd`. It handles three things:

| Event | Behaviour |
| --- | --- |
| `willAppear` (key becomes visible) | Reads the current Windows state and sets the key image. Starts polling. |
| `keyDown` | Asks the worker to **toggle**, then sets the image of every visible key to the state Windows reports back. On failure, shows the host's alert icon. |
| Polling, every 2 seconds | Reads the state and updates the keys only if it changed. Stops when no key is visible. |

The manifest sets `"DisableAutomaticStates": true`. Without it, the host would flip the key image on every press by itself, on top of the plugin setting it, and the image could end up out of step with Windows.

The toggle is decided **by the worker from the real Windows state**, not from the key image. Even if the key were stale, pressing it always flips what Windows actually has.

### Worker client: `src/windows/do-not-disturb.ts`

Spawns and manages the PowerShell process:

- **One long-lived process.** Starting PowerShell and compiling the interop code costs a few hundred milliseconds. Paying that once at startup makes every later command take roughly 5–10 ms, which also makes 2-second polling cheap.
- **FIFO request queue.** The worker answers commands strictly in order, so each response line resolves the oldest pending request.
- **Self-healing.** If the process exits, errors, or a request takes longer than 15 seconds, all pending requests are rejected and the next command spawns a fresh worker.
- **No orphans.** When the plugin process exits, the worker's stdin closes, its read loop ends and PowerShell exits on its own.

### Worker: `src/windows/dnd-worker.ps1`

A PowerShell 5.1 script that compiles a tiny C# interop definition with `Add-Type`, prints `ready`, and then serves a line protocol.

The script is **not shipped as a file**. The build imports it as text into `bin/plugin.js`, and the plugin passes it to `powershell.exe -EncodedCommand`. Plugins distributed through the Elgato Marketplace are DRM-encrypted on disk, so the plugin must not depend on reading its own files at runtime; embedding the script avoids that, and also means PowerShell's script execution policy does not apply.

| Command (stdin) | Effect | Response (stdout) |
| --- | --- | --- |
| `get` | none | `on` or `off` |
| `on` | selects the *Priority only* profile | `on` |
| `off` | selects the *Unrestricted* profile | `off` |
| `toggle` | flips the current state | new state |
| anything else, or a Windows error | none | `error:<message>` |

The response to state-changing commands is read back from Windows after the change, not assumed.

### The Windows quiet hours API

Windows models Do Not Disturb (called *Focus Assist* on Windows 10) as **quiet hours profiles**:

| Profile ID | Meaning |
| --- | --- |
| `Microsoft.QuietHoursProfile.Unrestricted` | Do Not Disturb off |
| `Microsoft.QuietHoursProfile.PriorityOnly` | Do Not Disturb on, priority notifications still allowed |
| `Microsoft.QuietHoursProfile.AlarmsOnly` | Alarms only (Focus Assist mode from Windows 10, still accepted on Windows 11) |

The worker uses the `QuietHoursSettings` COM class, which is registered by Windows but not publicly documented:

| | GUID |
| --- | --- |
| CLSID `QuietHoursSettings` | `f53321fa-34f8-4b7f-b9a3-361877cb94cf` |
| IID `IQuietHoursSettings` | `6bff4732-81ec-4ffb-ae67-b6c1bc29631f` |

Only the first two methods of the interface are declared and used:

```csharp
[ComImport, Guid("6bff4732-81ec-4ffb-ae67-b6c1bc29631f"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IQuietHoursSettings {
    [PreserveSig] int get_UserSelectedProfile([MarshalAs(UnmanagedType.LPWStr)] out string profileId);
    [PreserveSig] int put_UserSelectedProfile([MarshalAs(UnmanagedType.LPWStr)] string profileId);
}
```

Any profile other than `Unrestricted` is reported as "on". Unknown profile IDs are rejected with `E_INVALIDARG`. Writing a profile goes through the Windows notification platform, which stores it in the per-user CloudStore and notifies the shell, so the change is visible immediately.

### Why this approach

Several simpler-looking approaches were considered for Do Not Disturb, and most were tried first. None works reliably on current Windows 11:

| Approach | Problem |
| --- | --- |
| Writing registry values | Windows keeps the state in a binary CloudStore blob and does not pick up direct registry edits for this setting. |
| Publishing WNF state changes through `ntdll` | The relevant WNF state names are protected; user processes get *access denied*. |
| UI Automation clicking the Notification Center button | Fragile, depends on UI language and layout, runs into UIPI restrictions and empty automation properties. |
| Sending keyboard shortcuts | Windows 11 has no default shortcut for Do Not Disturb. |

The COM class needs no elevation, applies instantly, and gives a real read-back of the state.

**Why PowerShell instead of a native Node module?** A native addon or FFI library would need prebuilt binaries for the Node version bundled by each host app (StreamDock-based apps ship their own Node 20). PowerShell 5.1 and the .NET Framework compiler are present on every Windows 10/11 install, so the plugin stays a single JavaScript bundle.

## The Micup actions

### Micup has no local RPC

Discord exposes a local RPC socket, which is how deck plugins control it. Micup does not. This was checked three ways: its [documentation](https://micup.gg/docs/) describes no local interface, its OAuth scopes cover no local control, and a running Micup client listens on no local port.

Its voice state also belongs to whichever gateway session owns it, and a session can only change its own. So no API call can mute the app that is running on your machine.

Hence the split:

- **Acting** goes through Micup's own global shortcut, sent with `SendInput`, the documented Windows input API — or, where Micup offers a real API for it, through that API.
- **Reading** goes through Micup's gateway WebSocket, which is what keeps the key honest.

### What each action uses

| Action | Acts via | Reads state via |
| --- | --- | --- |
| Mute, Deafen, Camera, Performance mode | Micup's global shortcut (`SendInput`) | Gateway `VOICE_STATE_UPDATE` |
| Status | `PATCH /v1/users/@me/settings` | Gateway `USER_SETTINGS_UPDATE` |
| Voice Channel | `micup://` deep link plus the *switch voice channel* shortcut | Gateway `VOICE_STATE_UPDATE` |
| Micup Volume | Windows audio session APIs | The same APIs, read back |

### Why not server mute

`PATCH /v1/guilds/{id}/members/@me` has mute and deafen fields, and they were measured: the change lands in about 270 ms. They were still rejected, because they are a *moderator* mute, not yours. They need `MUTE_MEMBERS` in that server, they do nothing in a direct call, and when the server mute is lifted the client mutes itself again roughly a second later. The result mutes but never unmutes, which is useless for a toggle.

### Why audio devices are switched in Windows, not only in Micup

Changing the input or output device **only inside Micup**, the way Discord's plugin does, turned out to be impossible from outside the app. Micup has no local RPC, no API for it, and no global shortcut for it; the synced-preferences payload carries no audio-device fields; and `AppStorage['VoiceSettings']` is only read when the app starts. So the Micup Volume action works on the Windows side of the boundary, on Micup's own mixer session, which leaves your system volume alone.

### Signing in

Micup's desktop/browser handoff is used: the plugin asks Micup to start a login, opens your browser at the resulting URL, and polls until you approve it. Your password is typed into Micup's own page in your own browser; the plugin only ever receives the session token Micup hands back, and stores it in the host app's global settings.

## Limitations

- **Undocumented interface.** `IQuietHoursSettings` is internal to Windows. A future Windows update could change or remove it; the plugin would then show the alert icon instead of toggling.
- **Automatic rules.** The plugin reads and writes the *user-selected* profile. Do Not Disturb activated automatically by Windows (scheduled hours, gaming, full-screen apps, display duplication) may not be reflected on the key.
- **Restricted PowerShell.** Machines that block PowerShell or enforce Constrained Language Mode prevent `Add-Type`, so the worker cannot start.
- **Windows only.** The manifest declares Windows 10+ only.
- **Micup keys depend on global shortcuts.** If the shortcut is not enabled as a global keybind in Micup, or does not match what the key sends, the key does nothing. The plugin cannot detect this, because `SendInput` reports only that the keystroke was delivered to Windows.
- **Micup state needs a connected account.** Without one, a Micup key still acts but can only flip its own image.
- **Audio devices cannot be switched inside Micup alone**, for the reasons above.

## Security and privacy

- **No telemetry and no data collection.** The only network traffic is to the Micup instance you configure, for the actions above.
- **No administrator rights**; everything runs as the signed-in user.
- **Your password is never seen by the plugin.** Signing in happens in your own browser on Micup's own page. The plugin receives only a session token, keeps it in the host app's global settings, and uses it to read your state and change your status. Revoke it from Micup's session list, or press **Sign out**.
- **The only process started is `powershell.exe`**, running worker scripts that are embedded in the plugin bundle. The Do Not Disturb and keystroke workers are passed via `-EncodedCommand`, so nothing is written to disk. The audio worker is too large for a command line, so it is written to a fresh temporary directory, run from there, and deleted when the plugin exits. No downloaded code is ever executed.
- **System changes are limited to** selecting the Do Not Disturb profile, setting the volume of Micup's own mixer session, and sending keystrokes — each exactly as the corresponding UI would.
