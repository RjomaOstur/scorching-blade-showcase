# Sprint 52 review: the look test

> A real sprint report, copied as it was written by the AI developer (Claude) for the product owner (me). Branch and file
> names refer to the private game repository.

Branch: `look-test-hd` (from `chapter-2`). One fight in the style of the owner's kami_tactics demo, to compare
with the game's own look. Nothing in the game itself changes.

**How to test:** title menu, **Look test**. Walk up to the samurai. When the fight ends (won or lost) choose
"Fight again", "The same fight in the game's own look" or "Back to the title". It never writes your save.
It is made for 1920x1080: the window grows to that, or fills the screen, and goes back afterwards.

![](../media/look-before-after.jpg)

*Left: the game's own look. Right: the new look. The same yard, places, battle rules and menus.*

| What | How |
|---|---|
| **Ren** | The demo's hero. New battle animations facing the foe: breathing, strike, fire strike, block, hurt, fall. He walks four ways (the demo has no diagonals) |
| **The samurai** | The demo's spearman: breathing, thrust, heavy chop, hurt, fall |
| **The yard** | The demo's flagstones, lanterns, torii, bamboo, guardian dogs and barrels, plus a dojo wall, straw posts and a spear rack |
| **Made by code** | The ground as one painted picture (each flagstone its own tone, moss, leaves), the taller wall, the three slash effects, the light |
| **The battle** | The real one: same rules, timing, menus, camera |

![](../media/look-test-new.jpg)
![](../media/look-test-moves.jpg)

**What we learned**
- The bigger art fits the game as it is: pictures are drawn at 8/15 size on the map, so positions, speeds,
  reaches, menus and rules stay. A switch is an art job, not a rewrite, and can go map by map.
- PixelLab: about 55 generations for two fighters' battle animations and three props (walks, breathing on the
  map and the other props came from the demo).
- The bigger art is even at 1080p, 1440p and 4K. In a 720p window it is drawn smaller.

**Not done, on purpose:** Ren's portrait in the banner is still the old one; Gale Slash uses the same swing
as Quick Slash, and Phoenix Blaze the same as Flaming Sheath; the target ring and sparks are the old, coarser ones.

All four test suites pass. Built by `tools/make_hd_art.py`; sources in `art_sources/pixellab/hd/`.
