# MapleStory WZ dumps

JSON dumps of MapleStory client data files (`Data/*.wz` and `Data/Packs/*.ms`), one JSON file per `.img`.

## Layout

```
<server>/<client version>-<dump date>/<wz path>/<name>.img.json
```

| Folder | Server | Client version | Dumped |
|---|---|---|---|
| `classic/1.1.0.0-20261030` | MapleStory Classic World | 1.1.0.0 | 2026-10-30 (no canvas properties) |
| `classic/1.1.0.0-20261108` | MapleStory Classic World | 1.1.0.0 | 2026-11-08 |
| `classic/1.1.0.0-20261118` | MapleStory Classic World | 1.1.0.0 (after the 2026-11-18 patch; exe version unchanged) | 2026-11-18 |
| `classic/1.1.0.0-20261124` | MapleStory Classic World | 1.1.0.0 (after the 2026-11-24 minipatch; exe version unchanged) | 2026-11-24 |
| `classic/1.1.0.0-20261209` | MapleStory Classic World | 1.1.0.0 (after the 2026-12-09 patch; exe version unchanged) | 2026-12-09 |
| `classic/1.1.0.0-20261217` | MapleStory Classic World | 1.1.0.0 (after the 2026-12-17 patch; exe version unchanged; `changes_vs_1.1.0.0-20261209.txt` lists what changed: spawns on training maps, one new map) | 2026-12-17 |
| `gms/v272-20261121` | Global MapleStory | 8.272.3.0 (v272) | 2026-11-21 |
| `gms/v272-20261207` | Global MapleStory | 8.272.4.0 (after the 2026-12-03 patch; `Data/` unchanged, changes are in the new hotfix file, see below) | 2026-12-07 |
| `gms/v273-20261217` | Global MapleStory | v273 (WZ version 273, after the 2026-12-17 update; `changes_vs_v272-20261207.txt` lists new, changed and removed images; the hotfix `Data.wz` was not updated, so it is not repeated here) | 2026-12-17 |

Each version folder has a `dump_log.txt` listing every source file, its WZ version and how many images were read.

## What's in it

- Every property tree except graphics and sound. These folders are skipped: `_Canvas`, `Character/Hair`, `Character/Face`, `Effect`, `UI`, `Sound`, `Morph`, `Map/Back`, `Map/Obj`, `Map/Tile`.
- Canvas nodes are kept as `{"_canvas": true, ...}` with their properties (`origin`, `lt`, `rb`, `delay`, ...) but no
  pixels; sound nodes as `{"_sound": true}`. The 2026-10-30 Classic dump has no canvas properties.
- Map files hold `info`, `foothold`, `ladderRope`, `portal`, `life`, `reactor`, `seat`, `miniMap` and the rest.

## Hotfix file (`_hotfix/`)

Since 8.272.4.0 the GMS client ships a `Data.wz` next to `MapleStory.exe`. It is not a PKG1 archive but a single
property image whose top-level keys are full WZ paths (`Mob\9602789.img\info\exp`, ...); the client lays each one
over the base data. `gms/v272-20261207/_hotfix/Data.wz.json` is that file (268 paths); canvas nodes in it carry a
`_hash` instead of an `_outlink`. `changes_vs_v272-20261121.txt` compares each path with the previous dump.

## Known gaps

`gms/v272-20261121`, `gms/v272-20261207` and `gms/v273-20261217`: 5 images failed to parse (string blocks of an unknown type):
`Mob/BossPattern/BalanceSettings/BalanceSettings_BossBellona.img`, `BalanceSettings_BossMaerin.img`,
`Mob/BossPattern/PatternPreset.img`, `Skill/Recipe_9200.img`, `Skill/Recipe_9201.img`. `Etc/Script/Script_000.wz` (no known WZ version) is not dumped in any GMS folder.

## Notice

MapleStory and its game data are © NEXON. This repository is an unofficial reference for players and tool makers and
is not affiliated with or endorsed by NEXON.
