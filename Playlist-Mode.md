# Playlist Mode

Playlist Mode stores ordered collections of tracks for reuse between Minecraft sessions. Open the mod menu with **Z**, then choose **Playlist Mode**.

## Choose a playlist source

Set **Mod Configs → Track Source**, choose **Apply**, and open Playlist Mode. The indicator at the upper left shows **Sound Events** in green or **Ogg Files** in gold. Only playlists belonging to that source appear.

New playlists use the screen's source. Viewing, editing, renaming, and starting playback keep that same source. Each playlist contains tracks from one source; changing the preference does not convert saved playlists or change a running queue. To manage the other source, change the setting and reopen Playlist Mode.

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

## Playlist names

Graphical create and rename screens trim names, require 1–50 characters, and compare names exactly and case-sensitively, matching command and storage behavior. Spaces, Unicode characters, punctuation, and underscores are accepted.

- names such as `TEST` and `test` can coexist;
- a rename that changes only letter case is allowed unless another playlist already has that exact target spelling;
- leaving the name exactly unchanged is still rejected as not being a rename;
- playlist import treats only an exact name collision as occupied and keeps its existing automatic numeric-suffix behavior for that collision;
- a case-only difference does not cause an imported playlist to be renamed automatically.

These checks apply separately to each source. You can create `Chill` in Sound Events and another `Chill` in Ogg Files. Their tracks, saved order, renames, and deletions remain independent.

Commands identify existing playlists by their exact saved spelling in the currently applied source, so using command suggestions is recommended.

Long playlist names are clipped at the row boundary without an ellipsis. Hover over the visible name to read the complete name, with matching search text still highlighted in green. A name that fits completely has no full-name tooltip.

## Edit tracks

The editor shows available tracks on the left and the saved playlist order on the right. The available tracks come from the editor's source.

1. Choose a namespace from the drop-down selector below the lists.
2. Search the available side by resource path or displayed track name.
3. Click an available track's right-arrow icon to add it.
4. Click a playlist track's left-arrow icon to remove it.
5. Use the row controls to move playlist tracks up or down.
6. Choose **Done** to save. You can also rename the playlist from this screen.

Use the arrow regions on each track icon to add, remove, or reorder it. Hovering a name lets you inspect it without using an icon control. Both columns clip long track names at their row boundaries. Hover over a clipped name to read it in full. Custom names remain yellow; search matches remain green in the available-track column and its full-name tooltip. The saved playlist column keeps its ordinary name colors.

<img width="854" height="480" alt="Editing a playlist with sounds from a selected namespace" src="https://github.com/user-attachments/assets/785ee202-a789-4b15-a2d6-21f67c38dbdd" />

*Screenshot from an earlier version. The old Next Namespace button has been replaced by a namespace drop-down.*

<img width="854" height="480" alt="Changing track order in the playlist editor" src="https://github.com/user-attachments/assets/271a288e-797b-46cd-99b5-b2552ee1fc5b" />

Choose **Done** to save changed track contents. Saving changes or confirming a playlist rename reloads client resources, which stops an active mod playback session. Esc leaves the editor without saving its pending track edits.

The available OGG list uses the [single-track filename and path rules](SingleTrack-Mode#names-in-ogg-files-mode). The playlist on the right keeps your chosen order. Custom names are yellow on both sides, and visible search matches in the available list are green. The playlist-name search on the management screen also highlights matches in green.

## View tracks without editing the playlist

Hover a playlist's icon and click its view arrow to open **View Playlist Tracks**. You can inspect its saved order and rename a selected track locally. Renaming a track updates its display name wherever that same resource is used; it does not change the playlist's track ID or order.

This view and the playback preview use the playlist's source-specific names. Custom names are yellow, and the row description identifies a sound event or a music file. Long names are clipped within the row; hover the visible name for its complete text. On an unavailable row, hovering a clipped name shows the full name, while hovering the icon or the rest of the row shows the availability warning.

## Configure playback

Select a playlist and choose **Play Selected List**. This action remains available for an empty or currently unplayable playlist so you can still inspect its saved order, unavailable tracks, starting position, loop setting, and shuffle setting. The confirmation screen provides:

- **Start index** — a 1-based position; blank means track 1;
- **Loop** — wraps the playlist at its ends;
- **Shuffle** — randomizes playlist order and requires loop mode.

The preview on the left clips track names at the inside of the selection frame. Hover a clipped name to read it in full, keeping custom names yellow. A visible scrollbar also limits the name's visible width when it overlaps the row; without a scrollbar, no extra scrollbar space is reserved.

When shuffle is enabled with no start index entered, the mod chooses a random playable starting track. When loop is disabled, playback stops after reaching the end and cannot shuffle.

Tracks that are currently unavailable or unplayable are highlighted in previews and skipped during playback where possible. The playlist entry remains saved, so restoring the resource pack can make it playable again.

### When Start Playing is unavailable

Only the **Start Playing** action on the confirmation screen is disabled when the current playlist and settings cannot produce a playable track:

1. An empty playlist uses the existing empty-playlist message.
2. An invalid starting index uses the existing starting-index error.
3. If the complete playlist has no currently playable sound, Start Playing is disabled in both loop modes and its tooltip reports that no playable sound was found.
4. If loop mode is disabled and every playable track is before the selected starting position, Start Playing is disabled because no playable track remains between that position and the end.
5. If loop mode is enabled, any playable track anywhere in the playlist is sufficient because playback can wrap around to an earlier position.

A partially playable playlist remains supported. Unavailable entries stay visible and are skipped, while any valid candidate allowed by the current loop and starting-position settings keeps Start Playing available.

The screen updates this availability as its playback settings change. Command-based playlist playback has no button to disable, so an invalid attempt instead reports a red error in chat.

<img width="854" height="480" alt="Playlist playback options and track preview" src="https://github.com/user-attachments/assets/365ded4d-b04d-44c3-a514-f9ed6b8599c4" />

*Screenshot from an earlier version. Newer releases also provide shuffle controls.*

<img width="854" height="480" alt="Now-playing feedback during playlist playback" src="https://github.com/user-attachments/assets/53eb65ab-4a58-45db-b686-c1282d1479f5" />

## Import and export

Use the import and export icon buttons on the playlist-management screen. Export creates a mod-generated `.txt` transfer file containing playlist names, track order, and metadata. It includes both source groups, even when only one source is currently shown.

Import is previewed before data is written:

- an unreadable, empty, malformed, or wrong-mod file stops at an error screen;
- if nothing can be imported, the operation stops without changing local playlists;
- recoverable issues are grouped on a warning screen;
- compatible playlists can still be imported;
- conflicting names may be renamed automatically instead of overwriting the local playlist; only names in the same source conflict;
- invalid track entries may be skipped while valid entries in the same playlist are kept.

Warning details are grouped by source; sources without warnings have no empty section. Confirming imports compatible playlists from both sources. Switch Track Source and reopen Playlist Mode to see lists imported into the other source.

The operating-system file dialog requires fullscreen mode to be disabled.

See [Configuration and Data Transfer](Configuration-and-Data-Transfer#playlist-transfer) for storage and safety notes.

## Playlist controls while playing

[Now Playing Toast → ON++](Configuration-and-Data-Transfer#now-playing-toast) shows the current playlist track at the upper right of the pause menu. The title changes with the current track and hides during manual pause or while the playlist has no current track.

- **Left Arrow** — previous playlist track
- **Right Arrow** — next playlist track
- **Y** — pause or resume
- `/skip [offset]` — move by an exact number of tracks
- `/skiprandom` — choose another random playable track
- `/stopsong` — stop the current session

The previous/next keys and skip commands affect only playlist playback. Non-looping playlists stop at their boundaries; looping playlists wrap around.

For command syntax, see [Commands and Keybinds](Commands-and-Keybinds#playlist-commands).

## Playback between worlds and servers

Enable [Keep Playing in Game Menu](Configuration-and-Data-Transfer#keep-playing-in-game-menu) to retain your session when disconnecting. The current track continues from its existing position, and a manually paused track stays paused.

In stable 1.6.1, if the track finishes while you are in a game menu:

- a playlist with more tracks remaining, or with Loop enabled, waits until you enter a world or join a server before playing the next track;
- vanilla music waits while the mod session remains active, including manual pause and waiting between tracks; the MUSIC volume slider stays at your chosen value;
- the final track of a non-looping playlist ends the session, allowing normal vanilla music scheduling to continue. A completed non-looping single track also ends its session.

Playback shortcuts are available during normal gameplay. Enter a world again to use them.

### Menu playback in 1.6.2-snapshot1

Press **Z** on the title screen and choose **Playlist Mode** to start a list. The list follows its start position, loop and shuffle settings there. With **Keep Playing in Game Menu** enabled, leaving a world keeps the current track and queue, and the next track starts in the menu. With it disabled, leaving the world ends the session, even if you originally started it at the title screen.

Use [menu hotkeys](Commands-and-Keybinds#menu-controls-in-162-snapshot1) to control a playing list from the title screen, pause menu or another screen. Outside a world, playback controls use notifications. Inside a world they use the usual chat or overlay feedback.
