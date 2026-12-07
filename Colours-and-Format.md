# Colours and Format

> Applies to every Info TAB build (Fabric, Forge and NeoForge, on Minecraft 1.20.1, 1.21.1, 26.1.2, 26.2 and 26.3).

## The default

The default format string is `"[%dim:name%]"` and the default placement is `APPEND`, which together produce:

```
PlayerName [Overworld]
```

The dimension part, including the literal brackets, is coloured as a single block. The player name keeps whatever colour the vanilla tab list would use.

## Format tokens

Four tokens are available:

| Token | Produces | Example for `minecraft:the_nether` |
| --- | --- | --- |
| `%dim:id%` | The full dimension id | `minecraft:the_nether` |
| `%dim:name%` | The alias if one is set, otherwise the derived name | `Nether` with an alias, `The Nether` without |
| `%dim:namespace%` | Just the namespace | `minecraft` |
| `%dim:path%` | Just the path | `the_nether` |

Anything outside `%dim:...%` is copied literally, so you can build strings like `<%dim:name%>` or `[%dim:name%]`.

## How a name is derived

- Namespace `minecraft` → the path in Title Case: `overworld` → `Overworld`, `the_nether` → `The Nether`, `the_end` → `The End`.
- Any other namespace → Title Case plus the namespace in brackets: `aether:the_aether` → `The Aether (aether)`.

Title Case splits on underscores, capitalises the first letter of each word and lowercases the rest.

An alias, when `enableAliases` is on and an entry matches, replaces the derived name in `%dim:name%` only. The other three tokens always show the raw id.

## Undocumented parser behaviour

Two things are worth knowing because they are easy to trip over:

- **An unknown token renders the path.** `%dim:foo%` is treated like `%dim:path%` rather than being left alone.
- **Only the middle segment is read.** `%dim:name:extra%` uses `name` and ignores `extra`.

## Colours

Colours are resolved in this order:

1. If `perDimColor` is `false`, **everything** uses `defaultColor` and the tables below are skipped.
2. A matching `customColors` entry wins.
3. Otherwise the three built-in slots: Overworld `overworldColor`, Nether `netherColor`, End `endColor`.
4. Anything else gets `defaultColor`.

Defaults: Overworld **green**, Nether **red**, End **dark purple**, everything else **gold**.

### Accepted colour values

**The sixteen vanilla colour names**, lowercase:

`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`

**And a hex value**, with or without the hash:

```
#RRGGBB
RRGGBB
```

Anything else falls back to **gold**. It never errors and never produces invisible text, so a typo in a colour quietly gives you gold rather than telling you about it.

## What this mod does not do

There is **no sorting, grouping or column layout**. The player list is not reordered, not bucketed into categories, and gets no headers. Only the text of each entry is rewritten, so the vanilla order and the vanilla row layout are untouched.
