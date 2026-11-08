# New Custom Music Client Side Player

New Custom Music Client Side Player is a client-side Fabric mod for playing, organizing, and controlling music exposed by Minecraft resource packs. It provides a visual single-track browser, persistent playlists, client-side commands, configurable playback feedback, and convenient key bindings.

> [!NOTE]
> Unless marked Beta, this Wiki documents stable **1.5.1** for **Minecraft 26.3**. Beta sections cover the published [**1.5.2-beta1** release](https://modrinth.com/mod/new-custom-music-client-side-player/version/1Vg36may).

> [!WARNING]
> **Beta features — 1.5.2-beta1**
> Features marked as Beta are still under development and may change or be removed. Back up the entire `config/newcustommusicclientsideplayer/` folder before testing. Upgrading from older versions can migrate playlists and custom names to newer formats; keep your pre-upgrade backup if you need to return to an older version.

## Quick start

1. Install Fabric Loader, Fabric API, and the version of this mod made for your Minecraft version.
2. Put the mod JAR in your Minecraft `mods` folder.
3. Enable a music resource pack. Stable 1.5.1 uses registered sound events; beta1 can also browse OGG files directly.
4. Enter a world and press **Z** to open the mod menu.
5. Choose **SingleTrack Mode** to browse sounds, or **Playlist Mode** to organize several sounds.

All default keys can be changed under **Options → Controls → Key Binds → New Custom Music Client Side Player**.

## What you can do

- Browse sound events by namespace and search by ID or display name.
- Rename tracks locally, restore their default names, and transfer custom names between installations without modifying the resource pack.
- Create, rename, reorder, import, export, and play playlists.
- Choose looping, shuffle, start position, and single-track pitch.
- Pause, resume, stop, skip, and adjust playback volume with commands or keys.
- Configure playback volume, update checks, now-playing toasts, and chat or overlay feedback.

## Documentation

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, first launch, and the main menu |
| [Single Track Mode](SingleTrack-Mode) | Browsing, renaming, and playing one track; Beta source selection |
| [Playlist Mode](Playlist-Mode) | Creating, editing, transferring, and playing playlists |
| [Commands and Keybinds](Commands-and-Keybinds) | Every public command and default key |
| [Configuration and Data Transfer](Configuration-and-Data-Transfer) | Settings, files, import/export, and migration behavior |
| [Resource Pack Guide](Resource-Pack-Guide) | Sound events, direct OGG files, namespaces, and pack examples |
| [Troubleshooting](Troubleshooting) | Common playback, resource-pack, and file-dialog problems |

## 1.5.2-beta1 preview

The Beta lets you choose **Sound Events** or **Ogg Files** in [Track Source](Configuration-and-Data-Transfer#track-source-beta). Browse and play individual OGG files, create playlists for either source, and keep separate custom names and playlists in each mode. Matching search text is green, and custom track names are yellow outside the matched text.

Choose **Now Playing Toast → ON++** to keep the current track title at the upper right of the pause menu as well as showing the temporary song-start toast. Long names in track and playlist lists are clipped at the row boundary; hover the visible name to read its full text, including search highlights and custom-name colors. See [Now Playing Toast](Configuration-and-Data-Transfer#now-playing-toast-beta).

The Beta also includes **Keep Playing in Game Menu**, which defaults to OFF. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#keep-playing-in-game-menu-beta) and [Playlist Mode](Playlist-Mode#playback-between-worlds-and-servers-beta) for continued sessions between worlds.

When testing, report problems with now-playing toasts, long names, tooltips, or playlist controls, especially at different GUI scales or with custom fonts and resource packs. Include screenshots, your GUI scale and language, and steps to reproduce. For playback or migration problems, include logs and your mod/resource-pack list; see [Reporting a bug](Troubleshooting#reporting-a-bug).

## Links

- [Download on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player)
- [Source code](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer)
- [Detailed development history](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/DEVELOPMENT_HISTORY.md)
- [Report a bug](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues)
- [MIT License](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/LICENSE.txt)
