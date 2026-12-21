# Enshwick mods

Mods for Enshrouded by the Enshwick team, each in its own folder and released
on its own. They run on [Enshwick](https://enshwick.com), the modding framework
and API for Enshrouded.

[![Coverage](https://codecov.io/gh/enshwick/mods/graph/badge.svg)](https://codecov.io/gh/enshwick/mods)

## Enshwick is taking a long nap

1.0 is done, and it's the last release for now. Enshwick was built with a lot
of care: a stable ABI, typed APIs generated from the game itself, and mods
that keep working on patch day. Polish and engineering were the whole point.

But right now I don't see enough demand to justify keeping a whole platform
running, so I'm putting it to bed. If you need mods today, check out
[Kiln](https://github.com/frostdev-ops/kiln),
[EMF](https://github.com/matenm/emf-enshrouded) and
[ShroudForge](https://github.com/bonsaibauer/shroudforge): their authors are
actively building them and they move fast. If enough people show up asking
for Enshwick, I'll happily wake it up.

Until then, the code is [MIT](LICENSE): take it, fork it, build something
cool on it. The repositories stay open.

For Enshwick 1.0, the Enshwick team releases one mod:
[Admin Tools](admin-tools/README.md), in an archive of its own. The other mods
stay in this repository. Each mod has a page on
[enshwick.com](https://enshwick.com). The page says what the mod changes and
links its archive when the mod has a release.

<!--
Admin Tools' line in the table is its English line in src/data/mods.json of
enshwick/docs, which the site's front page shows. Change it there first. The
other lines are kept here by hand.
-->

| Mod | What it does |
| --- | --- |
| [Admin Tools](admin-tools/README.md) | Server admins manage players and the world from the game. |
| [Area Loot](area-loot/README.md) | Loot one corpse, take the loot of the enemies nearby. |
| [Better Altars](better-altars/README.md) | More Flame Altars, zones that grow together. |
| [Build Camera](build-camera/README.md) | The flying build camera, without the skill. |
| [Game Rates](game-rates/README.md) | Set how much recipes, loot and experience give. |
| [Map Markers](map-markers/README.md) | Loot chests and resources around you, on your map. |
| [Optimizer](optimizer/README.md) | Less CPU for a dedicated server. |
| [Personal Safes](personal-safes/README.md) | A chest for its owner and the players they allow. |
| [Shared Experience](shared-experience/README.md) | All players stay on the same level. |
| [Survivors per Altar](survivors-per-altar/README.md) | A copy of each survivor at every Flame Altar. |

[`devtools/`](devtools/README.md) holds the developer mods, which never ship
to players.

Each folder keeps the history of the repository it came from. Licensed under
[MIT](LICENSE).
