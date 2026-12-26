# New Custom Music Client Side Player

New Custom Music Client Side Player is a client-side Fabric mod for playing, organizing, and controlling music exposed by Minecraft resource packs. It provides a visual single-track browser, persistent playlists, client-side commands, configurable playback feedback, and convenient key bindings.

> [!NOTE]
> These guides cover **1.6.2** for **Minecraft 26.4.x**, tested on **26.4** and **26.4.1**. For Minecraft 26.3, use **1.5.2**.
>
> For **Minecraft 26.1.2**, download [1.3.5-beta1 on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player/version/B0JVHWSN).

> [!IMPORTANT]
> Back up the entire `config/newcustommusicclientsideplayer/` folder before upgrading. Upgrading from older versions can migrate playlists and custom names to newer formats; keep your pre-upgrade backup if you need to return to an older version.

## Quick start

1. Install Fabric Loader, Fabric API, and the version of this mod made for your Minecraft version.
2. Put the mod JAR in your Minecraft `mods` folder.
3. Try the built-in music or enable your own [resource pack](Resource-Pack-Guide).
4. Press **Z** on the title screen or during gameplay to open the mod menu.
5. Choose **SingleTrack Mode** to browse sounds, or **Playlist Mode** to organize several sounds.

All default keys can be changed under **Options → Controls → Key Binds → New Custom Music Client Side Player**.

## What you can do

- Browse sound events or individual OGG files by namespace and search by ID or display name.
- Rename tracks locally, restore their default names, and transfer custom names between installations without modifying the resource pack.
- Create, rename, reorder, import, export, and play playlists.
- Choose looping, shuffle, start position, and single-track pitch.
- Pause, resume, stop, skip, and adjust playback volume with commands or keys.
- Configure playback volume, update checks, now-playing toasts, and chat or overlay feedback.

## Documentation

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, first launch, and the main menu |
| [Single Track Mode](SingleTrack-Mode) | Browsing, renaming, and playing one track; source selection |
| [Playlist Mode](Playlist-Mode) | Creating, editing, transferring, and playing playlists |
| [Commands and Keybinds](Commands-and-Keybinds) | Every public command and default key |
| [Configuration and Data Transfer](Configuration-and-Data-Transfer) | Settings, files, import/export, and migration behavior |
| [Resource Pack Guide](Resource-Pack-Guide) | Sound events, direct OGG files, namespaces, and pack examples |
| [Troubleshooting](Troubleshooting) | Common playback, resource-pack, and file-dialog problems |

## Playing music in 1.6.2

Press **Z** on the title screen to play a track or start a playlist. You can use vanilla music or an enabled resource pack. Choose [Track Source](Configuration-and-Data-Transfer#track-source) to switch between individual OGG files and sound events.

Both menu settings are off by default. You can turn on either one independently.

- **[Keep Playing in Game Menu](Configuration-and-Data-Transfer#keep-playing-in-game-menu)** keeps your music playing when you leave a world or server. Playlists continue to the next track in the menu.
- **[Use Mod Hotkeys in Menu](Commands-and-Keybinds#menu-controls)** lets you adjust volume, skip tracks, pause or stop playback while a screen is open. Press **Left Shift + Z** to toggle it.

You can [edit a playlist while it plays](Playlist-Mode#editing-while-music-is-playing). The current queue keeps its original order. Start the saved playlist again to hear your changes.

## Links

- [Download on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player)
- [Source code](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer)
- [Detailed development history](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/DEVELOPMENT_HISTORY.md)
- [Report a bug](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues)
- [MIT License](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/LICENSE.txt)
