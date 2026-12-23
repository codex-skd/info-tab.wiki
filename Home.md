# Info TAB

Info TAB rewrites the name shown for every player in the tab list, so each entry carries the dimension that player is currently in.

The default result is `PlayerName [Overworld]`, in green — red in the Nether, dark purple in the End, gold for anything else. Players who stop moving get an `[AFK]` prefix in creme.

Source: <https://github.com/codex-skd/info-tab>
Issues: <https://github.com/codex-skd/info-tab/issues>

## Versions

Fourteen builds: three loaders on four Minecraft versions, plus Forge and Fabric on 1.20.1 (there is no NeoForge for 1.20.1). They are the same mod; pick the one that matches your Minecraft version and loader.

| Minecraft | Loader | Info TAB | Branch |
| --- | --- | --- | --- |
| 1.20.1 | Forge 47.4.23 | 0.0.0-beta.1 | `minecraft/1.20.1/forge-47.4.23/main` |
| 1.20.1 | Fabric 0.19.5 + Fabric API 0.92.6 | 0.0.0-beta.1 | `minecraft/1.20.1/fabric-0.19.5/main` |
| 1.19.2 | Forge 43.2.3 | 0.0.0-beta.2 | — |
| 1.21.1 | NeoForge 21.1.259 | 1.0.5 | `minecraft/1.21.1/neoforge-21.1.259/main` |
| 1.21.1 | Forge 52.1.16 | 0.0.0-beta.5 | `minecraft/1.21.1/forge-52.1.16/main` |
| 1.21.1 | Fabric 0.19.5 + Fabric API 0.116.17 | 0.0.0-beta.5 | `minecraft/1.21.1/fabric-0.19.5/main` |
| 26.1.2 | NeoForge 26.1.2.76 | 1.0.11 | `minecraft/26.1.2/neoforge-26.1.2.76/main` |
| 26.1.2 | Forge 64.1.4 | 0.0.0-beta.5 | `minecraft/26.1.2/forge-64.1.4/main` |
| 26.1.2 | Fabric 0.19.5 + Fabric API 0.155.3 | 0.0.0-beta.5 | `minecraft/26.1.2/fabric-0.19.5/main` |
| 26.2 | NeoForge 26.2.0.57 | 1.1.4 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.2 | Forge 65.1.4 | 0.0.0-beta.5 | `minecraft/26.2/forge-65.1.4/main` |
| 26.2 | Fabric 0.19.5 + Fabric API 0.161.0 | 0.0.0-beta.5 | `minecraft/26.2/fabric-0.19.5/main` |
| 26.3 | NeoForge 26.3.0.115 | 0.0.0-beta.6 | `minecraft/26.3/neoforge-26.3.0.115/main` |
| 26.3 | Forge 66.0.11 | 0.0.0-beta.5 | `minecraft/26.3/forge-66.0.11/main` |
| 26.3 | Fabric 0.19.5 + Fabric API 0.161.0 | 0.0.0-beta.5 | `minecraft/26.3/fabric-0.19.5/main` |

Older NeoForge 26.2 builds (`neoforge-26.2.0.32-beta`, `-37-beta`, `-45-beta`, Info TAB 1.0.1 to 1.0.3) remain on CurseForge for players stuck on an older NeoForge; they behave like the 26.2 build.

## What it does

It changes the **display name only**, in two places:

- **The tab list** — the vanilla player list.
- **The floating name tag** above another player's head — client-side only.

It adds no items, blocks, entities, recipes, advancements or creative tab. It is purely informational.

There is no config file to copy and nothing to enable in the world. Install it on the server and on every client, and it works.

## Requirements

| | |
| --- | --- |
| Minecraft | 1.20.1, 1.21.1, 26.1.2, 26.2 or 26.3 |
| Loader | NeoForge, Forge or Fabric, matching your Minecraft version (see the table above) |
| Java | 17 on 1.20.1, 21 on 1.21.1, 25 on the 26.x lines |
| Dependencies | **none** on NeoForge and Forge; **Fabric API** on Fabric |
| Languages | English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese |

## Important before you install

**Install it on the client too.** On NeoForge a client without Info TAB cannot connect to a server that has it: the mod registers its network channel as required on both sides. On every loader the `[AFK]` name tag and the input-based AFK detection are client-side code. See [Compatibility](Compatibility).

## Where to start

- [Getting Started](Getting-Started) — install and first run.
- [Configuration](Configuration) — the config file and every option.
- [Commands](Commands) — the `/infotab` tree. Every player can use it.
- [Colours and Format](Colours-and-Format) — the four format tokens and the colour rules.
- [AFK Detection](AFK-Detection) — what counts as activity, and how to change the timeout.
- [Compatibility](Compatibility) — loader and branch differences, multiplayer, limitations.
- [Credits and License](Credits-and-License).

---

Info TAB is a port of [Dimension Viewer](https://www.curseforge.com/minecraft/mc-mods/dimension-viewer) by Ewan Selkirk, released under the MIT License. Not affiliated with or endorsed by the original author.
