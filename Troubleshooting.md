# Troubleshooting

This guide covers **1.6.2** for **Minecraft 26.4.x**.

## Fabric says the mod requires Minecraft 26.4

If you are running 26.4.1, check the mod version named in the Fabric message. Close Minecraft and replace the older player JAR in the active profile's `mods` folder with **1.6.2**. Keep only one copy of the player. Use Fabric Loader 0.20.1 or newer and Fabric API for your Minecraft version. See [Getting Started](Getting-Started#installation).

## The arrow keys move focus instead of controlling music

Press **Left Shift + Z** to enable [menu controls](Commands-and-Keybinds#menu-controls). Try **Up Arrow** to raise the volume. If you want the arrows back for navigation, press **Left Shift + Z** again. If you changed the default keys, check **Toggle Mod Hotkeys in Menu** in Minecraft's key bindings.

## Music stops when I leave a world

Open **Mod Configs**, enable **Keep Playing in Game Menu** and choose **Apply** before leaving. The separate **Use Mod Hotkeys in Menu** option controls which keys work on an open screen.

## No tracks appear

1. Clear the search field and check the namespace selector.
2. Check the upper-left **Track Source** indicator. Choose **Ogg Files** if you want to browse files that have no registered sound event. Change the setting in Mod Configs, choose **Apply**, and reopen the browser.
3. Check that the resource pack is enabled for this Minecraft profile and targets your Minecraft version.
4. Check that its audio is Ogg Vorbis and is stored under `assets/<namespace>/sounds/` using valid resource paths.
5. In Sound Events mode, the pack must register selectable events in `assets/<namespace>/sounds.json`.
6. Reload client resources after changing the pack, then check the namespace again.

See [Resource Pack Guide](Resource-Pack-Guide) for examples of both event and file IDs.

## My playlists or custom names seem to have disappeared

First check that you launched the same Minecraft profile and game directory as before. Each installation has its own mod data.

Check **Track Source** next. Sound Events and Ogg Files have separate playlists and custom names. Change to the other source, choose **Apply**, and reopen the browser. Older event-only data belongs to Sound Events; changing the preference does not move or delete it. Clear the playlist search field as well.

If a list is present but its tracks have default names, check whether their full resource IDs or namespaces changed with a pack update. Custom names belong to the original IDs and source. Restoring a default name also removes that resource's custom mapping.

If the data is still missing, keep the live files, migration archives, and any pre-upgrade backup. Review [Upgrading from earlier versions](Configuration-and-Data-Transfer#upgrading-from-earlier-versions) before replacing anything.

## A selected track is silent or will not start

1. Check whether playback is paused. You can start a new session from the title screen with **Z**.
2. Raise Minecraft's **Master Volume** and the mod's **Playback Volume**. Use **Up Arrow** with screens closed, or change Playback Volume in Mod Configs and choose **Apply**.
3. Check that the ID belongs to the selected Track Source. An event ID such as `example:song` and a file ID such as `example:sounds/song.ogg` select different resources.
4. Check that the supplying pack is enabled. After editing a pack, reload resources and select the track again.
5. In a world, try the complete resource ID with `/playtrack "namespace:path"` in the matching source to rule out an ambiguous display name.
6. Check the client log for an audio-loading error if the entry still cannot play. A listed file must also contain audio Minecraft can decode.

Starting another mod session replaces the previous one. Resource reloads and closing the client stop mod playback.

## The Music volume slider does not change this mod's volume

Adjust **Mod Configs → Playback Volume**, then choose **Apply**, or use the Up/Down Arrow shortcuts during gameplay. **Master Volume** also affects mod playback. Minecraft's **Music** slider controls vanilla music.

Vanilla music waits while a mod session is active, including manual pause or a retained playlist between tracks. Use `/stopsong` to end the session; normal vanilla music scheduling can then continue, which need not mean a vanilla track starts immediately.

## The same entry plays a different song

First check the selected source and full resource ID rather than relying only on the displayed title.

In Sound Events mode, one event may choose among several sound files. The same event can therefore play a different song on another attempt. A Minecraft or resource-pack update, or a change in pack priority, can also change what that event plays. A custom name changes the label rather than choosing a particular audio file.

To select one song consistently, use an event that refers only to that song, or select its exact file in **Ogg Files** mode. Direct file selection still uses the enabled packs: if a higher-priority pack replaces the same full file ID, that replacement is what plays.

Playlist and custom-name exports do not contain the audio. Compare the Minecraft version, pack versions, enabled packs, pack order, and full resource IDs between installations. See [Resource Pack Guide](Resource-Pack-Guide).

## A track name is shown as a long path

In Ogg Files mode, files with the same filename in one namespace display their full paths so you can tell them apart. For example, `sounds/album/home.ogg` and `sounds/menu/home.ogg` are separate files even though both end in `home.ogg`.

Searching does not remove that distinction, and changing one file's custom name does not make the other file's path shorten. To use a shorter label, select the track and choose **Rename Track**. See [OGG display names](SingleTrack-Mode#names-in-ogg-files-mode).

## Names stop at the edge of a list

Playlist and track names are clipped to their row boundaries rather than shortened with an ellipsis. Hover over the visible part of a clipped name to read it in full. The tooltip retains yellow custom names and, where search applies, green matches.

A visible scrollbar also clips text if it overlaps the row. No extra scrollbar space is reserved when the bar is absent, and a fully visible name has no full-name tooltip. In the playlist editor, search highlighting applies to the available tracks on the left; the saved playlist on the right keeps its normal colors.

If a name extends outside a row, a clipped name has no tooltip, or the tooltip colors look wrong, include a screenshot, GUI scale, language, and any custom-font resource packs in a [bug report](#reporting-a-bug).

## No music title appears in the pause menu

Open **Mod Configs**, set **Now Playing Toast** to **ON++**, and choose **Apply**. **ON** provides only the temporary song-start toast; **OFF** disables both music hints.

Check that the mod has a current track and that you have not manually paused it with **Y** or `/pause`. Resume manually paused playback, then reopen the pause menu. Opening Minecraft's pause menu itself does not apply the mod's manual-pause state.

The persistent title clears when playback stops or ends. A playlist waiting to start its next track has no current title. Resuming a manually paused track restores the ON++ pause-menu title without triggering another temporary song-start toast. Chat and overlay messages use the separate **Playback Feedback** setting.

## A search result is not green

Searches can match the original resource path or the displayed name, but only matches inside the visible name are colored green. A renamed track can be found through a hidden path while its visible custom name stays yellow. Empty or whitespace-only searches do not highlight anything.

In the playlist editor, the search filters and highlights the available tracks on the left. The saved playlist on the right keeps its current contents and colors. A match beyond the clipped part of a name can be seen in its full-name tooltip; a match found only in the hidden resource path still does not color the displayed name.

## My playlist has a star beside its name

An **orange star** means the player found a problem with some of the saved data. Try viewing the list to see which tracks are available. A **red star** means the track sources disagree. You can inspect the list, but you cannot play it or edit its tracks. See [stars beside playlist names](Playlist-Mode#stars-beside-playlist-names).

## My playlists are read-only

If **Problem Reading Playlists** appears, check which source group it names. Left-click the path to open its location or right-click to copy it.

- If the message gives a **backup path**, the affected group has been rebuilt empty. The backup in `recovery/` contains the entire original playlist file. Keep it if you want to recover entries.
- If the message gives the **original file path**, recovery could not finish. Your original file is still in place. The affected group shows **(Failed to load)**. You can browse and play intact lists, but changes and imports are blocked for both sources.

![The playlist recovery message lists both affected groups and the original file's backup path](https://raw.githubusercontent.com/wiki/8BitsOneByte/NewCustomMusicClientSidePlayer/images/1.6.2/14-recovery-file-location.png)

Check free disk space and write permissions, then reopen **Playlist Mode** to retry. Before repairing or replacing files yourself, close Minecraft and copy the entire [mod data folder](Configuration-and-Data-Transfer#local-data-files) somewhere safe.

## A playlist has dark rows or Start Playing is disabled

Hover an affected row or **Start Playing** to read its tooltip. Then check:

1. Is the playlist empty, or is its starting index outside the saved list?
2. Is the pack supplying a dark row enabled, with the same namespace and resource path as before?
3. Are you managing the expected source? An event and an OGG file are different playlist entries.
4. With Loop off, is there a playable track at or after the selected start position? Try an earlier start or enable Loop to allow wrapping.

Unavailable entries remain saved and are skipped during playback where possible. Re-enable the matching pack, or edit the playlist to replace IDs changed by the pack author.

**Play Selected List** remains available for inspection. **Start Playing** requires at least one playable candidate allowed by the loop and starting-position settings. Commands report a red chat error when the requested playback cannot start.

## I cannot switch to the previous or next track

Check that you are playing a playlist. With a screen open, enable [menu controls](Commands-and-Keybinds#menu-controls) or return to gameplay before using the Left and Right Arrow keys.

Non-looping playlists do not wrap at their ends. Enable Loop if you want circular navigation. Shuffle also requires Loop. If navigation cannot find a playable track, check the playlist's unavailable rows and enabled packs.

## Music keeps playing when I pause the game

Opening the pause menu lets the music continue. A playlist can advance to the next track while the menu is open.

Use **Y** during gameplay or with menu hotkeys enabled. In a world, you can also use `/pause`. `/resume` resumes a session paused by the mod. For playback after disconnecting, see [Playback between worlds and servers](Playlist-Mode#playback-between-worlds-and-servers).

## Wind or other game sounds keep playing

If you keep hearing elytra wind, rumbling, ambient loops, or other world sounds after changing dimensions, check your mod version.

Versions before **1.5.2-snapshot1** have a known bug that can leave sounds from the previous world playing while a mod music session is active. This can affect elytra wind, ambient loops, minecart sounds, and entity-bound sounds.

Use **1.5.2** or a newer compatible release.

## I hear a burst of noise when closing a chest or another screen

Check whether you had paused the mod's music before opening the screen. Versions before **1.5.2-snapshot1** have a known bug where closing a chest or another screen can briefly resume manually paused music. That short burst may sound like an unexpected noise.

Use **1.5.2** or a newer compatible release.

## Import or export is disabled

Disable Minecraft fullscreen mode first. Hover a disabled transfer button to see the requirement. This applies to both borderless and exclusive fullscreen.

If the file dialog opens but the operation fails:

- check that the selected import file still exists and is not empty;
- choose a location Minecraft can read or write;
- close programs that may have locked the file;
- select a `.txt` export from the matching feature: configuration, playlist, and track-name exports are not interchangeable.

Canceling the file dialog makes no changes.

## An import shows warnings or rejects my file

Read the displayed categories before confirming. A warning preview lets you import compatible content while skipping invalid entries or reviewing replacements. An error screen stops the operation without applying the preview.

Playlist and name warnings are grouped by source. A heading appears only if that source has warnings; clean content from the other source can still be included in the import. Switch sources afterward to view everything imported.

Playlist names that already exist in the same source can receive numeric suffixes. A same-named playlist in the other source does not cause a collision. Track-name replacements apply to the matching source only.

If the error says the file version is unsupported, check which mod version exported it. Version 1.6.2 exports playlists in format version 3 and custom names in format version 2. Use a compatible mod version to import them; changing the version number by hand does not convert the data.

See [Configuration and Data Transfer](Configuration-and-Data-Transfer) for supported transfer behavior.

## I cannot save or import my data

If saving or renaming a playlist fails, keep the editor open while you check free space and write permissions. Your pending edits are still there. Retry the save before closing the editor.

Keep the original files and migration archives. Close Minecraft and back up `config/newcustommusicclientsideplayer/` before making changes outside the game.

Check that the game directory is writable, the disk has space, and another program is not locking or editing the file. Avoid editing the same playlist in another program while the game editor is open. A save can overwrite changes made since you opened the playlist.

If migration still fails, retain both the live file and its `.migrated` or `.v2.migrated` archive for diagnosis. Do not replace an unreadable file with an empty one or remove an archive just to bypass an error. Include the client log and exact screen message in a bug report.

## Configuration changes do not take effect

Choose **Apply** after changing settings or importing a configuration. The screen keeps changes as a draft until Apply saves them successfully. Track Source changes affect newly opened browsers and later commands; return to the main mod menu and reopen the browser if it still shows the old source.

Back or Esc opens an unapplied-changes warning when there are pending edits. **Keep Editing** returns to the same draft; **Discard Changes** leaves without applying it. Esc can discard after three seconds. If a shortcut changes the list, [the countdown restarts](Configuration-and-Data-Transfer#when-a-shortcut-changes-the-warning) while any edits remain.

After applying once and making more edits, discarding keeps the last successfully applied settings. Imported settings and Reset to Defaults also need Apply.

## Update information is missing

Enable **Check for Updates** and choose **Apply**. An unavailable network check does not prevent playback, but can leave the update indicator unavailable until a later successful check.

Updates are never installed automatically. Review compatible releases on [Modrinth](https://modrinth.com/mod/new-custom-music-client-side-player/versions).

## Reporting a bug

If the problem persists, open an issue on the [GitHub issue tracker](https://github.com/8BitsOneByte/NewCustomMusicClientSidePlayer/issues) and include:

- Minecraft, Fabric Loader, Fabric API, and mod versions, including the exact beta or snapshot number;
- the steps to reproduce the symptom, what you expected, and what actually happened;
- the Track Source and the full event or file ID involved;
- enabled resource packs, their versions and order, and other installed mods;
- relevant client logs, crash reports, or screenshots with private information removed;
- for name, tooltip, or pause-menu display problems, your GUI scale, language, font/resource packs, and the Now Playing Toast mode;
- for transfer or migration problems, the source mod version and a small export that reproduces the problem, when possible.

For freezes, crashes, or unusual memory use with large packs, include when the problem starts, whether it follows a resource reload, and the pack combination that triggers it. Keep your original data and backups while gathering a smaller example.
