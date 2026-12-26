# Getting Started

This guide covers **1.6.2** for **Minecraft 26.4.x**. Only the player needs to install the mod.

## Requirements

- Minecraft 26.4.x (tested on 26.4 and 26.4.1)
- Java 25 or newer
- Fabric Loader 0.20.1 or newer
- Fabric API for your Minecraft version
- New Custom Music Client Side Player 1.6.2

You can try the player with vanilla music. To add your own music, enable a [resource pack](Resource-Pack-Guide).

Use matching versions from the [Modrinth versions page](https://modrinth.com/mod/new-custom-music-client-side-player/versions). A file for a different Minecraft version may not load.

## Installation

1. Install the Fabric Loader profile for your Minecraft version.
2. Place Fabric API and the 1.6.2 JAR in that profile's `mods` folder. Move any older copy of the player out of the folder.
3. Start Minecraft with that Fabric profile.
4. If you have a music pack, enable it under **Options → Resource Packs**.
5. Press **Z** on the title screen. Choose **SingleTrack Mode**, select the **minecraft** namespace and search for a track such as `floating_trees` in **Ogg Files** mode.
6. Select the track, choose **Play Selected Track**, then choose **Start Playing**.

If your pack does not appear in the player, see [Resource Pack Guide](Resource-Pack-Guide) and [Troubleshooting](Troubleshooting).

## Key bindings

Open **Options → Controls → Key Binds** and find the **New Custom Music Client Side Player** category. Every binding can be reassigned.

Press **Z** on the title screen or during gameplay. To control playback with a screen open, press **Left Shift + Z** once to enable [menu controls](Commands-and-Keybinds#menu-controls). Try **Y** to pause and resume, or **Left Shift + Y** to stop.

![All eight default mod shortcuts in Minecraft's Key Binds menu](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/02-key-bindings.png)

## The mod menu

Press **Z** to open the main menu. The current menu provides:

- **SingleTrack Mode** — browse and play one track;
- **Playlist Mode** — create, edit, and play persistent playlists;
- links to Modrinth, the source code, and the issue tracker;
- **Mod Configs** — playback volume, update checks, and playback-feedback settings;
- **Tips & Tricks** — short in-game usage reminders.

![The 1.6.2 main menu with SingleTrack Mode, Playlist Mode, Mod Configs and Tips & Tricks](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/01-main-menu.png)

If update checking is enabled and a newer compatible version is available, the Modrinth button displays an update indicator and version information.

When upgrading from an earlier version, existing playback-volume settings are migrated automatically. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#upgrading-from-earlier-versions) for details.

## Choose a playback mode

- Use [Single Track Mode](SingleTrack-Mode) to find and play one track immediately.
- Use [Playlist Mode](Playlist-Mode) when you want an ordered collection that persists between game sessions.

Starting a new single-track or playlist session replaces the mod's current playback session. Resource-pack reloads and closing the client stop mod-managed playback.

In **Mod Configs**, choose **Track Source**, select **Sound Events** or **Ogg Files**, and choose **Apply** before opening a browser. A fresh installation starts in Ogg Files mode; an existing installation keeps Sound Events until you change it.

The source indicator at the upper left shows which mode a browser is using. Each browser keeps the source it had when opened. After changing the setting, return to the main mod menu and reopen the browser to use the new source.

To continue an existing session after disconnecting, enable [Keep Playing in Game Menu](Configuration-and-Data-Transfer#keep-playing-in-game-menu).
