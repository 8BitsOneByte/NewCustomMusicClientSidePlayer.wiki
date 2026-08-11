# Single Track Mode

Single Track Mode lists the sound events currently available to Minecraft's sound manager. It does not scan raw `.ogg` files directly. Open the mod menu with **Z**, then choose **SingleTrack Mode**.

<img width="854" height="480" alt="Single Track Mode sound-event browser" src="https://github.com/user-attachments/assets/efb94247-416d-4cc7-a8df-367993d86ccf" />

*Screenshot from an earlier version. The namespace selector and bottom-button layout have changed in newer releases.*

## Browse tracks

1. Choose a namespace from the drop-down selector.
2. Use the search field to filter the selected namespace by sound-event path or displayed track name.
3. Select a track in the list.
4. Choose **Play Selected Track**.
5. Select loop on or off, enter a pitch if desired, and start playback.

The default pitch is `1.0`. Pitch must be a finite, non-negative number. The playback-status text displays pitch within Minecraft's conventional `0.5`–`2.0` range even if a more extreme non-negative value was entered.

<img width="854" height="480" alt="Single-track loop and playback confirmation screen" src="https://github.com/user-attachments/assets/baf89161-c139-48be-b139-21227b990273" />

*Screenshot from an earlier version. Newer releases also provide a pitch field.*

## Namespaces and sound IDs

A complete sound event ID has two parts:

```text
namespace:path
```

For example, `chinesesong:sparkling_red_star` has the namespace `chinesesong` and the path `sparkling_red_star`. Namespaces let multiple resource packs define similarly named events without colliding.

The browser displays Minecraft events with the vanilla icon and events from other namespaces with the custom-resource icon.

<img width="854" height="480" alt="Vanilla Minecraft sound-event icon in Single Track Mode" src="https://github.com/user-attachments/assets/33006af7-2b6e-4ae3-9e6c-98ac2ac1436e" />

> [!IMPORTANT]
> A sound event ID is not necessarily the name of an audio file. For example, vanilla music such as Sweden can be selected through a Minecraft sound event such as `minecraft:music.game`; there is no guarantee that a raw file is exposed as `minecraft:sweden`.

See [Resource Pack Guide](Resource-Pack-Guide) for the expected resource-pack structure.

## Rename a track

Track renaming is local to this mod. It changes the displayed name used by the browser, playlists, feedback, and command suggestions; it does not rename the sound event or modify the resource pack.

1. Select a track.
2. Choose **Rename Track**.
3. Enter the new display name and confirm.

Rules:

- the trimmed name cannot be empty;
- the name cannot exceed 50 characters;
- two tracks in the same namespace cannot have the same display name, ignoring letter case;
- spaces, Unicode characters, punctuation, and underscores are accepted.

In stable 1.4.3, entering the exact default name derived from the last part of the sound ID removes the custom mapping. For example, the default display name of `chinesesong:album/sparkling_red_star` is `sparkling_red_star`.

Custom names are associated with the original full sound event ID. If a resource-pack author changes that ID, the old name mapping does not automatically move to the new event.

## Playback feedback

Depending on [Mod Configurations](Configuration-and-Data-Transfer#stable-143-settings), starting a track can display a custom now-playing toast and either chat, overlay, or no textual feedback. The feedback includes the namespace, displayed track name, loop state, and pitch where appropriate.

## Use commands instead

`/cplaysound` and `/playtrack` are aliases. Commands support the original event ID, custom display names within a namespace, loop selection, and pitch. See [Commands and Keybinds](Commands-and-Keybinds#single-track-commands).

## 1.4.4-beta2: track-name tools

> [!WARNING]
> **Beta feature — 1.4.4-beta2**
> This feature is still under development. It may be unstable, change significantly, or be removed in a future release.

The bottom of Single Track Mode uses a two-by-two action layout. From upper left to lower right, the actions are:

1. **Play Selected Track**
2. **Rename Track**
3. **Restore Default Name**
4. **Back**

**Restore Default Name** is available only when the selected track currently has a custom name. It removes that custom mapping and restores the display name derived from the original sound ID.

Import and export icon buttons beside the search field transfer all custom track-name mappings in a mod-generated `.txt` file:

- Export writes only custom mappings; default names do not need to be stored.
- Import validates the file before changing local data.
- A warning screen appears for invalid or duplicate IDs; names that are not text, are empty, exceed 50 characters, or equal the default name; same-namespace name conflicts; and local names that would be replaced. You can cancel or import the compatible names.
- Mappings for sound events that are not in the currently loaded resource packs are still importable and are not rejected merely because the track is currently unavailable.
- A success toast reports the number of names actually changed.

The operating-system file dialog requires Minecraft fullscreen mode to be disabled. See [Configuration and Data Transfer](Configuration-and-Data-Transfer#track-name-transfer) for import behavior and file locations.
