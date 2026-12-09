# New Custom Music Client Side Player

New Custom Music Client Side Player is a client-side Fabric mod for playing, organizing, and controlling music exposed by Minecraft resource packs. It provides a visual single-track browser, persistent playlists, client-side commands, configurable playback feedback, and convenient key bindings.

> [!NOTE]
> The stable guides cover **1.6.1** for **Minecraft 26.4**. For Minecraft 26.3, use **1.5.2**.
>
> For **Minecraft 26.1.2**, download [1.3.5-beta1 on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player/version/B0JVHWSN).

> [!WARNING]
> **Alpha preview — 1.6.2-snapshot1**
>
> Back up your mod configuration folder before testing the [snapshot features](#162-snapshot1-preview).

> [!IMPORTANT]
> Back up the entire `config/newcustommusicclientsideplayer/` folder before upgrading. Upgrading from older versions can migrate playlists and custom names to newer formats; keep your pre-upgrade backup if you need to return to an older version.

## Quick start

1. Install Fabric Loader, Fabric API, and the version of this mod made for your Minecraft version.
2. Put the mod JAR in your Minecraft `mods` folder.
3. Enable a music resource pack. Use registered sound events or browse OGG files directly.
4. Enter a world and press **Z** to open the mod menu.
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

## 1.6.1

Version 1.6.1 brings the 1.5.2 player to Minecraft 26.4.

Choose **Sound Events** or **Ogg Files** in [Track Source](Configuration-and-Data-Transfer#track-source). Browse and play individual OGG files, create playlists for either source, and keep separate custom names and playlists in each mode. Matching search text is green, and custom track names are yellow outside the matched text.

Choose **Now Playing Toast → ON++** to keep the current track title at the upper right of the pause menu as well as showing the temporary song-start toast. Long names in track and playlist lists are clipped at the row boundary; hover the visible name to read its full text, including search highlights and custom-name colors. See [Now Playing Toast](Configuration-and-Data-Transfer#now-playing-toast).

The mod also includes **Keep Playing in Game Menu**, which defaults to OFF. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#keep-playing-in-game-menu) and [Playlist Mode](Playlist-Mode#playback-between-worlds-and-servers) for continued sessions between worlds.

## 1.6.2-snapshot1 preview

Press **Z** on the title screen to play a single track or start a playlist. Playlists can advance and loop in menus. Enable **Keep Playing in Game Menu** to keep the current session when leaving a world.

**Use Mod Hotkeys in Menu** is off by default. Press **Left Shift + Z** on a screen to toggle it. Use the arrow keys for volume and tracks, **Y** to pause or resume, and **Left Shift + Y** to end the session. See [menu controls](Commands-and-Keybinds#menu-controls-in-162-snapshot1) and [menu playback](Playlist-Mode#menu-playback-in-162-snapshot1).

## Links

- [Download on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player)
- [Source code](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer)
- [Detailed development history](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/DEVELOPMENT_HISTORY.md)
- [Report a bug](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues)
- [MIT License](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/LICENSE.txt)
