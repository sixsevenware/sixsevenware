# BedWars Dumps — Persistent Index / 永続インデックス

> **Purpose / 目的:** A surviving reference to the `dumps/` folder (deleted after indexing).
> `dumps/` フォルダ削除後も残すリファレンス。
>
> **Source / 出所:** https://github.com/SorenDev1/Dumps (public, branch `Main`, 4 commits)
> README: *"Dumps — Module script dumps for games (mostly bedwars)"*
>
> **Re-clone / 再取得:** `git clone https://github.com/SorenDev1/Dumps.git`
> The data is public — deleting the local copy loses nothing. / データは公開なのでローカル削除は実質無害。

---

## 1. What this is / 中身

Full decompiled dumps of the **Roblox BedWars** client (by *easy-games*), two snapshot dates.
Roblox **BedWars**（easy-games製）クライアントのデコンパイル済みダンプ、2世代分。

- **Decompiler / デコンパイル形式:** `lua.expert` — every file starts with `-- https://lua.expert`; functions carry `-- name | line: N` and `-- upvalues: ...` comments. Original source was Roblox TypeScript (rbxts), compiled to Luau, then decompiled back.
- **Why it matters / 重要性:** Reference for the BedWars scripts in `games/` (esp. `games/6872274481.lua` "aerov4" and `games/6872265039.lua`). The `require(...PlayerScripts.TS.knit).setup`, `TS.remotes`, `TS.game['queue-meta']` paths used there map directly to this dump.

---

## 2. Scale / 規模

| Metric | Value |
|---|---|
| Total files | **9,785** (9,784 `.lua` + 1 `.md`) |
| Total size | **65.23 MB** |
| Generations | `BedWars/11-22-2026`, `BedWars/12-26-2026` |
| Full file list | `docs/bedwars-dumps-filelist.txt` (9,785 paths) |

**Per generation / 世代別:**

| Area | 11-22-2026 | 12-26-2026 |
|---|---|---|
| `PlayerScripts` | 2,879 files / 22.68 MB | 2,919 files / 23.29 MB |
| `ReplicatedStorage` | 1,988 files / 9.77 MB | 1,998 files / 9.49 MB |

---

## 3. Top-level structure / 最上位構造

```
dumps/
└── BedWars/
    ├── 11-22-2026/
    │   ├── PlayerScripts/TS/
    │   └── ReplicatedStorage/
    └── 12-26-2026/            (newer; winter content)
        ├── PlayerScripts/TS/
        │   ├── client-sync-events.lua   (client SyncEvent registry)
        │   ├── flamework.lua            (Flamework DI bootstrap)
        │   ├── knit.lua                 (KnitClient setup)
        │   ├── components/   (19)       (blacksmith, debris, hoverboard, tnt, npc-visuals, ...)
        │   ├── controllers/  (2,699)    (see §4)
        │   ├── lib/          (20)       (network, knit-controller, block-engine, ...)
        │   ├── logger/       (2)
        │   ├── ui/           (73)
        │   └── util/         (2)
        └── ReplicatedStorage/
            ├── rbxts_include/  (835)    node_modules: @easy-games 462, @rbxts 351, @flamework 19
            └── TS/             (1,163)  shared game logic (see §5)
```

### `PlayerScripts/TS/controllers/` breakdown (12-26)
| Subdir | Files | Role |
|---|---|---|
| `game/` | 717 | In-match gameplay (bed, block, combat, items, enchant-table, scene, status-effect, ...) |
| `games/` | 662 | Per-gamemode logic — **`bedwars/` = 417** (kit = 298), plus pvp-arena, murder, tnt-wars, survival, ... |
| `global/` | 928 | Cross-cutting (locker 192, kit-shop 48, lobby-gadgets 44, inventory 29, hotbar 25, ...) |
| `lobby/` | 381 | Lobby (clan 90, custom-matches 27, locker 29, player-profile 19, ...) |
| `afk-place/` | 11 | AFK server UI |

### `game/` notable subfolders (12-26)
`items` 227, `script-editor` 44, `status-effect` 43, `match-end` 47, `scene` 38, `enchant-table` 39, `block` 26, `pregame` 19, `combat` 16, `minigame` 16, `map` 14, `locker` 15, `kill-feed` 7, `overwatch` 7, `team-buff` 6, `visualizer` 6, `disaster` 6, `golden-goose` 6, `spectate` 6, `turret` 5, `bed` 5, ...

---

## 4. Core architecture / 中核アーキテクチャ

- **Knit** (`@easy-games/knit`) — the client/server networking + controller framework. `KnitClient` / `KnitServer`; controllers extend `KnitController` (`PlayerScripts/TS/lib/knit/knit-controller.lua`). Access via `require(PlayerScripts.TS.knit).setup` and `Knit.Controllers[name]`.
- **Flamework** (`@flamework`) — DI / dependency resolution: `Flamework.resolveDependency('client/controllers/...')`.
- **rbxts (Roblox TypeScript)** — all modules compiled from TS; at runtime they use `RuntimeLib.import(script, <service>, <path...>)` to resolve requires. This is why every dump file begins with `RuntimeLib` imports.
- **`@easy-games` packages** (`ReplicatedStorage/rbxts_include/node_modules/@easy-games/`):
  `analytics-rbxts`, `block-engine`, `data-structure`, `game-core`, `glicko2`, `highlighter`, `knit`, `lobby`, `profile-service`, `sync-event`.

### Key shared files (`ReplicatedStorage/TS/`)
| File | Size | Role |
|---|---|---|
| `remotes.lua` | 109 KB | **All remote definitions + rate limits.** Imports 26 `remote-namespaces/*-remotes.lua`; `t1` table = per-remote rate limits (e.g. `ProjectileFire = 1200`, `SwordSwingMiss = 1200`). |
| `shared-sync-events.lua` | 5.6 KB | `SyncEvent.new(...)` registry (ProjectileRender, SwordChargedSwing, BedPlatingDestroyed, ...). |
| `attributes.lua` | 2.9 KB | Type-safe instance `Attribute` definitions (NpcName, TeamId, Mana, LifeForce, ...). |
| `remote-ids.lua`, `shared-constants.lua`, `timelined-*-events.lua` | tiny | ID/constant stubs. |
| `remote-namespaces/` | 26 files | Per-feature remotes (afk-place, battle-pass, clans, inventory, keys, locker, reward-crate, tournament, vehicle, ...). |

### Client SyncEvents (`PlayerScripts/TS/client-sync-events.lua`)
Registers ~60 client-side `SyncEvent`s: `PerformCombatEvent`, `FireClientProjectileEvent`, `ProjectileLaunched/Hit/Destroy/MaxCharged`, `GuidedProjectile*`, `LaunchPadUsedEvent`, `BeginProjectileTargetingEvent`, `SwitchDrillEvent`, `NewOwlTargetEvent`, `ZiplineMountEvent`, `ClientKitEquip/UnequipEvent`, `MatchEndScreen*`, `PointCaptured/Setup`, `TeamScoreChange`, `ClientStatusEffect*`, `MoveMountEvent`, `SceneLoading*`, etc.

### `PlayerScripts/TS/lib/` (core client libs)
`network.lua` (EntityDamageEventZap / EntityDeathEventZap), `knit/knit-controller.lua`, `knit/backpack-knit-controller.lua`, `knit/hand-knit-controller.lua`, `block-engine/client-block-engine.lua`, `player-cameras-module.lua`, `player-control-module.lua`, `logger.lua`, `screen-space.lua`, `wind-shake/` (+Octree), `viewport-portal-magic/`, `visualizer/`.

---

## 5. `ReplicatedStorage/TS/` shared logic (1,163 files)

Top-level feature folders (12-26), file counts:
`games` 304, `event` 41, `shared-modules` 43, `util` 34, `clan` 33, `balance` 48, `item` 18, `combat` 16, `rank` 14, `survival` 14, `block` 11, `inventory` 11, `kit` 11, `map` 10, `reward-crate` 10, `scene` 10, `ability` 8, `entity` 8, `log` 8, `match-event` 8, `achievement` 7, `animation` 7, `damage` 7, `lucky-block` 7, `mission` 7, `enchant` 6, `live-event` 6, `status-effect` 6, `vehicle` 6, `tutorial` 5, `sound` 5, `projectile` 5, `kit-contract` 5, `stateful-entity` 5, `game` 26, `remote-namespaces` 26, `items` 21, `armor-trim` 15, `http-clients` 15, `script-editor` 15, `locker` 23, ... plus root files in §4.

### `games/bedwars/` (shared BedWars logic, 304 files)
`kit` 123, `shop` 47, `items` 26, `team-upgrade` 4, `blocks` 4, `item-skin` 4, `weapons` 4, `snake-shrine-buff` 4, `stateful-entity-skin` 5, `bed-plating` 2, `bed-team-upgrade` 2, `maps` 2, `charge-shield`, `dodo-bird`, `draft`, `kit-skin` 2, `one-for-all`, `match-mechanic`, `music`, `og`, `ore-generator`, `parachute`, `point-capture` 4, `respawn` 3, `shop`, `target-dummy` 2, `traveling-merchant` 6, `winstreak-queue`, `fisherman` 7, `brewing-cauldron` 4, `dodo-bird` 5, `all-random-kit` 5, `effects` 2, `collectable-entity`, `crafting-entity`, `base-regen`, `lucky-blocks` 17, `map` 3.

### BedWars kits (`controllers/games/bedwars/kit/kits/`, ~100)
`aery, agni, airbender, alchemist, angel, archer, baker, barbarian, battery, beast, beekeeper, berserker, black-marketeer, block-kicker, blood-assassin, bountyhunter, builder, cactus, card, cat, cowgirl, dasher, davey, defender, disruptor, dragon-slayer, dragon-sword, drill, eldertree, elektra, elk-master, ember, falconer, farmer-cletus, fisherman, flagman, frosty, frosty-hammer-adetunde, gargoyle, ghost-catcher, glacial-skater, grim-reaper, hannah, hatter, ice-queen, jellyfish, luman, mage, merchant, midnight, mimic, miner, nazar, necromancer, ninja, nyoka, oasis, oil-man, owl, pigsy, pinata, pyro, queen-bee, raven, rebellion-leader, santa, scarab, sheep-herder, shielder, skeleton, slime-tamer, smoke, sorcerer, soul-broker, spearman, spider-queen, spirit-assassin, spirit-catcher, spirit-gardener, spirit-summoner, star-collector, steam-engineer, styx, summoner, sword-shield, taliyah, tinker, trapper, void-dragon, void-hunter, void-knight, void-walker, vulcan, warden, warrior, watcher, wind-walker, wizard, yeti`

---

## 6. Generation diff (11-22 → 12-26) / 世代間差分

**24 files removed, 74 added.** 12-26 is a **winter / Christmas update**:
- **Added:** Santa kit (`kit/kits/santa/*` — chimney, present-hand), Yeti (`glacial-roar-effects`), **Winter Crown** match-event (`match-event/events/winter-crown/*` — king, frostbite, beam, anchor-watch), snowboarding (`snowboarding-hud`, `winter-snowball-trail`), `winter-sky-environment-preset`, `lasers-minigame`, overwatch UI (`suspect-detections`, `overwatch-tools`), `umbra-peek-effects` (hatter).
- **Removed:** entire **PlayFab** integration (`@rbxts/playfab/*`, `@easy-games/lobby/.../playfab-*`), `remote-hash/*`, `halloween-lobby-environment`, `test-analytics-controller`.

> Implication for scripting: queue/remote/event APIs are stable across both; only seasonal kits/events and the PlayFab removal differ. / スクリプトに使う queue/remote/event APIは両世代で安定。差分は季節kit/eventとPlayFab除去のみ。

---

## 7. How to use this after deleting `dumps/` / 削除後の使い方

1. **Need a specific file?** Re-clone: `git clone https://github.com/SorenDev1/Dumps.git`, or check `docs/bedwars-dumps-filelist.txt` for the exact path.
2. **Need a remote name / rate limit?** See `remotes.lua` + `remote-namespaces/` (109 KB, authoritative).
3. **Need a controller pattern?** `PlayerScripts/TS/controllers/**` — all extend `KnitController`; resolve deps via `Flamework.resolveDependency` or `Knit.Controllers`.
4. **Need a kit's behavior?** `controllers/games/bedwars/kit/kits/<kit>/` (client) + `ReplicatedStorage/TS/games/bedwars/kit/` (shared).
5. **Cross-check with `games/` scripts:** `games/6872265039.lua` and `games/6872274481.lua` consume exactly these Knit/Flamework/remotes APIs.

---

*Index generated 2026-12-30 from local `dumps/` (9,785 files). Full path list: `docs/bedwars-dumps-filelist.txt`.*