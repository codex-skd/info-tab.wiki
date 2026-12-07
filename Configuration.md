# Configuration

> Applies to every Info TAB build (Fabric, Forge and NeoForge, on Minecraft 1.20.1, 1.21.1, 26.1.2, 26.2 and 26.3). The options, defaults and ranges are identical on all of them; only the file format and location differ per loader (see below).

## The config file

```
<gamedir>/config/info_tab-common.toml
```

On NeoForge and Forge it is a **common** config, in TOML format. On Fabric the same options are stored as JSON in `<gamedir>/config/info_tab.json`, created with the defaults on first launch. On a server it is the server's copy that counts: its values are authoritative and synced to clients.

## In-game screen

NeoForge only: *Mods → Info TAB → Config*. Forge and Fabric have no config screen yet. The screen is translated into the 12 languages listed in [Compatibility](Compatibility). Covers the boolean options and the colours. The AFK timeout is the one setting it does not expose — see below.

## Options

### `[general.customization]`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `listFormat` | string | `"[%dim:name%]"` | The format of the dimension part. See [Colours and Format](Colours-and-Format). |
| `dimPosition` | `PREPEND` \| `APPEND` | `APPEND` | Whether the dimension part goes before or after the player name. |
| `enableAliases` | boolean | `true` | Master switch for dimension aliases. When `false`, `%dim:name%` ignores them. |
| `showAfk` | boolean | `true` | Show or hide the `[AFK] ` prefix, in the tab list and above the head. |
| `afkTimeoutMinutes` | integer | `10` | Minutes of inactivity before `[AFK]` appears. Range **1 to 9999**. |
| `showDimension` | boolean | `true` | Show or hide the dimension part entirely. |

### `[general.dimensionColors]`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `perDimColor` | boolean | `true` | Master switch for per-dimension colours. When `false`, every dimension uses `defaultColor` and the tables below are ignored. |
| `defaultColor` | string | `"gold"` | Colour for dimensions with no specific colour. |
| `overworldColor` | string | `"green"` | Colour for `minecraft:overworld`. |
| `netherColor` | string | `"red"` | Colour for `minecraft:the_nether`. |
| `endColor` | string | `"dark_purple"` | Colour for `minecraft:the_end`. |

### `[general.moddedDimensions]`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `moddedDimensions` | list of strings | `[]` | **This option does nothing.** No code reads it. To colour a modded dimension use `customColors`, and to rename it use `dimAliases`. |
| `dimAliases` | list of strings | `[]` | Entries of the form `namespace:path:Alias`. Used by `%dim:name%`. |

### `[general.extra]`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `customColors` | list of strings | `[]` | Entries of the form `namespace:path:#RRGGBB` or `namespace:path:colourname`. |

List entries must contain at least three colon-separated parts, and the dimension part must match `namespace:path` using lowercase letters, digits and underscores. The alias or colour itself may contain colons, because only the first two segments are treated as the dimension id.

## The AFK timeout is file-only

`afkTimeoutMinutes` cannot be changed from the config screen or from `/infotab`. It is a TOML-only setting, and unlike the other options it has **no translation key**, so on the screen it would appear as the raw key name anyway. Edit it in the file.

The value is read live on every check, so a change takes effect without restarting the server.

## Editing the file by hand

Safe while the server is stopped. Note that `/infotab reload` prints "Configuration reloaded." but does **not** actually re-read the file — see [Commands](Commands).
