# Getting Started

This guide covers stable **1.5.1** and the marked Alpha features in **1.5.2-snapshot2**, for **Minecraft 26.3**. The mod runs entirely on the client; a server does not need to install it.

## Requirements

- Minecraft 26.3
- Java 25 or newer
- Fabric Loader 0.19.5 or newer
- Fabric API for Minecraft 26.3
- New Custom Music Client Side Player 1.5.1, or 1.5.2-snapshot2 for the Alpha features
- A resource pack with registered sound events, or OGG files for snapshot2's **Ogg Files** mode

Use matching versions from the [Modrinth versions page](https://modrinth.com/mod/new-custom-music-client-side-player/versions). A file for a different Minecraft version may not load.

## Installation

1. Install the Fabric Loader profile for Minecraft 26.3.
2. Place Fabric API and this mod in the profile's `mods` folder.
3. Start Minecraft with that Fabric profile.
4. Open **Options → Resource Packs** and enable the music resource pack you want to use.
5. Enter a world to start a music session.

If your pack does not appear in the player, see [Resource Pack Guide](Resource-Pack-Guide) and [Troubleshooting](Troubleshooting).

## Key bindings

Open **Options → Controls → Key Binds** and find the **New Custom Music Client Side Player** category. Every binding can be reassigned.

The default key for the mod menu is **Z**. The arrow keys control volume and playlist navigation, and **Y** pauses or resumes playback. See [Commands and Keybinds](Commands-and-Keybinds#default-key-bindings) for the complete table.

<img width="854" height="480" alt="The mod key bindings in Minecraft's Controls menu" src="https://github.com/user-attachments/assets/b6aae9e6-74b4-48da-9582-8febefd695b8" />

*Screenshot from an earlier version. Labels and layout may differ slightly in newer releases.*

## The mod menu

Press **Z** to open the main menu. The current menu provides:

- **SingleTrack Mode** — browse and play one track;
- **Playlist Mode** — create, edit, and play persistent playlists;
- links to Modrinth, the source code, and the issue tracker;
- **Mod Configs** — playback volume, update checks, and playback-feedback settings;
- **Tips & Tricks** — short in-game usage reminders.

If update checking is enabled and a newer compatible version is available, the Modrinth button displays an update indicator and version information.

When upgrading from an earlier version, existing playback-volume settings are migrated automatically. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#upgrading-from-earlier-versions) for details.

<img width="854" height="480" alt="New Custom Music Client Side Player main menu" src="https://github.com/user-attachments/assets/cde687bf-e5f5-4a90-ae2a-1296aa3e78fc" />

*Screenshot from an earlier version. The current main menu contains additional links, configuration controls, and update information.*

## Choose a playback mode

- Use [Single Track Mode](SingleTrack-Mode) to find and play one track immediately.
- Use [Playlist Mode](Playlist-Mode) when you want an ordered collection that persists between game sessions.

Starting a new single-track or playlist session replaces the mod's current playback session. Resource-pack reloads and closing the client stop mod-managed playback.

> [!WARNING]
> **Alpha — 1.5.2-snapshot2**
> Back up your mod data before testing; see the [Alpha notice](Home). In **Mod Configs**, choose **Track Source**, select **Sound Events** or **Ogg Files**, and choose **Apply** before opening a browser. A fresh installation starts in Ogg Files mode; an existing installation keeps Sound Events until you change it.

The source indicator at the upper left shows which mode a snapshot2 browser is using. Each browser keeps the source it had when opened. After changing the setting, return to the main mod menu and reopen the browser to use the new source.

To continue an existing session after disconnecting, enable [Keep Playing in Game Menu](Configuration-and-Data-Transfer#keep-playing-in-game-menu-alpha).
