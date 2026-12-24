# Sprint 59 review: new moves, team attacks, and chapter 2's fights

> A real sprint report, copied as it was written by the AI developer (Claude) for the product owner (me). Branch and file
> names refer to the private game repository.

Branch: `sprint-59-moves` (on top of `sprint-58-foes`).

**How to test:** title screen, "Chapter 2". Ren and Kaito start at level 7 with Twin Swallows, Dragon Fang and
Crossing Blades. The rest arrives after the Cedar Stairs (level 8). In chapter 1, Twin Swallows comes after Kaito's duel.

![](../media/team-attacks.jpg)

## The new moves

| Move | Who | When | Ember | What it does |
|---|---|---|---|---|
| **Twin Swallows** | Ren / Rin | Level 6 | 1 | Two cuts, **each with its own press**. Each breaks a Sword seal. Both Perfect: the Ember comes back |
| **Moon Tide** | Ren / Rin | Level 8 | 1 | A great wave through every foe. Washes away the war drum's beat; strong against fire yokai |
| **Dragon Fang** | Kaito | Level 7 | 1 | A thrust straight through any shield, which breaks. Breaks a Sword seal |
| **Crossing Blades** | Both | From the first fight together | 2 | One foe: the hero's cut, then Kaito's thrust. Breaks every seal |
| **Gale Wheel** | Both | Level 8 | 2 | Every foe, twice: the hero's wind, then Kaito's sweep. Breaks Wind seals, cracks shields |

![](../media/new-moves.jpg)

**How team attacks work:** they are written in gold on either hero's menu while neither has acted this round. They
take both turns, and there are two presses. The first time, the two of them explain it in two lines.

New art: five animations (Ren 2, Rin 2, Kaito 1; end pose drawn first, so nobody turns to the camera), a great wave in
the woodblock style, a golden cross-cut, a piercing thrust, and the sound of a breaker. About 85 PixelLab generations.

## Chapter 2's ordinary fights

They were too easy for two (noted in Sprints 49-51). The Hawk now has his own, stronger versions of Sprint 58's men.

| Fight | Before | Now | No timing | Half timed |
|---|---|---|---|---|
| Cedar Stairs 1 | Archer, 2 Samurai | Archer, Samurai, Shieldman | 83% | 100% |
| Cedar Stairs 2 | 2 Archers, Samurai | Samurai, Archer, Drummer | 92% | 100% |
| Cedar Stairs 3 | 3 Archers | 2 Archers, Shieldman | 90% | 100% |
| Windy Ridge | 2 Archers, Samurai | Ronin, Archer, Temple Monk | 86% | 100% |
| Steaming Valley | 2 Archers, Samurai | Ronin, Archer, Shieldman | 78% | 100% |

(1000 simulated fights each. Timing half the presses, the pair ends with about two thirds of their HP, like chapter 1.)
The Karasu-tengu and the Yamauba are unchanged.

## Good to know

- Chapter 2's maps and its three own foes (Hawk Archer, Karasu-tengu, Yamauba) are still in the old art.
- Hana gets no new move yet: she joins in a later chapter.

## Your decisions

1. **Twin Swallows' second press:** is the gap between the two cuts right, or too quick?
2. **Team attacks:** do they feel worth both turns and 2 Ember?
