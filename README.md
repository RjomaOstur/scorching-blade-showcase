# Scorching Blade

**A turn-based pixel-art RPG set in a feudal Japan of myths and spirits. I run the project; an AI developer writes the code.**

![A battle: two heroes use the team attack Crossing Blades, then Phoenix Blaze](media/battle.gif)

I'm Atli, and this is my first game, started on 3 December 2026. I run the AI developer the way you would run a real team:
a backlog, short sprints, reviews and clear decisions.

This page shows the game and how it is made. The game's own repository is private.

## At a glance

| | |
|---|---|
| **My role** | Product owner, project manager and scrum master |
| **Developer** | Claude, Anthropic's AI model |
| **First three weeks** | 61 short sprints, from an empty project to two chapters |
| **Built with** | Godot 4.7 (GDScript), PixelLab for art and music, GitHub |
| **Status** | In development. Chapter 1 is playable from start to finish; chapter 2 is playable up to its final dungeon, which comes next |

## The game

You play Ren or Rin, the exiled heir to a shogunate. The sacred forge fire was split into six
embers, and six warlords each seized one. You have to win them back.

- **Timing matters.** Fights are turn-based, but pressing a button as a blow lands makes it hit harder, or blocks it
- **Skill pays for power.** Special moves cost Ember, and Ember comes from perfect timing
- **Every enemy asks a question.** A shield bearer has to be cracked open; a war drummer has to be beaten first
- **Companions fight with you,** and two heroes can join in a team attack

| | |
|---|---|
| ![Kiriyama village](media/village.png) | ![The village forge at dusk](media/forge.png) |
| ![The Waterfall Lake](media/waterfall.png) | ![The inn at Kasumi-juku](media/inn.png) |
| ![A rope bridge over a gorge](media/gorge.png) | ![A battle on the Cedar Stairs](media/battle.png) |

## What I did

I set the vision, scope and priorities, play-tested the builds, and approved what was merged. Three decisions that shaped the game:

**Changing the whole art style, but testing it first.** Three weeks in, I wanted bigger, smoother art. Rather than redo
everything, we rebuilt one fight and put the two versions side by side. The test showed it was an art job and not a rewrite,
so I approved it, and it was rolled out in stages: heroes, enemies, then chapter by chapter.

![The same fight in the old look and the new look](media/look-before-after.jpg)

**Making timing the heart of combat.** After a play-through I changed how special moves are paid for: Ember is now
earned by perfect timing, not by waiting. The fights were then simulated again, and the balance targets adjusted to match.

**Sending a new enemy back.** A shield-carrying enemy first appeared on the training road. I judged it too early, so it was moved
to the next area and the road stayed simple.

## How it is run

- One branch per sprint, and nothing is merged without my approval
- Every sprint ends with a report: what changed, how to test it, and what I need to decide
- Automated tests, and about a thousand simulated fights before a balance change goes in
- Review gates that lock the expensive choices early

**Read more:**
[How the project is run](docs/how-we-work.md) ·
[Sprint 52: testing a new look](docs/sprint-52-review.md) ·
[Sprint 59: new moves and rebalanced fights](docs/sprint-59-review.md)

## What's next

The dungeon and boss that finish chapter 2, and a new companion, Hana the archer.

## Credits

- Code: Claude, directed by me
- Art and music: mostly made with [PixelLab](https://www.pixellab.ai), directed by me
- Also used: the [Ninja Adventure](https://pixel-boy.itch.io/ninja-adventure-asset-pack) pack (CC0), and the fonts Munro and
  Dela Gothic One (SIL Open Font License)

© 2026 Atli. The pictures and text here are for viewing, not for reuse.
