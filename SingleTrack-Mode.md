# Single Track Mode

Open the mod menu with **Z**, then choose **SingleTrack Mode**. Stable 1.5.1 lists registered sound events. In **1.5.2-beta1**, the Beta also lets you select individual OGG files.

> [!WARNING]
> **Beta — 1.5.2-beta1**
> The beta includes direct OGG browsing, source-specific names, and search highlighting. Read the [Beta notice](Home) and back up your mod data before upgrading.

<img width="854" height="480" alt="Single Track Mode sound-event browser" src="https://github.com/user-attachments/assets/efb94247-416d-4cc7-a8df-367993d86ccf" />

*Screenshot from an earlier version. The namespace selector and bottom-button layout have changed in newer releases.*

## Choose a track source (Beta)

Set **Mod Configs → Track Source** to **Sound Events** or **Ogg Files**, then choose **Apply** and open SingleTrack Mode. You can also use `/tracksource sound_events` or `/tracksource ogg_files`.

- **Sound Events** lists registered events. An event may choose among several sound files.
- **Ogg Files** lists the effective `sounds/**/*.ogg` files in the enabled resources. Selecting a row plays that specific file, without needing a sound-event registration.

Check the two-line **Track Source** indicator at the upper left: Sound Events is green and Ogg Files is gold. The browser keeps this source until you leave it. Changing the preference affects newly opened browsers and later command playback; it does not change a running session.

## Browse tracks

1. Choose a namespace from the drop-down selector.
2. Use the search field to filter the selected namespace by resource path or displayed track name.
3. Select a track in the list.
4. Choose **Play Selected Track**.
5. Select loop on or off, enter a pitch if desired, and start playback.

The bottom actions use a two-by-two layout. From upper left to lower right, they are **Play Selected Track**, **Rename Track**, **Restore Default Name**, and **Back**. Play and Rename require a selected track; Restore additionally requires that the selected track currently have a custom name.

In beta1, matching text in the visible name is green. Search ignores letter case and treats punctuation as ordinary text. All occurrences are highlighted, including overlapping matches. A renamed track can match its original path even when that path is hidden; its custom name stays unchanged if the visible name has no match.

The default pitch is `1.0`. Pitch must be a finite, non-negative number. The playback-status text displays pitch within Minecraft's conventional `0.5`–`2.0` range even if a more extreme non-negative value was entered.

<img width="854" height="480" alt="Single-track loop and playback confirmation screen" src="https://github.com/user-attachments/assets/baf89161-c139-48be-b139-21227b990273" />

*Screenshot from an earlier version. Newer releases also provide a pitch field.*

### Long names (Beta)

In beta1, a name that extends beyond its row is visually clipped at the boundary, without an ellipsis. Hover over the visible name to read the complete text. The tooltip keeps yellow custom-name text and green search matches, including matches beyond the clipped part. Names that fit completely do not need this tooltip.

The visible area follows the row boundary and any scrollbar that overlaps it. When no scrollbar is shown, no extra space is reserved for one. Display size also depends on your GUI scale and active font.

## Namespaces and sound IDs

A complete sound event ID has two parts:

```text
namespace:path
```

For example, `chinesesong:sparkling_red_star` has the namespace `chinesesong` and the path `sparkling_red_star`. Namespaces let multiple resource packs define similarly named events without colliding.

The browser uses the vanilla icon for entries in the `minecraft` namespace and the custom-resource icon for other namespaces.

<img width="854" height="480" alt="Vanilla Minecraft sound-event icon in Single Track Mode" src="https://github.com/user-attachments/assets/33006af7-2b6e-4ae3-9e6c-98ac2ac1436e" />

> [!IMPORTANT]
> A sound event ID is not necessarily the name of an audio file. For example, vanilla music such as Sweden can be selected through a Minecraft sound event such as `minecraft:music.game`; there is no guarantee that a raw file is exposed as `minecraft:sweden`.

See [Resource Pack Guide](Resource-Pack-Guide) for the expected resource-pack structure.

## Rename or restore a track name

Track renaming is local to this mod. It changes the displayed name used by the browser, playlists, feedback, and command suggestions; it does not change the resource ID or modify the resource pack.

1. Select a track.
2. Choose **Rename Track**.
3. Enter the new display name and confirm.

Rules:

- the trimmed name cannot be empty;
- the name cannot exceed 50 characters;
- two tracks in the same namespace cannot have the same display name, ignoring letter case;
- spaces, Unicode characters, punctuation, and underscores are accepted.

To remove a custom mapping directly, select the track and choose **Restore Default Name**. The button is available only while the selected track has a custom name. Entering the exact default name in the rename screen also removes the custom mapping.

A sound event's default name is derived from the last part of its ID. For example, the default display name of `chinesesong:album/sparkling_red_star` is `sparkling_red_star`.

Custom names are associated with the original full resource ID. If a resource-pack author changes that ID, the old name mapping does not automatically move to the new entry.

In beta1, custom names are yellow in both source modes, including the row number. Green search matches take precedence within the name.

### Names in Ogg Files mode (Beta)

OGG rows normally show the filename without `.ogg`. For example, `example:sounds/album/home.ogg` displays as `home`. If two files in the same namespace share a filename, both show their full paths, such as `sounds/album/home.ogg` and `sounds/menu/home.ogg`. The same filename in another namespace does not cause this expansion.

The list sorts by filename, then by the nearest parent directory and successive parents when filenames match. Custom names and search filters do not change this order or determine whether a path needs expansion.

Restoring a default name removes the mapping and uses the current pack contents to choose the short filename or full path again. A generated default can match another track's custom label; use the full resource ID in commands if a display name becomes ambiguous.

Sound-event and OGG custom names are separate. The same custom name can be used in both sources; within one source, the same-namespace, case-insensitive conflict rule still applies. Renaming a file in the browser changes its local display name, not the file in the pack.

## Playback feedback

Depending on [Mod Configurations](Configuration-and-Data-Transfer#settings), starting a track can display a custom now-playing toast and either chat, overlay, or no textual feedback. The feedback includes the namespace, displayed track name, loop state, and pitch where appropriate. In beta1, [Now Playing Toast → ON++](Configuration-and-Data-Transfer#now-playing-toast-beta) also keeps the current title at the upper right of the pause menu; manually pausing playback hides the music hints.

## Use commands instead

`/cplaysound` and `/playtrack` are aliases. Commands support the original resource ID, custom display names within a namespace, loop selection, and pitch. In beta1, they use the currently applied Track Source. See [Commands and Keybinds](Commands-and-Keybinds#single-track-commands).

## Import and export track names

Import and export icon buttons beside the search field transfer all custom track-name mappings in a mod-generated `.txt` file:

- Export writes only custom mappings; default names do not need to be stored.
- Import validates the file before changing local data.
- A warning screen appears for invalid or duplicate IDs; names that are not text, are empty, exceed 50 characters, or equal the default name; same-namespace name conflicts; and local names that would be replaced. You can cancel or import the compatible names.
- Mappings for resources absent from the currently loaded packs are still importable; temporary unavailability does not discard a custom name.
- A success toast reports the number of names actually changed.

The operating-system file dialog requires Minecraft fullscreen mode to be disabled. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#track-name-transfer) for import behavior and file locations.

In beta1, name exports contain **both** source groups, regardless of the browser's current mode. Import warnings are grouped by source, and confirming imports the compatible names from both groups. A name in one source does not overwrite the other source's mapping. See [Track-name transfer](Configuration-and-Data-Transfer#track-name-transfer) for compatibility details.
