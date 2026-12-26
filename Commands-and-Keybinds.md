# Commands and Keybinds

The mod's slash commands are Fabric client commands. They control only this client's mod-managed playback and do not require the server to install the mod.

Arguments in angle brackets are required. Arguments in square brackets are optional; do not type the brackets themselves.

## Command tree

```text
/tracksource
├─ sound_events
└─ ogg_files

/playtrack  (alias: /cplaysound)
└─ <namespace:sound>
   ├─ [pitch]
   └─ [loop]
      └─ [pitch]

/playtracks  (alias: /cplaylist)
├─ create <playlistName>
├─ delete <playlistName>
├─ modify <playlistName>
└─ play <playlistName>
   ├─ [startIndex]
   └─ [loop]
      ├─ [startIndex]
      │  └─ [shuffle]
      └─ [shuffle]

/skip
└─ [offset]

/skiprandom

/pause

/resume

/stopsong  (alias: /cstopsound)
```

## Default key bindings

| Default key | Action | Notes |
| --- | --- | --- |
| `Z` | Open Mod Menu | Opens the player from the title screen or during gameplay |
| `Left Shift + Z` | Toggle Mod Hotkeys in Menu | Toggles playback shortcuts while a screen is open |
| `Up Arrow` | Volume Up | Raises mod playback volume by 5 percentage points, up to 100% |
| `Down Arrow` | Volume Down | Lowers mod playback volume by 5 percentage points, down to 0% |
| `Left Arrow` | Previous Track | Playlist Mode only; wraps only when loop is enabled |
| `Right Arrow` | Next Track | Playlist Mode only; wraps only when loop is enabled |
| `Y` | Toggle Pause | Pauses an active session or resumes a session paused by the mod |
| `Left Shift + Y` | Kill Session | Stops playback and clears the queue, even while paused |

Change the bindings under **Options → Controls → Key Binds → New Custom Music Client Side Player**. For the Shift combinations, you can change the primary key.

## Menu controls

Press **Left Shift + Z** with a screen open to toggle **Use Mod Hotkeys in Menu**. Menu hotkeys are off by default. The shortcut saves your choice immediately. The notification shows a structure void when enabled and a barrier when disabled. The disabled notification shows your current binding for turning it back on.

| Default key | With menu hotkeys enabled |
| --- | --- |
| ↑ / ↓ | Raise or lower playback volume by five percentage points |
| ← / → | Play the previous or next playlist track |
| **Y** | Pause or resume the current session |
| **Left Shift + Y** | **Kill Session** ends playback and clears the queue, including while paused |

**Tab** still moves focus. If you need the arrow keys to navigate a screen or edit text, press **Left Shift + Z** again. The playback keys work during normal gameplay with either setting. The **Key Binds** screen accepts the next key normally while you are assigning a binding.

**Kill Session**, `/stopsong` and `/cstopsound` report **Session killed!** in both chat and the overlay in a world. Outside a world, the shortcut shows a command block minecart notification. When a track or a non-looping playlist finishes naturally, the message is **Session stopped.**

## Track source commands

```text
/tracksource
/tracksource sound_events
/tracksource ogg_files
```

The first form reports the applied source. The other forms save and apply a source choice immediately, without requiring the configuration screen's Apply button.

Single-track and playlist commands use the applied source when executed. Playlist creation, lookup, deletion, modification, and name suggestions use that source's lists. Sound Events and Ogg Files can each contain a playlist with the same name. Settings still waiting in a configuration draft do not affect commands.

A started session keeps its source even if you change the preference later. An already-open browser or editor also keeps its captured source; reopen it to use the new preference.

## Single-track commands

`/cplaysound` and `/playtrack` are aliases.

```text
/cplaysound "<namespace>:<sound>" [loop] [pitch]
```

Supported forms include:

```text
/cplaysound "namespace:sound"
/cplaysound "namespace:sound" 1.25
/cplaysound "namespace:sound" true
/cplaysound "namespace:sound" true 1.25
```

- Use the complete sound event ID in Sound Events mode. In Ogg Files mode, use the full file ID, including `sounds/` and `.ogg`. A custom display name may replace the path when it resolves to exactly one track in that namespace.
- Quoting the complete token is recommended and is required when it contains spaces or other characters that Brigadier cannot read as one unquoted argument.
- `loop` accepts `true` or `false` and defaults to `false`.
- `pitch` is a finite, non-negative number and defaults to `1.0`.
- If a display name is ambiguous, use the original full resource ID.

Command suggestions search full IDs, local paths, and custom display names. A displayed default name can also identify a track when the match is unique within the namespace.

For example, a pack file at `assets/chinesesong/sounds/album/song.ogg` can be selected in Ogg Files mode with:

```text
/tracksource ogg_files
/playtrack "chinesesong:sounds/album/song.ogg"
```

Switch back with `/tracksource sound_events` before using a sound-event ID.

<img width="854" height="480" alt="Single-track command example" src="https://github.com/user-attachments/assets/85c8e0fd-672e-40b5-bc62-58e0e9f61aea" />

*Screenshot from an earlier version; current commands also support pitch and custom display-name suggestions.*

## Playlist commands

`/cplaylist` and `/playtracks` are aliases. Playlist names are case-sensitive command arguments; use the suggestions to insert an existing name exactly. Quote names containing spaces, Unicode text, or punctuation.

### Create

```text
/cplaylist create <playlistName>
```

Creates a new empty playlist. The trimmed name must be non-empty and no longer than 50 characters. An exact duplicate name is rejected; the duplicate check applies only to the current source.

### Delete

```text
/cplaylist delete <playlistName>
```

Permanently deletes the named playlist. Only the current source's list is deleted; a same-named list in the other source is retained.

### Modify

```text
/cplaylist modify <playlistName>
```

Opens the graphical editor for the named playlist. The editor keeps the source selected when this command runs, including when saving or renaming later.

### Play

```text
/cplaylist play <playlistName>
/cplaylist play <playlistName> <startIndex>
/cplaylist play <playlistName> <loop>
/cplaylist play <playlistName> <loop> <startIndex>
/cplaylist play <playlistName> <loop> <shuffle>
/cplaylist play <playlistName> <loop> <startIndex> <shuffle>
```

- `startIndex` is a positive, 1-based index and defaults to `1`.
- `loop` accepts `true` or `false` and defaults to `false` in commands.
- `shuffle` accepts `true` or `false`, defaults to `false`, and requires `loop=true` when enabled.
- When shuffle is enabled without an explicit start index, the mod chooses a random currently playable starting track.
- When `loop=true` and shuffle is omitted or `false`, tracks keep their saved order and wrap back to the beginning after the last track.
- If the requested playlist and settings cannot produce a playable track, the command rejects the request with a red chat error. The graphical playback screen handles the corresponding condition by disabling **Start Playing** and showing a tooltip.

Examples:

```text
/cplaylist play "My Playlist"
/cplaylist play "My Playlist" 3
/cplaylist play "My Playlist" true true
/cplaylist play "My Playlist" true 3 true
```

<img width="854" height="480" alt="Playlist command example" src="https://github.com/user-attachments/assets/b6521b85-4ca4-43c1-bcd9-cce258cc7a51" />

*Screenshot from an earlier version; current playlist commands also support shuffle and additional argument forms.*

## Skip commands

### Exact offset

```text
/skip [offset]
```

The default offset is `1`.

- `/skip 3` moves forward three playlist positions.
- `/skip -2` moves backward two positions.
- `/skip 0` replays the current track.
- A looping playlist treats its order as circular.
- A non-looping playlist reports an out-of-boundary error instead of wrapping.

The target must be playable and an active playlist session must exist.

<img width="854" height="480" alt="Playlist skip command example" src="https://github.com/user-attachments/assets/25675815-1a9d-43b8-bd0a-cf1e76b8cf62" />

### Random playable track

```text
/skiprandom
```

Selects a random playable track from the active playlist. It is available only in Playlist Mode.

## Pause and resume

```text
/pause
/resume
```

- `/pause` toggles the current session: it pauses active playback and resumes playback that is already paused.
- `/resume` resumes only a session currently paused by the mod and otherwise reports an error.
- The default **Y** key provides the same toggle behavior as `/pause`.

## Stop playback

`/cstopsound` and `/stopsong` are aliases.

```text
/stopsong
```

Stops the current single-track or playlist session. If no mod-managed session is active, the command reports that no current sound was found.
