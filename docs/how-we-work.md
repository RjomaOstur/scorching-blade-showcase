# How the project is run

One person and one AI developer, run like a small product team.

## Roles

| Who | Does |
|---|---|
| **Atli** | Product owner, project manager and scrum master: vision, priorities, scope, play-testing, approval |
| **Claude** (Anthropic's AI model) | Developer: code, tests, asset pipeline, and a written report for every sprint |

## The rhythm

1. **Morning, a couple of minutes:** I set the priorities.
2. **During the day:** the developer fixes yesterday's feedback first, then builds the queued sprints and tests them.
3. **Evening:** I play the new version with a checklist and send feedback as a numbered list.

Sprints are small, about a day's work or less, so a wrong turn is cheap.

## The rules that keep it under control

- **One branch per sprint.** Nothing reaches `main` until I say "merge".
- **Every sprint ends with a report:** what changed, how to test it, pictures, and the decisions that need me.
- **Tests must pass first.** Four automated suites cover the battle rules, the world, the timing of button presses and the sound.
- **Balance is simulated.** A changed fight is played about a thousand times by the computer before it goes into the game.
- **The report says what was not checked,** so I know where to look.
- **Decisions are written down** in the document they belong to, so they aren't taken twice.

## Look-and-feel gates

Expensive choices are locked at a gate, before a lot of work is built on top of them.

| Gate | What it locks | Status |
|---|---|---|
| 1 | Battle formation, frame sizes, battle layout | Passed 4 December 2026 |
| 2 | Interface style and font | Passed |
| 3 | Palette, lighting, atmosphere, final battle layout | Locked 8 December 2026 |

On 23 December I reopened the art style, which Gate 3 had settled. It started as a test on a single fight, so I could
compare both looks before committing: see the [Sprint 52 report](sprint-52-review.md).
