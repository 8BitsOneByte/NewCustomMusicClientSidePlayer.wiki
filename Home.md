# New Custom Music Client Side Player

New Custom Music Client Side Player is a client-side Fabric mod for playing, organizing, and controlling music exposed by Minecraft resource packs. It provides a visual single-track browser, persistent playlists, client-side commands, configurable playback feedback, and convenient key bindings.

> [!NOTE]
> This Wiki documents the latest stable release, **1.4.4**, for **Minecraft 26.2**.

## Quick start

1. Install Fabric Loader, Fabric API, and the version of this mod made for your Minecraft version.
2. Put the mod JAR in your Minecraft `mods` folder.
3. Enable a resource pack containing valid sound events.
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
| [Single Track Mode](SingleTrack-Mode) | Browsing, renaming, and playing one sound event |
| [Playlist Mode](Playlist-Mode) | Creating, editing, transferring, and playing playlists |
| [Commands and Keybinds](Commands-and-Keybinds) | Every public command and default key |
| [Configuration and Data Transfer](Configuration-and-Data-Transfer) | Settings, files, import/export, and migration behavior |
| [Resource Pack Guide](Resource-Pack-Guide) | Namespaces, sound event IDs, and a minimal pack example |
| [Troubleshooting](Troubleshooting) | Common playback, resource-pack, and file-dialog problems |

## What's new in 1.4.4

Version 1.4.4 adds:

- importing and exporting custom track names;
- restoring a selected track to the default name derived from its sound ID;
- playback-volume management in Mod Configurations;
- silent migration of the legacy playback-volume file into the main configuration;
- clearer, localized configuration-import warnings;
- a warning before unapplied configuration changes are discarded;
- case-sensitive playlist-name checks that agree across graphical screens, imports, and commands.

See [Single Track Mode](SingleTrack-Mode#import-and-export-track-names), [Playlist Mode](Playlist-Mode#playlist-names), and [Configuration and Data Transfer](Configuration-and-Data-Transfer) for details.

## Links

- [Download on Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player)
- [Source code](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer)
- [Detailed development history](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/DEVELOPMENT_HISTORY.md)
- [Report a bug](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues)
- [MIT License](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/blob/HEAD/LICENSE.txt)
