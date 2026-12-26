# Playlist Mode

Playlist Mode stores ordered collections of tracks for reuse between Minecraft sessions. Open the mod menu with **Z**, then choose **Playlist Mode**.

## Choose a playlist source

Set **Mod Configs → Track Source**, choose **Apply**, and open Playlist Mode. The indicator at the upper left shows **Sound Events** in green or **Ogg Files** in gold. Only playlists belonging to that source appear.

New playlists use the screen's source. Viewing, editing, renaming, and starting playback keep that same source. Each playlist contains tracks from one source; changing the preference does not convert saved playlists or change a running queue. To manage the other source, change the setting and reopen Playlist Mode.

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

![The view and reorder arrows on the Snowdin Nights playlist](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/08-playlist-manager.png)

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

## Stars beside playlist names

| What you see | What you can do |
| --- | --- |
| Orange star and italic name | The playlist contains data the player could not use directly. You can edit the list and play its valid tracks. A problem with the name or date alone can also cause this marker. |
| Red star and italic name | The playlist specifies a different track source from the group it belongs to. Playback and track editing are disabled. Use the view arrow to inspect tracks using the group's source. **Rename** changes only the name. |

![An orange star marks Snowdin Nights and a red star marks a track source conflict](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/13-playlist-warnings.png)

A red star takes priority if both conditions apply. You can still move or delete a conflicting list. If you want to start over, back up your playlists first. Confirming **Re-create** clears the list and uses the source of the group that contains it.

A missing resource pack can make a track unavailable even in an unmarked list. Try enabling the pack again before removing the track. For a **Failed to load** message, see [playlist recovery](Troubleshooting#my-playlists-are-read-only).

## Edit tracks

The editor shows available tracks on the left and the saved playlist order on the right. The available tracks come from the editor's source.

1. Choose a namespace from the drop-down selector below the lists.
2. Search the available side by resource path or displayed track name.
3. Click an available track's right-arrow icon to add it.
4. Click a playlist track's left-arrow icon to remove it.
5. Use the row controls to move playlist tracks up or down.
6. Choose **Done** to save. You can also rename the playlist from this screen.

Use the arrow regions on each track icon to add, remove, or reorder it. Hovering a name lets you inspect it without using an icon control. Both columns clip long track names at their row boundaries. Hover over a clipped name to read it in full. Custom names remain yellow; search matches remain green in the available-track column and its full-name tooltip. The saved playlist column keeps its ordinary name colors.

![Searching for battle on the left and reordering Waterfall in Snowdin Nights on the right](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/09-arrange-tracks.png)

Choose **Done** to save the order. Confirming a rename also saves pending track edits. Press **Esc** in the editor to leave without saving. While a write is in progress, wait for it to finish before editing or leaving. If it fails, your edits stay on screen so you can retry.

### Editing while music is playing

Saving or renaming a playlist leaves the current queue playing. Start the saved playlist again to use the new order.

For example, if **A → B → C** is playing in order and you remove **C** while listening to **B**, the current session will still play **C**. Next time you start the saved playlist, it will contain only **A** and **B**.

The available OGG list uses the [single-track filename and path rules](SingleTrack-Mode#names-in-ogg-files-mode). The playlist on the right keeps your chosen order. Custom names are yellow on both sides, and visible search matches in the available list are green. The playlist-name search on the management screen also highlights matches in green.

## View tracks without editing the playlist

Hover a playlist's icon and click its view arrow to open **View Playlist Tracks**. You can inspect its saved order and rename a selected track locally. Renaming a track updates its display name wherever that same resource is used; it does not change the playlist's track ID or order.

This view and the playback preview use the playlist's source-specific names. Custom names are yellow, and the row description identifies a sound event or a music file. Long names are clipped within the row; hover the visible name for its complete text. On an unavailable row, hovering a clipped name shows the full name, while hovering the icon or the rest of the row shows the availability warning.

![The four tracks in Snowdin Nights in their saved order](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/10-view-playlist-tracks.png)

## Configure playback

Select a playlist and choose **Play selected list**. If you see a red star, check [the track source conflict](#stars-beside-playlist-names) first. This action remains available for an empty or currently unplayable playlist so you can still inspect its saved order, unavailable tracks, starting position, loop setting, and shuffle setting. The confirmation screen provides:

- **Start index** — a 1-based position; blank means track 1;
- **Loop** — wraps the playlist at its ends;
- **Shuffle** — randomizes playlist order and requires loop mode.

![Playlist playback starting at track 2 with loop and shuffle enabled](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/11-shuffle-and-starting-track.png)

The preview on the left clips track names at the inside of the selection frame. Hover a clipped name to read it in full, keeping custom names yellow. A visible scrollbar also limits the name's visible width when it overlaps the row; without a scrollbar, no extra scrollbar space is reserved.

When shuffle is enabled with no start index entered, the mod chooses a random playable starting track. When loop is disabled, playback stops after reaching the end and cannot shuffle.

Tracks that are currently unavailable or unplayable are highlighted in previews and skipped during playback where possible. The playlist entry remains saved, so restoring the resource pack can make it playable again.

### When Start Playing is unavailable

On the playback screen, check the following if **Start Playing** is disabled.

1. If the playlist is empty, add a track in the editor.
2. Enter a starting position from 1 through the last track number, or leave it blank.
3. If the complete playlist has no currently playable sound, Start Playing is disabled in both loop modes and its tooltip reports that no playable sound was found.
4. If loop mode is disabled and every playable track is before the selected starting position, Start Playing is disabled because no playable track remains between that position and the end.
5. If loop mode is enabled, any playable track anywhere in the playlist is sufficient because playback can wrap around to an earlier position.

A partially playable playlist remains supported. Unavailable entries stay visible and are skipped, while any valid candidate allowed by the current loop and starting-position settings keeps Start Playing available.

The screen updates this availability as its playback settings change. Command-based playlist playback has no button to disable, so an invalid attempt instead reports a red error in chat.

## Import and export

Use the import and export icon buttons on the playlist-management screen. Export creates a mod-generated `.txt` transfer file containing playlist names, track order, and metadata. It includes both source groups, even when only one source is currently shown.

Import is previewed before data is written:

- an unreadable, empty, malformed, or wrong-mod file stops at an error screen;
- if nothing can be imported, the operation stops without changing local playlists;
- recoverable issues are grouped on a warning screen;
- compatible playlists can still be imported;
- conflicting names may be renamed automatically instead of overwriting the local playlist; only names in the same source conflict;
- repeated track IDs are reduced to their first valid occurrence. The player keeps recoverable invalid entries separately from playable tracks.

Warning details are grouped by source; sources without warnings have no empty section. Confirming imports compatible playlists from both sources. Switch Track Source and reopen Playlist Mode to see lists imported into the other source.

The operating-system file dialog requires fullscreen mode to be disabled.

See [Configuration and Data Transfer](Configuration-and-Data-Transfer#playlist-transfer) for storage and safety notes.

## Playlist controls while playing

![The now-playing toast and chat feedback for Dummy! in Battle Themes](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/12-now-playing.png)

[Now Playing Toast → ON++](Configuration-and-Data-Transfer#now-playing-toast) shows the current playlist track at the upper right of the pause menu. The title changes with the current track and hides during manual pause or while the playlist has no current track.

- **Left Arrow** — previous playlist track
- **Right Arrow** — next playlist track
- **Y** — pause or resume
- **Left Shift + Y** — stop playback and clear the queue
- `/skip [offset]` — move by an exact number of tracks
- `/skiprandom` — choose another random playable track
- `/stopsong` — stop the current session

The previous/next keys and skip commands affect only playlist playback. Non-looping playlists stop at their boundaries; looping playlists wrap around.

For command syntax, see [Commands and Keybinds](Commands-and-Keybinds#playlist-commands).

## Playback between worlds and servers

Press **Z** on the title screen and choose **Playlist Mode** to start a list without joining a world. The playlist advances in menus and follows your loop and shuffle settings.

[Keep Playing in Game Menu](Configuration-and-Data-Transfer#keep-playing-in-game-menu) controls what happens when you leave a world or server.

- **On** keeps the current track and queue. A manually paused track stays paused. When a playing track ends, the next one can start in the menu.
- **Off** ends the session when you disconnect, even if you started it on the title screen.

Use [menu controls](Commands-and-Keybinds#menu-controls) to adjust playback while a screen is open. Outside a world, the player shows notifications for actions such as pausing and resuming.
