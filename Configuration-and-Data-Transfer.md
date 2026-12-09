# Configuration and Data Transfer

Open the mod menu with **Z**, choose **Mod Configs**, and adjust the settings for the installed version. Settings changed on this screen remain drafts until you choose **Apply**, and **Done** becomes available only when there are no pending changes.

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| Check for Updates | On | Checks Modrinth for a compatible newer release and marks the Modrinth button when one is found |
| Now Playing Toast | On | Shows a temporary song-start toast; also offers ON++ for a persistent pause-menu title |
| Playback Feedback | Chat | Chooses Chat, Overlay, or Off for textual playback feedback |
| Playback Volume | 100% | Controls the volume of playback managed by this mod |
| Keep Playing in Game Menu | Off | Preserves the current music session when disconnecting from a world or server |
| Track Source | Ogg Files on a new installation; Sound Events for existing data | Chooses which tracks and playlists newly opened screens and later commands use |

Update checking does not install updates automatically. The Modrinth button remains the place to review and download a release.

## Now Playing Toast

Open **Mod Configs**, cycle **Now Playing Toast** to the desired mode, and choose **Apply**:

| Mode | What you see |
| --- | --- |
| **ON** | A temporary music toast when a track starts, including the next playlist track |
| **ON++** | The temporary song-start toast, plus the current track title at the upper right of the pause menu |
| **OFF** | No mod music toast or persistent pause-menu title |

The pause-menu title appears immediately when you open the pause menu and stays while there is a current track. It updates when the track changes and disappears when playback stops or the current track ends without a replacement.

Opening Minecraft's pause menu lets the current mod track continue. Pausing playback with **Y** or `/pause` hides the music hints instead. Resuming restores the pause-menu title in ON++ mode without starting another song-start toast. A playlist waiting to start its next track has no current title to display.

**Playback Feedback** controls chat and overlay text separately. Turning the toast OFF does not turn that feedback off. The saved choice from an older On/Off toast toggle is retained as ON or OFF when upgrading, and older configuration exports use the same conversion.

## Track Source

Choose **Sound Events** or **Ogg Files** and press **Apply** before opening SingleTrack Mode or Playlist Mode.

- **Sound Events** selects a registered event, which may choose among several sound files.
- **Ogg Files** selects an individual OGG file from the enabled resources, even if no event refers to it.

New installations default to Ogg Files. Existing settings and older mod data retain Sound Events until you choose otherwise. A valid source choice already saved in your settings is retained.

The upper-left indicator shows the source captured by each browser. Changing the setting does not change an already-open browser, a saved playlist's source, or the running session. Return to the main mod menu and reopen the browser after changing sources.

Playlists and custom names are separate for each source. A list or name may appear to be missing if you are browsing the other source. Switch back to view it; the preference does not convert or delete it.

For an immediate command-based change, use [Track source commands](Commands-and-Keybinds#track-source-commands).

## Keep Playing in Game Menu

To keep music playing while switching worlds or servers:

1. Enter a world, press **Z**, and open **Mod Configs**.
2. Turn **Keep Playing in Game Menu** ON and choose **Apply**.
3. Start a track or playlist, then disconnect from the world or server.

ON preserves the current session, including its playback position, manual-pause state, and playlist progress. OFF ends the session when you disconnect. Existing configurations receive OFF for this setting.

In stable 1.6.1, automatic playlist advancement waits while you are in the game menus and resumes after you enter a world or join a server. See [Playlist Mode](Playlist-Mode#playback-between-worlds-and-servers) for what happens when the current track finishes.

### Menu playback and hotkeys in 1.6.2-snapshot1

Press **Z** on the title screen to start playback. **Keep Playing in Game Menu** determines whether the session survives leaving a world. A retained playlist advances to its next track while you are still in the menu.

**Use Mod Hotkeys in Menu** defaults to OFF. Change it in **Mod Configs** and choose **Apply**, or press **Left Shift + Z** on an open screen to change it immediately. If you discard later edits, the configuration returns to the latest applied values, including changes made by shortcut. See [menu controls](Commands-and-Keybinds#menu-controls-in-162-snapshot1).

## Unapplied changes

When the configuration draft differs from the applied settings, **Back** or Esc opens a warning instead of immediately losing the draft:

- the warning lists the settings that would be discarded and shows each applied value changing to its draft value;
- **Keep Editing** is the initially focused action and returns to the same draft;
- **Discard Changes** confirms the choice immediately and leaves without applying the draft;
- Esc cannot discard during the first three seconds on the warning screen;
- after the countdown finishes, pressing Esc discards the draft directly instead of returning to the editor.

Leaving a clean configuration screen does not show this warning. After a successful Apply, later edits are compared with that latest applied state. Discarding them keeps the settings you last applied; imported settings and Reset to Defaults also remain drafts until applied.

## Playback Volume

The **Playback Volume** setting accepts whole percentages from 0% to 100%:

- the Up and Down Arrow shortcuts continue to change volume by 5 percentage points;
- shortcut changes clamp at 0% and 100%; for example, increasing 98% changes it to 100%, and only the next increase reports that maximum volume has already been reached;
- playback shortcuts are applied only during normal gameplay, not while a Minecraft screen is open.

Changing the setting on the configuration screen edits the draft. Choose **Apply** to save it and update active playback. Shortcut changes update and save the applied configuration directly.

### Minecraft volume controls

Mod playback uses Minecraft's **Master Volume** together with the mod's **Playback Volume**. The MUSIC slider controls vanilla music rather than this mod's tracks, and keeps the value you set.

Vanilla music waits while a mod session is active, including manual pause or a retained playlist waiting for world entry. Stopping or completing the mod session lets normal vanilla music scheduling continue.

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

- Export includes playlist names, order, tracks, and modification metadata. Exports both source groups regardless of the visible mode.
- Import validates the entire transfer document before changing local data.
- Recoverable problems are grouped on a warning screen before import.
- Name collisions can be resolved by automatically renaming imported playlists. Names are compared only within the same source, using exact letter case; `Chill` and `chill` remain different names.
- Malformed track entries can be skipped while compatible tracks and playlists continue to import.
- An unrecoverable file error or a file with no importable playlist stops without replacing local data.

Warning details appear under **Ogg Files** and **Sound Events** headings. A source with no warnings has no empty heading. Both groups' compatible lists are included when you confirm; the other source's lists become visible after switching sources and reopening Playlist Mode.

The success toast reports the number of playlists imported. Importing a transfer file adds compatible content; it is not a command to erase every existing local playlist.

## Track-name transfer

Track-name import and export controls are on the [Single Track Mode](SingleTrack-Mode#import-and-export-track-names) screen.

- Export writes custom names associated with full resource IDs. Exports both source groups, regardless of the current SingleTrack Mode source.
- Import validates the transfer file before changing local names.
- An unreadable, empty, malformed, or wrong-mod file stops without changing local data.
- Invalid or duplicate IDs, invalid names, same-namespace name conflicts, and replacements of local custom names are shown before compatible mappings are imported.
- A mapping is not rejected merely because its resource is absent from the currently enabled packs.
- If imported mappings cannot be saved, existing stored and in-memory names remain unchanged.

Matching names in different sources do not conflict or overwrite each other. Warning details are grouped by source. Compatible names from both groups are imported together after confirmation; unknown imported source groups are skipped and listed in the preview.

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

The data files are:

| File | Purpose |
| --- | --- |
| `config.json` | Mod settings, including playback volume |
| `playlists.json` | Saved playlists, track order, and modification time; grouped by source |
| `track_names.json` | Local custom names keyed by full resource ID; grouped by source |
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

### 1.5.2 playlists and custom names

Before upgrading, close Minecraft and copy the entire mod configuration folder somewhere safe.

Version 1.5.2 reads older playlist and custom-name data and migrates it automatically. Old unversioned lists and names stay in Sound Events; version 2 playlists keep their recorded source. The migration preserves a copy of the original file:

| Original data | Migration archive |
| --- | --- |
| Legacy version 1 playlists | `playlists.json.migrated` |
| Version 2 playlists | `playlists.json.v2.migrated` |
| Legacy custom names | `track_names.json.migrated` |

Version 1.5.2 saves and exports playlists in format version 3 and custom names in format version 2. It can import older compatible exports, placing legacy event-only data in Sound Events. Older mod versions may reject the newer exports or live files; keep the backup made before upgrading if you plan to return to an older version.

If a migration or save reports an error, retain the original data and archives and follow [I cannot save or import my data](Troubleshooting#i-cannot-save-or-import-my-data). Do not delete a migration archive to force a retry.
