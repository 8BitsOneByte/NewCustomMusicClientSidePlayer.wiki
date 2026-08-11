# Playlist Mode

Playlist Mode stores ordered collections of sound event IDs so you can reuse them between Minecraft sessions. Open the mod menu with **Z**, then choose **Playlist Mode**.

<img width="854" height="480" alt="Playlist Mode playlist-management screen" src="https://github.com/user-attachments/assets/1ce2122d-ad3d-4c7e-bbb9-4bb33fdc60c9" />

*Screenshot from an earlier version. Newer releases include playlist transfer controls and additional row actions.*

## Manage playlists

The playlist screen lets you:

- create a new empty playlist;
- select and play an existing playlist;
- edit or rename a playlist;
- delete a playlist;
- re-create a playlist, which keeps its name but permanently removes all tracks;
- inspect the tracks without opening the editor;
- move playlists up or down in the saved order;
- import or export playlists.

In stable 1.4.3, graphical playlist names are trimmed, must contain 1–50 characters, and cannot match another playlist name when letter case is ignored. Spaces, Unicode characters, punctuation, and underscores are accepted. Commands identify existing playlists by their exact saved spelling, so using command suggestions is recommended.

## 1.4.4-beta2: case-sensitive playlist names

> [!WARNING]
> **Beta behavior — 1.4.4-beta2**
> This behavior is still under development. It may change significantly or be removed in a future release.

Graphical create and rename screens now compare playlist names exactly and case-sensitively, matching command and storage behavior:

- names such as `TEST` and `test` can coexist;
- a rename that changes only letter case is allowed unless another playlist already has that exact target spelling;
- leaving the name exactly unchanged is still rejected as not being a rename;
- playlist import treats only an exact name collision as occupied and keeps its existing automatic numeric-suffix behavior for that collision;
- a case-only difference no longer causes an imported playlist to be renamed automatically.

## Edit tracks

The editor shows available sound events on the left and the playlist on the right.

1. Choose a namespace from the drop-down selector below the lists.
2. Search the available side by sound-event path or displayed track name.
3. Click an available track to add it.
4. Click a playlist track to remove it.
5. Use the row controls to move playlist tracks up or down.
6. Choose **Done** to save. You can also rename the playlist from this screen.

<img width="854" height="480" alt="Editing a playlist with sounds from a selected namespace" src="https://github.com/user-attachments/assets/785ee202-a789-4b15-a2d6-21f67c38dbdd" />

*Screenshot from an earlier version. The old Next Namespace button has been replaced by a namespace drop-down.*

<img width="854" height="480" alt="Changing track order in the playlist editor" src="https://github.com/user-attachments/assets/271a288e-797b-46cd-99b5-b2552ee1fc5b" />

Saving the editor triggers a client-resource reload so the screen can rebuild from current sound data. An active mod playback session stops during a resource reload.

## Configure playback

Select a non-empty playlist and choose **Play Selected List**. The confirmation screen provides:

- **Start index** — a 1-based position; blank means track 1;
- **Loop** — wraps the playlist at its ends;
- **Shuffle** — randomizes playlist order and requires loop mode.

When shuffle is enabled with no start index entered, the mod chooses a random playable starting track. When loop is disabled, playback stops after reaching the end and cannot shuffle.

Tracks that are currently unavailable or unplayable are highlighted in previews and skipped during playback where possible. The playlist entry remains saved, so restoring the resource pack can make it playable again.

<img width="854" height="480" alt="Playlist playback options and track preview" src="https://github.com/user-attachments/assets/365ded4d-b04d-44c3-a514-f9ed6b8599c4" />

*Screenshot from an earlier version. Newer releases also provide shuffle controls.*

<img width="854" height="480" alt="Now-playing feedback during playlist playback" src="https://github.com/user-attachments/assets/53eb65ab-4a58-45db-b686-c1282d1479f5" />

## Import and export

Use the import and export icon buttons on the playlist-management screen. Export creates a mod-generated `.txt` transfer file containing playlist names, track order, and metadata.

Import is previewed before data is written:

- an unreadable, empty, malformed, or wrong-mod file stops at an error screen;
- if nothing can be imported, the operation stops without changing local playlists;
- recoverable issues are grouped on a warning screen;
- compatible playlists can still be imported;
- conflicting names may be renamed automatically instead of overwriting the local playlist;
- invalid track entries may be skipped while valid entries in the same playlist are kept.

The operating-system file dialog requires fullscreen mode to be disabled.

See [Configuration and Data Transfer](Configuration-and-Data-Transfer#playlist-transfer) for storage and safety notes.

## Playlist controls while playing

- **Left Arrow** — previous playlist track
- **Right Arrow** — next playlist track
- **Y** — pause or resume
- `/skip [offset]` — move by an exact number of tracks
- `/skiprandom` — choose another random playable track
- `/stopsong` — stop the current session

The previous/next keys and skip commands affect only playlist playback. Non-looping playlists stop at their boundaries; looping playlists wrap around.

For command syntax, see [Commands and Keybinds](Commands-and-Keybinds#playlist-commands).
