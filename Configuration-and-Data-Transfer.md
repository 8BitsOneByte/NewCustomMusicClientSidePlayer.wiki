# Configuration and Data Transfer

Open the mod menu with **Z**, choose **Mod Configs**, and adjust the settings for the installed version. Settings changed on this screen remain drafts until you choose **Apply**, and **Done** becomes available only when there are no pending changes.

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| Check for Updates | On | Checks Modrinth for a compatible newer release and marks the Modrinth button when one is found |
| Now Playing Toast | On | Shows the mod's custom now-playing toast when playback starts or advances |
| Playback Feedback | Chat | Chooses Chat, Overlay, or Off for textual playback feedback |
| Playback Volume | 100% | Controls the volume of playback managed by this mod |
| Keep Playing in Game Menu **(Alpha: 1.5.2-snapshot1)** | Off | Preserves the current music session when disconnecting from a world or server |

Update checking does not install updates automatically. The Modrinth button remains the place to review and download a release.

## Keep Playing in Game Menu (Alpha)

> [!WARNING]
> **Alpha — 1.5.2-snapshot1**
> This setting is under development and may change or be removed. See the [Alpha notice](Home) before testing.

To keep music playing while switching worlds or servers:

1. Enter a world, press **Z**, and open **Mod Configs**.
2. Turn **Keep Playing in Game Menu** ON and choose **Apply**.
3. Start a track or playlist, then disconnect from the world or server.

ON preserves the current session, including its playback position, manual-pause state, and playlist progress. OFF ends the session when you disconnect. Existing configurations receive OFF for this setting.

Automatic playlist advancement waits while you are in the game menus and resumes after you enter a world or join a server. See [Playlist Mode](Playlist-Mode#playback-between-worlds-and-servers-alpha) for what happens when the current track finishes.

## Unapplied changes

When the configuration draft differs from the applied settings, **Back** or Esc opens a warning instead of immediately losing the draft:

- the warning lists the settings that would be discarded and shows each applied value changing to its draft value;
- **Keep Editing** is the initially focused action and returns to the same draft;
- **Discard Changes** confirms the choice immediately and leaves without applying the draft;
- Esc cannot discard during the first three seconds on the warning screen;
- after the countdown finishes, pressing Esc discards the draft directly instead of returning to the editor.

Leaving a clean configuration screen does not show this warning.

## Playback Volume

The **Playback Volume** setting accepts whole percentages from 0% to 100%:

- the Up and Down Arrow shortcuts continue to change volume by 5 percentage points;
- shortcut changes clamp at 0% and 100%; for example, increasing 98% changes it to 100%, and only the next increase reports that maximum volume has already been reached;
- playback shortcuts are applied only during normal gameplay, not while a Minecraft screen is open.

Changing the setting on the configuration screen edits the draft. Choose **Apply** to save it and update active playback. Shortcut changes update and save the applied configuration directly.

## Configuration transfer

Use **Import** and **Export** in Mod Configurations to move settings between installations.

- Export writes the current on-screen draft, including playback volume, to a mod-generated `.txt` file.
- Import reads compatible fields into the draft; choose **Apply** to save and activate them.
- Missing known fields keep the current draft value without a warning.
- Unknown fields are ignored for forward compatibility.
- Known fields with invalid types or unsupported values are skipped and shown on a warning screen.
- Skipped known fields use a reliable setting label from the active Minecraft language where one is available.
- If the file is unreadable, malformed, belongs to another mod, or contains no compatible settings, nothing is changed.

When a warning is shown, importing compatible settings leaves every skipped setting at its current value.

## Playlist transfer

Playlist import and export controls are on the Playlist Mode screen.

- Export includes playlist names, order, tracks, and modification metadata.
- Import validates the entire transfer document before changing local data.
- Recoverable problems are grouped on a warning screen before import.
- Name collisions can be resolved by automatically renaming imported playlists.
- Malformed track entries can be skipped while compatible tracks and playlists continue to import.
- An unrecoverable file error or a file with no importable playlist stops without replacing local data.

The success toast reports the number of playlists imported. Importing a transfer file adds compatible content; it is not a command to erase every existing local playlist.

## Track-name transfer

Track-name import and export controls are on the [Single Track Mode](SingleTrack-Mode#import-and-export-track-names) screen.

- Export writes the custom names associated with full sound event IDs.
- Import validates the transfer file before changing local names.
- An unreadable, empty, malformed, or wrong-mod file stops without changing local data.
- Invalid or duplicate IDs, invalid names, same-namespace name conflicts, and replacements of local custom names are shown before compatible mappings are imported.
- A mapping is not rejected merely because its sound event is absent from the currently enabled resource packs.
- If imported mappings cannot be saved, existing stored and in-memory names remain unchanged.

A successful import reports the number of names actually changed.

## File-dialog requirement

Configuration, playlist, and track-name transfers use the operating system's native file picker.

> [!IMPORTANT]
> Disable Minecraft fullscreen mode before using Import or Export. The buttons are disabled in fullscreen and explain the requirement when hovered.

Canceling the operating-system dialog makes no changes. A failed export reports the target path when available.

## Local data files

The mod stores its data below:

```text
<Minecraft game directory>/config/newcustommusicclientsideplayer/
```

The current release uses:

| File | Purpose |
| --- | --- |
| `config.json` | Mod settings, including playback volume |
| `playlists.json` | Saved playlists, track order, and modification time |
| `track_names.json` | Local custom names keyed by full sound event ID |
| `playback_volume.json.migrated` | Optional retired copy of the legacy volume file after a successful migration |

The older `playback_volume.json` file is no longer the normal storage location. It may remain temporarily when migration cannot be completed safely.

Transfer `.txt` files are portable exports chosen by the user. They are not the same as the mod's live JSON files, so use the in-game import controls instead of selecting a live storage file.

Before manually editing or replacing live JSON data, close Minecraft and keep a backup. The mod may keep data in memory and write it again later.

## Upgrading from earlier versions

Version 1.4.4 silently moves legacy playback-volume data into `config.json`:

1. If `config.json` lacks `playbackVolumePercent`, a valid value is read from `playback_volume.json`.
2. The value is clamped to 0–100 and written into the main configuration.
3. After a successful configuration migration, the legacy file is renamed to `playback_volume.json.migrated` when possible.
4. If neither file contains a usable value, the default is 100%.

An existing valid `playbackVolumePercent` in `config.json` remains authoritative. The legacy file is used as the source only when the main configuration lacks that field.

Migration is silent and best-effort. If rewriting or renaming fails, successfully loaded settings remain usable in memory, the legacy source is not intentionally discarded, and migration can be attempted again on a later launch.

The loader also fills missing known fields in an otherwise valid `config.json` with their current defaults. Valid existing fields and unknown future fields are preserved.
