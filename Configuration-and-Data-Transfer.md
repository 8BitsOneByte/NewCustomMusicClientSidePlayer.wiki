# Configuration and Data Transfer

Open the mod menu with **Z**, choose **Mod Configs**, and adjust the settings for the installed version. Settings changed on this screen are drafts until you choose **Apply**, and **Done** becomes available only when there are no pending changes. In stable 1.4.3, **Back** or Esc discards a draft directly; 1.4.4-beta2 adds the warning described below.

## Stable 1.4.3 settings

| Setting | Default | Effect |
| --- | --- | --- |
| Check for Updates | On | Checks Modrinth for a compatible newer release and marks the Modrinth button when one is found |
| Now Playing Toast | On | Shows the mod's custom now-playing toast when playback starts or advances |
| Playback Feedback | Chat | Chooses Chat, Overlay, or Off for textual playback feedback |

Update checking does not install updates automatically. The Modrinth button remains the place to review and download a release.

## Configuration transfer

Use **Import** and **Export** in Mod Configurations to move settings between installations.

- Export writes the current on-screen draft to a mod-generated `.txt` file.
- Import reads compatible fields into the draft; choose **Apply** to save and activate them.
- Missing known fields keep the current draft value without a warning.
- Unknown fields are ignored for forward compatibility.
- Known fields with invalid types or unsupported values are skipped and shown on a warning screen.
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

## File-dialog requirement

Configuration, playlist, and 1.4.4-beta2 track-name transfers use the operating system's native file picker.

> [!IMPORTANT]
> Disable Minecraft fullscreen mode before using Import or Export. The buttons are disabled in fullscreen and explain the requirement when hovered.

Canceling the operating-system dialog makes no changes. A failed export reports the target path when available.

## Local data files

The mod stores its data below:

```text
<Minecraft game directory>/config/newcustommusicclientsideplayer/
```

Stable 1.4.3 uses:

| File | Purpose |
| --- | --- |
| `config.json` | Update-check and playback-feedback settings |
| `playlists.json` | Saved playlists, track order, and modification time |
| `track_names.json` | Local custom names keyed by full sound event ID |
| `playback_volume.json` | Mod playback volume from 0 to 100 |

Transfer `.txt` files are portable exports chosen by the user. They are not the same as the mod's live JSON files, so use the in-game import controls instead of selecting a live storage file.

Before manually editing or replacing live JSON data, close Minecraft and keep a backup. The mod may keep data in memory and write it again later.

## 1.4.4-beta2

> [!WARNING]
> **Beta features — 1.4.4-beta2**
> These features are still under development. They may be unstable, change significantly, or be removed in a future release.

### Unapplied-changes warning

When the configuration draft differs from the applied settings, **Back** or Esc opens a warning instead of immediately losing the draft:

- the warning lists only the settings that would be discarded and shows each applied value changing to its draft value;
- **Keep Editing** is the initially focused action and returns to the same draft;
- **Discard Changes** confirms the choice immediately and leaves without applying the draft;
- Esc cannot discard during the first three seconds on the warning screen;
- after the countdown finishes, pressing Esc discards the draft directly instead of returning to the editor.

Leaving a clean configuration screen does not show this warning.

### Playback Volume setting

Mod Configurations adds **Playback Volume**, a Minecraft-style slider from 0% to 100%:

- the configuration screen can select every whole percentage point;
- the Up and Down Arrow shortcuts continue to change volume by 5 percentage points;
- shortcut changes clamp at 0% and 100%; for example, increasing 98% changes it to 100%, and only the next increase reports that maximum volume has already been reached;
- playback shortcuts are applied only during normal gameplay, not while a Minecraft screen is open.

The slider changes the draft. Choose **Apply** to save it. Shortcut changes update and save the applied configuration directly.

### Silent volume migration

On the first 1.4.4-beta2 launch, the mod silently moves the legacy playback-volume value into `config.json`:

1. If `config.json` lacks `playbackVolumePercent`, a valid value is read from `playback_volume.json`.
2. The value is clamped to 0–100 and written into the main configuration.
3. After a successful configuration migration, the legacy file is renamed to `playback_volume.json.migrated` when possible.
4. If neither file contains a usable value, the default is 100%.

No migration screen or toast is shown. Migration is best-effort: if rewriting or renaming fails, the successfully loaded in-memory settings remain usable and the mod does not intentionally discard the legacy source.

An existing valid `playbackVolumePercent` in `config.json` remains authoritative; the legacy file is used as the source only when the main configuration lacks that field.

The Beta loader also fills missing known fields in an existing `config.json` with their current defaults. Valid existing fields and unknown future fields are preserved.

### Configuration-import warning labels

Skipped configuration fields are displayed using the active Minecraft language where the mod has a reliable setting label, rather than exposing internal JSON field names.

### Track-name transfer

Import and export controls appear in [Single Track Mode](SingleTrack-Mode#144-beta2-track-name-tools).

Unreadable, empty, malformed, or wrong-mod files stop without changing local names. A file containing no compatible mappings also stops at an error screen.

A warning screen asks for confirmation when the file contains invalid or duplicate track IDs; names that are not text, are empty, exceed 50 characters, or equal the default name; same-namespace display-name conflicts; or local custom names that would be replaced. You can cancel or import the compatible mappings; rejected entries are skipped.

Sound events missing from the currently enabled resource packs do not produce a warning solely for being unavailable. Their mappings are preserved so they can become visible again when the matching resource pack is enabled.

If the imported mappings cannot be saved, existing custom names remain unchanged and an error screen is shown. A successful import reports the number of names actually changed.
