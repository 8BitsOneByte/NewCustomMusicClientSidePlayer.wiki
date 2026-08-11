# Getting Started

This guide covers the latest stable release, **1.4.3**, for **Minecraft 26.2**. The mod runs entirely on the client; a server does not need to install it.

## Requirements

- Minecraft 26.2
- Fabric Loader 0.19.3 or newer
- Fabric API for Minecraft 26.2
- New Custom Music Client Side Player 1.4.3
- A resource pack that exposes music through valid Minecraft sound events

Use matching versions from the [Modrinth versions page](https://modrinth.com/mod/new-custom-music-client-side-player/versions). A file for a different Minecraft version may not load.

## Installation

1. Install the Fabric Loader profile for Minecraft 26.2.
2. Place Fabric API and this mod in the profile's `mods` folder.
3. Start Minecraft with that Fabric profile.
4. Open **Options → Resource Packs** and enable the music resource pack you want to use.
5. Enter a world. Playback requires an active client world and player.

If your pack does not appear in the player, see [Resource Pack Guide](Resource-Pack-Guide) and [Troubleshooting](Troubleshooting).

## Key bindings

Open **Options → Controls → Key Binds** and find the **New Custom Music Client Side Player** category. Every binding can be reassigned.

The default key for the mod menu is **Z**. The arrow keys control volume and playlist navigation, and **Y** pauses or resumes playback. See [Commands and Keybinds](Commands-and-Keybinds#default-key-bindings) for the complete table.

<img width="854" height="480" alt="The mod key bindings in Minecraft's Controls menu" src="https://github.com/user-attachments/assets/b6aae9e6-74b4-48da-9582-8febefd695b8" />

*Screenshot from an earlier version. Labels and layout may differ slightly in newer releases.*

## The mod menu

Press **Z** to open the main menu. The current menu provides:

- **SingleTrack Mode** — browse and play one sound event;
- **Playlist Mode** — create, edit, and play persistent playlists;
- links to Modrinth, the source code, and the issue tracker;
- **Mod Configs** — update checks, playback-feedback settings, and, in 1.4.4-beta2, playback volume;
- **Tips & Tricks** — short in-game usage reminders.

If update checking is enabled and a newer compatible version is available, the Modrinth button displays an update indicator and version information.

<img width="854" height="480" alt="New Custom Music Client Side Player main menu" src="https://github.com/user-attachments/assets/cde687bf-e5f5-4a90-ae2a-1296aa3e78fc" />

*Screenshot from an earlier version. The current main menu contains additional links, configuration controls, and update information.*

## Choose a playback mode

- Use [Single Track Mode](SingleTrack-Mode) when you want to search the currently loaded sound events and play one immediately.
- Use [Playlist Mode](Playlist-Mode) when you want an ordered collection that persists between game sessions.

Starting a new single-track or playlist session replaces the mod's current playback session. Resource-pack reloads, leaving the server or world, and closing the client also stop mod-managed playback.

> [!WARNING]
> **1.4.4-beta2**
> This Beta adds track-name transfer tools, a Restore Default Name button, playback-volume configuration, and a warning before configuration drafts are discarded. These features may be unstable, change significantly, or be removed. See the Beta sections on the relevant Wiki pages.
