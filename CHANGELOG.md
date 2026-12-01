# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions match the plugin manifest (`major.minor.patch.build`).

## [1.1.0.0] - 2026-12-01

### Added

- Seven **Micup** actions: mute, deafen, status, voice channel, camera, Micup volume and performance mode. Each reads the live state from Micup's gateway, so the key shows what is really happening rather than guessing.
- Customisable key titles: placeholders such as `{state}`, `{device}` and `{volume}` are filled in on the key.
- Property inspector for the Micup actions: sign in to Micup through your own browser, pick a server and voice channel, and set the shortcut each key sends.

### Changed

- The plugin is now called **Deck Controls**, because it is no longer only Windows shortcuts. The plugin UUID is unchanged, so existing installs update in place.
- The Micup action UUIDs sit under this plugin (`com.mcristoni.windows-shortcuts.*`). Keys configured with the earlier standalone Micup plugin have to be added again.

## [1.0.1.0] - 2026-12-01

### Changed

- StreamDock-based apps (Fifine Control Deck, Mirabox StreamDock) now get a proper installer package, `com.mcristoni.windows-shortcuts.sdPlugin`, which the app opens directly. It replaces the `.sdPlugin.zip` that had to be extracted into the plugins folder by hand.

## [1.0.0.0] - 2026-09-16

### Added

- **Do Not Disturb Toggle** action for Windows 11: toggles Do Not Disturb with one press and shows the real state on the key.
- Key stays in sync with changes made in the Notification Center or Settings app (polled every 2 seconds).
- Alert icon on the key when Windows rejects the change.
- Support for Elgato Stream Deck 7.1+ and StreamDock-based apps such as Fifine Control Deck.

[1.1.0.0]: https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/tag/v1.1.0.0
[1.0.1.0]: https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/tag/v1.0.1.0
[1.0.0.0]: https://github.com/MCristoni/windows-shortcuts-streamdeck/releases/tag/v1.0.0.0
