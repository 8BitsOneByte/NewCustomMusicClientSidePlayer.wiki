# Resource Pack Guide

New Custom Music Client Side Player uses Minecraft's loaded **sound events**. A resource pack must register its audio in `sounds.json`; placing an `.ogg` file in a pack without registering an event is not enough for the mod to list it.

## Sound event IDs

Every event has a resource identifier:

```text
namespace:path
```

- The namespace normally identifies the pack or project, such as `chinesesong`.
- The path identifies the sound event, such as `sparkling_red_star` or `album/sparkling_red_star`.
- The complete example is `chinesesong:sparkling_red_star`.

The namespace drop-down in Single Track Mode and the playlist editor is built from the events currently known to Minecraft's sound manager.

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

## Naming recommendations

- Use a namespace unique to the pack rather than putting custom events in `minecraft`.
- Keep resource identifiers lowercase and use characters accepted by Minecraft resource locations.
- Keep the event ID stable between pack versions. Playlists and custom names are keyed by the full ID.
- Give each song its own event when you want users to select it deterministically. An event containing several alternatives lets Minecraft choose among them.
- Test the pack in Minecraft before distributing it with playlists or custom-name exports.

The mod's default display name is the part after the last `/`. For example:

```text
chinesesong:album/sparkling_red_star → sparkling_red_star
```

Users can replace that display name locally without changing the event ID.

## Reloading and changing packs

After enabling, disabling, or modifying a resource pack, reload client resources. A resource reload stops the mod's active playback session and rebuilds available sound information.

Saved playlist entries are not deleted just because their resource pack is unavailable. Missing or unplayable entries are highlighted in playlist previews and skipped where possible. Enabling the matching pack again restores their ability to play if the same IDs still exist.

Custom track-name mappings also remain keyed to their original IDs. Version 1.4.4 can import and export those mappings through the workflow described in [Single Track Mode](SingleTrack-Mode#import-and-export-track-names).

If the current playlist and playback settings cannot find a playable candidate, the playback screen disables **Start Playing** while keeping the saved unavailable entries intact. See [Playlist Mode](Playlist-Mode#when-start-playing-is-unavailable) for the loop and starting-position rules.

## Compatibility with players who do not use the mod

The example above uses standard Minecraft resource-pack data. Players without the mod can still load the pack and use its events through normal Minecraft behavior or other compatible content. The mod adds a browser and playback management layer; it does not require a private audio format.

Do not add undocumented custom fields to standard Minecraft files unless the targeted Minecraft version and every required parser have been tested. The mod currently does not define a public resource-pack metadata field for track duration, so the Wiki does not treat duration display as an available feature.
