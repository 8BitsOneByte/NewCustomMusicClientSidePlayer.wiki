# Resource Pack Guide

Stable **1.5.1** uses Minecraft's registered **sound events**, so selectable audio needs an entry in `sounds.json`.

> [!NOTE]
> **Alpha — 1.5.2-snapshot2** also provides **Ogg Files** mode. It lists files directly from enabled resources, without requiring a sound-event entry. Read the [Alpha notice](Home) before testing and choose the appropriate [Track Source](Configuration-and-Data-Transfer#track-source-alpha).

## Sound event IDs

Every event has a resource identifier:

```text
namespace:path
```

- The namespace normally identifies the pack or project, such as `chinesesong`.
- The path identifies the sound event, such as `sparkling_red_star` or `album/sparkling_red_star`.
- The complete example is `chinesesong:sparkling_red_star`.

In Sound Events mode, the namespace selector lists namespaces with registered sound events. In Ogg Files mode, it lists namespaces containing effective OGG resources.

> [!IMPORTANT]
> The event ID is not necessarily the audio filename or song title. One event can point to one sound, several randomly selected sounds, or another event. The mod plays the event using Minecraft's sound system.

For that reason, a vanilla song such as Sweden may be reached through an event such as `minecraft:music.game`; it should not be documented or assumed to be `minecraft:sweden`.

## Minimal custom event example

The relevant part of a pack can look like this:

```text
MyMusicPack/
├── pack.mcmeta
└── assets/
    └── chinesesong/
        ├── sounds.json
        └── sounds/
            └── sparkling_red_star.ogg
```

`assets/chinesesong/sounds.json`:

```json
{
  "sparkling_red_star": {
    "sounds": [
      {
        "name": "chinesesong:sparkling_red_star",
        "stream": true
      }
    ]
  }
}
```

This registers the event `chinesesong:sparkling_red_star`, which points to:

```text
assets/chinesesong/sounds/sparkling_red_star.ogg
```

`stream: true` is appropriate for long music tracks because Minecraft streams the audio instead of treating it like a short sound effect. Use the `pack_format` required by the exact Minecraft version targeted by the pack.

## Direct OGG files (Alpha)

In snapshot2, **Ogg Files** mode can use the example pack's audio directly:

```text
assets/chinesesong/sounds/sparkling_red_star.ogg
```

Its full file ID is:

```text
chinesesong:sounds/sparkling_red_star.ogg
```

Keep the leading `sounds/` and trailing `.ogg` when using a direct file ID in commands or playlist data. The event ID `chinesesong:sparkling_red_star` belongs to Sound Events mode; it is a different selection from the file ID.

Use Ogg Vorbis audio and valid lowercase resource paths. Nested directories under `sounds/` are supported. Reload client resources after changing a pack, then choose **Ogg Files** and the matching namespace.

If enabled packs provide the same full file ID, the pack with priority supplies the file. Different IDs remain separate entries even when their filenames match. See [OGG display names](SingleTrack-Mode#names-in-ogg-files-mode-alpha) for how the browser distinguishes them.

## Naming recommendations

- Use a namespace unique to the pack rather than putting custom events in `minecraft`.
- Keep resource identifiers lowercase and use characters accepted by Minecraft resource locations.
- Keep the event ID stable between pack versions. Playlists and custom names are keyed by the full ID.
- Give each song its own event for deterministic selection in Sound Events mode. An event containing several alternatives lets Minecraft choose among them. Snapshot2 users can instead select the individual file in Ogg Files mode.
- Test the pack in Minecraft before distributing it with playlists or custom-name exports.

A sound event's default display name is the part after the last `/`. For example:

```text
chinesesong:album/sparkling_red_star → sparkling_red_star
```

Users can replace that display name locally without changing the event ID.

## Reloading and changing packs

After enabling, disabling, or modifying a resource pack, reload client resources. A resource reload stops the mod's active playback session and rebuilds available sound information.

Saved playlist entries are not deleted just because their resource pack is unavailable. Missing or unplayable entries are highlighted in playlist previews and skipped where possible. Enabling the matching pack again restores their ability to play if the same IDs still exist.

Custom track-name mappings remain keyed to their original IDs and, in snapshot2, their source. Use the transfer workflow in [Single Track Mode](SingleTrack-Mode#import-and-export-track-names) to move names between installations. Playlist and name exports transfer references and labels; they do not include the audio files.

If the current playlist and playback settings cannot find a playable candidate, the playback screen disables **Start Playing** while keeping the saved unavailable entries intact. See [Playlist Mode](Playlist-Mode#when-start-playing-is-unavailable) for the loop and starting-position rules.

## Compatibility with players who do not use the mod

The example above uses standard Minecraft resource-pack data. Players without the mod can still load the pack and use its events through normal Minecraft behavior or other compatible content. The mod adds a browser and playback management layer; it does not require a private audio format.

Use standard Minecraft resource-pack files and the pack metadata required by your target game version.
