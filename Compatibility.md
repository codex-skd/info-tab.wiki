# Compatibility

> Applies to every Info TAB build (Fabric, Forge and NeoForge, on Minecraft 1.20.1, 1.21.1, 26.1.2, 26.2 and 26.3).

## Loaders

| Loader | Supported |
| --- | --- |
| NeoForge | Yes |
| Forge | Yes |
| Fabric | Yes (requires Fabric API) |
| Quilt | No |

## Dependencies

**None** on NeoForge and Forge. On Fabric, **Fabric API** is required. There are no optional integrations.

## Client and server

**The client is required, in both directions.** Three independent reasons:

1. The mod registers its network channel `info_tab:activity_ping` as **required on both peers**, so a client without the mod is refused at connection time with *"This channel is missing on the client side, but required on the server!"*
2. The `[AFK]` name tag above a player's head is rendered by client-side code.
3. Input-based activity detection — mouse look, clicks, key presses — only exists on the client. Without it, only movement and clicks on blocks reset the timer.

The mod sets `displayTest = IGNORE_SERVER_VERSION`, which relaxes the loader's version screen but does **not** bypass channel negotiation. There is no way to run it server-only or client-only.

**Dedicated servers are supported.** A crash on player join was fixed in the 0.0.0-beta.3 of the 26.1.2 and 26.2 lines.

## Multiplayer

Because the config is a common config, the **server's** values are authoritative and synced to clients. Change them on the server.

And because every `/infotab` sub-command is available to any player with no permission nodes, any player can change the shared colours, aliases, format and placement for everyone.

## Minecraft version ranges differ by branch

This is the one compatibility difference that can bite you:

| Branch | Accepted Minecraft versions |
| --- | --- |
| 1.20.1 | `[1.20.1,1.21)` — **any 1.20.1 build** |
| 1.21.1 | `[1.21.1,1.22)` — **any 1.21.x** |
| 26.1.2 | `[26.1.2]` — exactly 26.1.2 |
| 26.2 and the three betas | `[26.2]` — exactly 26.2 |
| 26.3 | exactly 26.3 |

The 1.21.1 branch accepts any 1.21.x release. The 26.x branches pin an exact version and will refuse to load on any other.

## The builds compared

All fourteen builds share the same behaviour: config options, defaults and ranges; the whole `/infotab` tree and its permission behaviour; the four format tokens; colour resolution; AFK detection; and the absence of keybinds.

The real differences:

| | NeoForge | Forge | Fabric |
| --- | --- | --- | --- |
| Config file | `config/info_tab-common.toml` | `config/info_tab-common.toml` | `config/info_tab.json` |
| In-game config screen | yes | no | no |
| Extra dependency | none | none | Fabric API |

Java is 17 on 1.20.1, 21 on 1.21.1 and 25 on the 26.x lines.

### Translations

Since NeoForge 1.0.4 / 1.0.10 / 1.1.3 and 0.0.0-beta.4 on the other builds, every build ships the same **12 languages**: English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese. They cover the 21 labels of the config screen (visible only on NeoForge), the `/infotab` command messages and the `[AFK]` prefix. Since NeoForge 1.0.5 / 1.0.11 / 1.1.4 / 0.0.0-beta.6 and 0.0.0-beta.5 on the other builds, the command messages and the prefix are translatable too; a vanilla client without the mod sees the English text.

### Differences that do not change behaviour

The branches also differ in ways that are purely internal, and are listed here only so nobody rediscovers them:

- The 26.1.2 branch parses colours with a different API call than the other five. It accepts exactly the same values and falls back to gold in the same cases.
- API renames between Minecraft versions: the screen accessor, the packet-send helper, the name-tag event split, and the resource-location class all differ per version. Same behaviour.
- `pack.mcmeta` declares pack format 15 on 1.20.1, 34 on 1.21.1 and 8 on the 26.x branches. Resource metadata only.
- JAR naming differs, and the 26.2.0.32-beta branch packs without the loader version in the filename. None of this affects the installed mod.

## Known limitations

- The client is mandatory (above).
- AFK is not reset by melee attacks on entities — see [AFK Detection](AFK-Detection).
- `/infotab reload` does not reload the file.
- `/infotab refresh` ignores the player list you pass it.
- The `moddedDimensions` config option does nothing.
- Input-based activity detection is disabled while any screen is open.
- The mod adds no gameplay content of any kind.
