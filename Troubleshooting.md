# Troubleshooting

## No tracks appear

Check the following in order:

1. The resource pack is enabled for the current Minecraft profile.
2. The pack targets the Minecraft version you are running.
3. Its audio files are Ogg Vorbis files in `assets/<namespace>/sounds/`.
4. The pack registers each selectable event in `assets/<namespace>/sounds.json`.
5. Minecraft client resources have been reloaded after changing the pack.
6. You are looking at the correct namespace in the drop-down.
7. The search field is empty or matches the event path or current display name.

The mod lists registered sound events, not every raw `.ogg` file. See [Resource Pack Guide](Resource-Pack-Guide).

## A selected track does not play

- Enter a world first to start playback.
- Make sure Minecraft's Master Volume is above zero.
- Raise the mod's playback volume with **Up Arrow** or check **Playback Volume** in Mod Configurations.
- Verify that the sound event still exists and resolves to a playable sound.
- If the pack was edited, reload resources and select the event again.
- Try the original event ID with `/cplaysound "namespace:path"` to rule out an ambiguous custom display name.

Starting a new mod playback session replaces the existing one. Closing the client or reloading resources stops the active session.

## Why does the same track or playlist play different music?

You may hear different music after updating Minecraft or a resource pack, or after importing an old playlist, even though the selected entry still has the same name.

The mod plays **sound events**. A playlist stores sound event IDs, and Minecraft chooses the audio associated with each event in the currently loaded resources. Exporting and importing a playlist preserves those IDs; the audio files and event definitions come from the game and resource packs installed in the destination instance.

- One event can contain several possible tracks. Minecraft can select a different one each time the event is played, even with the same playlist and game version.
- Minecraft updates, resource-pack updates, and changes to enabled packs or their priority can change the audio associated with the same event ID.
- A custom track name changes the displayed label. The event behind that label still determines which audio plays.

Check the full event ID, including its namespace, then compare your Minecraft version, resource-pack versions, enabled packs, and pack order with the previous setup. To select a specific song consistently, use an event that maps only to that song. See [Resource Pack Guide](Resource-Pack-Guide#sound-event-ids) for how events relate to audio files and how to give each song its own event.

## A playlist contains dark or unavailable rows

The saved sound event ID is no longer available or playable in the currently loaded packs. Playlist data is intentionally retained.

- Re-enable the resource pack that supplied the event.
- Confirm that the pack still uses the same namespace and path.
- If the event was intentionally renamed, edit the playlist and add the new ID.

Playback skips unavailable entries where possible. **Play Selected List** remains available so you can inspect the playlist and its playback settings, but **Start Playing** is disabled when the current settings cannot produce a playable track.

- If no playable event exists anywhere in the playlist, Start Playing is disabled whether loop mode is on or off.
- If loop mode is off, at least one playable track must remain at or after the selected starting position.
- If loop mode is on, a playable track anywhere in the playlist is sufficient because playback can wrap around.
- Command-based playback reports the same unavailable-playlist condition as a red chat error.

## I cannot switch to the previous or next track

Check that you are playing a playlist, then close any open screen before using the Left/Right Arrow keys.

Non-looping playlists do not wrap. The Left/Right Arrow keys and `/skip` report or stop at the first and last track. Enable loop mode if you want circular navigation.

Shuffle also requires loop mode. If shuffle cannot find a playable event, check the resource packs and playlist contents.

## Music keeps playing when I pause the game

Pausing Minecraft lets the current mod track continue. If the track finishes while the game is paused, the playlist waits for the game to resume before advancing.

Use **Y** or `/pause` to apply the mod's own pause state. `/resume` resumes only a session paused by the mod.

## Why do some game sounds keep playing?

If elytra wind or another world sound keeps playing after changing dimensions, check your mod version. Versions before **1.5.2-snapshot1** have a known bug that can leave sounds from the previous world playing while a mod music session is active. This can affect elytra wind, ambient loops, minecart sounds, and entity-bound sounds.

Upgrade to **1.5.2-snapshot1** or a newer compatible version to avoid this issue. Snapshot1 is an Alpha release; read the [Alpha notice](Home) before installing it.

## Why do I sometimes hear a noise when closing a chest or another screen?

Check whether your mod music was manually paused when the noise occurred. Versions before **1.5.2-snapshot1** have a known bug where closing a chest or another screen can briefly resume manually paused music. That short burst of audio may sound like an unexpected noise.

Upgrade to **1.5.2-snapshot1** or a newer compatible version to avoid this issue. Snapshot1 is an Alpha release; read the [Alpha notice](Home) before installing it.

## Import or export is disabled

Disable Minecraft fullscreen mode. The mod uses a native operating-system file dialog, which is intentionally unavailable in fullscreen.

If the dialog still fails:

- make sure the chosen file still exists and is not empty for imports;
- close programs that may have locked the file;
- choose a location Minecraft can read or write;
- use a `.txt` export created by the matching feature—config, playlist, and track-name exports are not interchangeable.

Canceling the dialog does not change any data.

## An import shows warnings

Warnings mean at least some content is recoverable. Read the listed categories before confirming:

- compatible content is imported;
- skipped content keeps its current local value or is omitted, depending on the transfer type;
- playlist name collisions may be renamed automatically;
- track-name replacements are shown before they overwrite a local custom name.

An error such as **Invalid File**, **Could Not Read**, or **No Importable Content Found** stops the operation without applying a partial preview.

## Configuration changes do not take effect

Choose **Apply** after changing settings or importing a configuration. The screen keeps changes as a draft until Apply successfully saves them.

Back or Esc opens an unapplied-changes warning when the draft is dirty. Choose **Keep Editing** to return to the same draft or **Discard Changes** to leave immediately. Esc is intentionally ignored for the first three seconds on the warning screen; after the countdown finishes, pressing Esc discards the draft.

Version 1.4.4 fills missing known fields in an otherwise valid `config.json` during its silent configuration migration where writing succeeds. Existing valid fields and unknown future fields are preserved.

## Update information is missing

Make sure **Check for Updates** is enabled and apply the setting. A failed or unavailable network check does not prevent the player from working; it only removes the update badge until a later successful check.

Updates are never installed automatically. Download releases from [Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player/versions).

## Reporting a bug

If the problem persists, open an issue on the [GitHub issue tracker](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues) and include:

- Minecraft, Fabric Loader, Fabric API, and mod versions;
- whether the build is stable, Beta, or an Alpha snapshot;
- the steps needed to reproduce the problem;
- the relevant resource-pack namespace and sound event ID;
- logs or screenshots that do not expose private paths or personal information.
