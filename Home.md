# Info TAB

Info TAB rewrites the name shown for every player in the tab list, so each entry carries the dimension that player is currently in.

The default result is `PlayerName [Overworld]`, in green — red in the Nether, dark purple in the End, gold for anything else. Players who stop moving get an `[AFK]` prefix in creme.

Source: <https://github.com/codex-skd/info-tab>
Issues: <https://github.com/codex-skd/info-tab/issues>

## Versions

Six published branches. They are the same mod; pick the one that matches your Minecraft version.

| Minecraft | Loader | Info TAB | Branch |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.249 | 1.0.0 | `minecraft/1.21.1/neoforge-21.1.249/main` |
| 26.1.2 | NeoForge 26.1.2.76 | 1.0.7 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |
| 26.2 | NeoForge 26.2.0.57 | 1.1.0 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.2 | NeoForge 26.2.0.37-beta | 1.0.1 | `minecraft/26.2/neoforge-26.2.0.32-beta/main` |
| 26.2 | NeoForge 26.2.0.37-beta | 1.0.2 | `minecraft/26.2/neoforge-26.2.0.37-beta/main` |
| 26.2 | NeoForge 26.2.0.45-beta | 1.0.3 | `minecraft/26.2/neoforge-26.2.0.45-beta/main` |

The three beta branches are **behaviourally identical to the 26.2 branch** — they exist so you can stay on an older NeoForge build. Their `src/` trees are byte-identical to each other and to 26.2; only the packaged NeoForge version differs. So if you are on 26.2, use the newest branch you can install and ignore this list.

## What it does

It changes the **display name only**, in two places:

- **The tab list** — the vanilla player list.
- **The floating name tag** above another player's head — client-side only.

It adds no items, blocks, entities, recipes, advancements or creative tab. It is purely informational.

There is no config file to copy and nothing to enable in the world. Install it on the server and on every client, and it works.

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1, or 26.1.2, or 26.2 |
| NeoForge | matches your Minecraft version (see the table above) |
| Java | 21 on 1.21.1, 25 on the 26.x lines |
| Dependencies | **none** |

## Important before you install

**The client is required.** A client without Info TAB cannot connect to a server that has it. The mod registers its network channel as required on both sides, so there is no way to join without it. See [Compatibility](Compatibility).

## Where to start

- [Getting Started](Getting-Started) — install and first run.
- [Configuration](Configuration) — the config file and every option.
- [Commands](Commands) — the `/infotab` tree. Every player can use it.
- [Colours and Format](Colours-and-Format) — the four format tokens and the colour rules.
- [AFK Detection](AFK-Detection) — what counts as activity, and how to change the timeout.
- [Compatibility](Compatibility) — branch differences, multiplayer, limitations.
- [Credits and License](Credits-and-License).

---

Info TAB is a port of [Dimension Viewer](https://www.curseforge.com/minecraft/mc-mods/dimension-viewer) by Ewan Selkirk, released under the MIT License. Not affiliated with or endorsed by the original author.
