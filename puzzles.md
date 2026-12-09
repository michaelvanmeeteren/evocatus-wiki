---
layout: default
title: "Puzzles"
---

# Puzzles in the overworld

Ten puzzles on the land of Aletheia (Chapter I). They are all solved with the harpoon. Code: `scripts/puzzles.gd`; test: `--state=puzzles`.

## Kinds

- **Constellation**: a sighting stone (a shaft of light over it shows where it is, until solved) with a stele showing a boss's sign, the same sign turning in light over a plinth beside it, and posts with crystals. Seen from the sighting stone, some posts stand exactly where the stars of the sign are; three posts are not stars. Hook the stars, each new one to one that is already burning. A wrong post puts everything out.
- **Light and shadow**: a stone floor of 6 by 6 squares. A sunstone casts a beam, mirrors turn an eighth of a turn with every tear, and crates in the way block the light (shadow). Bring the beam to the receiver. The grey post resets the floor.
- **Crates**: hook a crate and dash away; it slides toward you until it hits something. Every marked square wants a crate. Grey post = reset.
- **Drawbridge**: a walkway stands upright above the gap in the aqueduct; hook its end and pull it down.

![The Ram's constellation burns](img/pz_horn_lit.png)

*The Ram's constellation is solved: SEAL RELEASED.*

## The ten

| Puzzle | Kind | Where | Opens |
| --- | --- | --- | --- |
| horn | constellation (Ram) | west of the siege yard | the gates of [Kriton](bosses/horn.html), the Ram |
| scales | constellation (Scales) | east of the hall of the balance | the gates of [Aristides](bosses/scales.html), the Scales |
| tides | constellation (Fishes) | west of the drowned temple | the gates of [Nerea & Halia](bosses/tides.html), the Fishes |
| shell | light | east of the tide flats | the gates of [Damon](bosses/shell.html), the Crab |
| cliff | light | west of the gorge | the gates of [Aigeus](bosses/cliff.html), the Goat |
| reap | crates | west of the dead field | the gates of [Demetria](bosses/reap.html), the Maiden |
| colossus | crates | northeast of the fallen colossus | a shade on the first Evocatus |
| waystation | light | north of the western yard | a shade on Relay and those who came before you |
| spire | light | southwest of the spire | three hook rings up to the top of the spire |
| span | drawbridge | gap in the aqueduct | the bridge: cross without the air dash |

![The drawbridge over the aqueduct](img/pz_span_down.png)

*The drawbridge lies across the gap in the aqueduct.*

## Rules

- The gates of the six late bosses are shut and hung with chains until their puzzle is solved (or the boss is already defeated). Climb over the wall anyway and you wake the boss.
- RELAY explains each kind once when you come near, and reports a locked gate.
- The save remembers which puzzles are done and how the mirrors and crates stood.

## Secrets and free puzzles

A second layer, loosely after Breath of the Wild: small things set into the world, with real physics and often more than one solution. Code: `scripts/wilds.gd`; test: `--state=wilds`.

- **Physics**: crates and boulders are real bodies. Hook and tear them toward you, or push them by walking into them. Far away (more than 150 m) they sleep.
- **28 secrets** spread over Aletheia, each rewarding a shard: a ring to pull through, something rooted, a lookout, a shard high above you, something to turn, a boulder to drop, a floating mote. They are placed on free, flat spots.
- **Shards**: every five shards give 4% more harpoon reach. The save remembers them (`shards`, `wilds`).
- **Three big puzzles**, each with several solutions: a brittle wall (breaks with enough momentum: a boulder, a pendulum or yourself), a column on a plateau (pull it over and it becomes a ramp) and a lift on pressure plates (weight: crates, boulders, or you, who count for 2).
- **Four puzzle rooms** far outside the world, reached through doors in huts. I: pull from ring to ring across platforms. II: enough weight on the lift. III: roll a boulder into a socket so a bridge rises. IV: break a wall with a pendulum or a boulder. Each room ends at a coffer with three shards and a ring back out.
- Some hook rings (`far_only`) can only be caught from further than 5.5 m, so you don't stay stuck on the previous one.

![The pulled-over column as a ramp](img/wd_column.png)

*The column has been pulled off the plateau and now lies as a ramp.*

![Puzzle room I](img/wd_cell1.png)

*Puzzle room I: from ring to ring.*
