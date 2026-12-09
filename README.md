# THE PLANNER

A Claude folder that turns one vague New Year goal into a dated plan you can start this week.

It does four things, in order, and refuses to skip ahead:

1. **Asks before it plans.** Five questions, one at a time. No plan until the answers exist.
2. **Plans for the person, not the goal.** Two people with the same goal and different lives get different plans. Capacity, money, and constraints drive the shape, not motivation.
3. **Tells the truth about what is realistic.** Every plan shows its math: hours available, hours required, and what has to shrink, move, or die to fit.
4. **Ends with three things to do this week.** Dated, sized in minutes, each with a done condition. Not "research." A thing you can finish and check off.

## How to use it

Drop this folder into a Claude project (or point Claude Code at it) and say:

> Plan my goal: [your vague goal]

Claude reads `CLAUDE.md`, then `identity.md` and `rules.md`, interviews you, and writes your plan to `plans/<your-name>-<goal>.md` using the template in `reference/plan-template.md`.

## The folder

| File | Job |
|---|---|
| `CLAUDE.md` | The map. What to read, in what order, and what to skip. |
| `identity.md` | Who the planner is and how it talks. |
| `rules.md` | The non-negotiables: interview first, capacity math, truth check, three things. |
| `examples.md` | Two people, same goal, two different plans. The proof it personalizes. |
| `reference/capacity-math.md` | How hours get counted, so the truth check is arithmetic, not vibes. |
| `reference/plan-template.md` | The exact shape every plan takes. |
| `examples/` | The two worked plans from `examples.md`, in full. |

## Built for COMP #18

Angle: launching a first side business while working full time, because that is where vague goals go to die. The interview and the math work for any goal; the examples use that one.
