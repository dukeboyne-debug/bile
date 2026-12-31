# Bile — Design Doc

*Living document. Last updated Dec 30, 2026 (live build: v5.6).*
*Play: https://dukeboyne-debug.github.io/bile/*

## What Bile is
A physics-based, top-down axe-and-shield arena fighter. It's an homage to *The Bilestoad* (1982–83, Apple II) that captures its spirit without copying it: our own names, art, lore, discs and portals. It also tips its hat to *Warrior* (1979, Vectorbeam, by Tim Skelly), the top-down vector sword duel where knights knock each other into pits, and *Die by the Sword* (1998, Treyarch), whose physics-driven sword arm carried the Bilestoad idea forward.

**End goal:** VR, where your hands hold the weapon and shield. **Step one:** a 2D game that runs in the browser, on phone, iPad and controller.

## Core rules (the soul of the game)
- **It's a duel between heroes.** You against a strong rival hero, later a real human player. New heroes come in gradually.
- **Reality breaks down.** Early rounds feel like the original. Deeper in, the simulation gets weirder and glitchier. Generic AI factions arrive late, with no explanation: slowly at first, then fast. They're weaker, fight everyone including each other, and can use weapons and discs.
- **No HUD information, like Hunt: Showdown.** No enemy counts, labels, weapon names, radar, speed meters or pop-up text *(cleaned up in v5.6: speed shows on the weapon motion streak, heals use sound + flash)*. Everything is learned through play, sound and sight.
- **Physics first.** Inertia, knockback, shoving and bouncing are the fun. Damage comes from how fast the edge is moving. Walls, trees and rocks block weapons so blades cannot hit through obstacles *(built in v5.6)*.
- **Sound is information.** Everything is directional and gets louder as it gets closer, so you can find discs, portals and fights by ear.
- **Simple and fair.** Nothing to buy, no leveling, no upgrades. Not a mob shooter.
- **Surprises.** Weapons, fighters and strange regions are discovered, not announced. Rare finds should feel cool.

## Rounds
- Rounds 1–2 are axe only. New weapons unlock along the way: sword at round 3, daggers and sickle at 4, flail at 5, battle axe, zweihander and maul at 6, lance at 7 *(battle axe added in v5.6)*.
- You keep your weapon when you win or escape. Dying sends you back to round 1 with an axe.
- Enemy count ramps slowly, then steeply, capped at 12, with toughness rising after that.
- Strange islands show up occasionally from round 4 on.

## Weapons
| Weapon | Hands | Role |
|---|---|---|
| One-handed axe | 1 + shield | Starter. Small crescent double blades. Fast, like the dueling sword. *(built in v5.6)* |
| Two-handed battle axe | 2 | Classic big labrys double-bladed axe with a ~15% longer haft. Slow and destructive. Rare find at round 6+. *(built in v5.6)* |
| Dueling sword | 1 + shield | A blend: swing or stab. ~10% shorter blade with full arm extension on thrust. *(built in v5.6)* |
| Daggers | 2 (twin) | Pure thrust: wait for a gap and punch through it. Speed demon (+15% walking speed). Full stick push extends arm fully. *(built in v5.6)* |
| Sickle | 1 + shield | Hooks around shields and yanks riders off discs. |
| Flail | 1 + shield | Whirlwind. Wraps around shields and staggers briefly on a hit. Cracks shields (two solid hits to break), never one-shots them. *(built in v5.6)* |
| Maul | 2 | Devastating and slow. A clean hit knocks targets back several body-lengths into water, pits or lava. A whiffed swing is hard to recover from. *(built in v5.6)* |
| Zweihander | 2 | A sweeper and basher with a weak stab by design. Shines on a disc. |
| Lance | 1 + shield | A disc weapon. |

- Walking speed modifiers *(built in v5.6)*: daggers +15%; heavy weapons (two-handed battle axe, maul, zweihander, lance) -10%. No wound slowdown.
- Two-handed weapons get much slower and weaker after losing an arm *(built in v5.6)*.
- Arc swings: the elbow leads with the weapon trailing the wrist, the arm is fully straight out front, then the elbow bends the other way as it comes around. Mirrored for the other direction, so a full 360 never looks broken.
- Thrusts *(built in v5.6)*: with the stick at neutral the blade stays close to your body; pushed all the way out, your arm goes fully straight (sword and daggers; zweihander stab unchanged).
- Spinning your body while you swing adds speed and damage. That's intentional physics, not a charge meter.

## Shield
- A shallow curved plank seen edge-on, blocking only from the front.
- Holding shield puts it across your front. Attacking swings it out to the side and leaves you open.
- Light weapons and glancing hits only knock it aside for a moment; a glance never breaks it *(built in v5.6)*.
- Only a full-power, square hit from the maul busts it in one blow *(built in v5.6)*.
- A solid hit from the flail, zweihander or two-handed battle axe cracks it, and a second solid hit within ~2 seconds breaks it. Back off and the crack heals *(built in v5.6)*.

## Discs
- Rare and worth fighting over *(built in v5.6)*: always 2 blue, adding 1 yellow at round 5+ and 1 red at round 10+, never more than 4.
- On a disc everyone moves at the same speed; weapon and wound slowdowns don't apply *(built in v5.6)*.
- Jump off or get knocked off and the disc keeps sliding on its momentum until friction stops it *(built in v5.6)*.
- A solid hit from someone on foot can knock a rider off. The sickle is best at it *(built in v5.6)*.
- Weapons and heal kits can only be picked up on foot. Riding over one plays a subtle dull "nope" sound *(built in v5.6)*.
- Lava kills a disc rider instantly; the disc keeps flying on its course, riderless *(built in v5.6)*.
- A small pointer on the rim shows where the rider is steering, replacing the old ID pips *(built in v5.6)*.
- Over water at speed, a disc kicks up a white rooster-tail spray behind it that grows with speed, plus a hiss *(built in v5.6)*.

## Portal
- One per map. It pushes everything away instead of pulling things in, with outward-flowing visuals *(built in v5.6)*.
- On foot, the push grows as you get close, so the last couple of body-lengths are a struggle, though still reachable (including for escaping AI) *(built in v5.6)*.
- A disc that hits it is bounced away hard and the rider is thrown. You escape on foot *(built in v5.6)*.

## Wounds
- No bleed-out timer, because running away bloody is fun.
- No slowdown when badly wounded (adrenaline), so a near-dead fighter who reaches a heal kit can turn and win. Badly wounded fighters leave a heavier blood trail.
- 2–3 heal kits per map. Kits can be smashed in 3 solid hits, with visible cracking and a breaking sound; AI rarely does it *(built in v5.6)*.

## Terrain
- Procedural islands with beach, forest, rocks, pits, lava, caverns and castle courtyards. Trees and walls can be chopped.
- Procedural rocks with irregular shaded outlines and trees with overlapping leafy canopies in mixed greens (no center dot), sometimes clustered in dense choppable groves that act as walls *(built in v5.6)*.
- Trees, buildings and lava give people on foot a refuge from disc riders.
- Strange regions every couple of playthroughs: maze, inland seas, pit fields, and more.

## Controls
- Twin sticks: left stick moves, right stick works the weapon. Hold shield; tap shield to bash.
- PS4/PS5 controller: L1 or L2 for shield. Options pauses *(built in v5.6)*. L3 no longer mutes; use the on-screen speaker button *(built in v5.6)*.
- Small on-screen pause button beside the speaker button *(built in v5.6)*.
- Test links: `?round=N`, `?weapon=axe|battleaxe|sword|daggers|sickle|flail|maul|zweihander|lance`, `?safe=1`, and `?god=1` *(built in v5.6)*.

## Queued for the next build (not built yet)
- **Disc camera:** while riding, the camera zooms out noticeably further (you're elevated and see more), scaling up with speed so a fast joust shows the whole approach and the enemy's direction, then pushes in as you close. The rest of the camera rules stay.
- **Heal kit respawn:** a used or smashed kit respawns about 60 s later in a different spot, with a map-wide directional sound cue, so there's always a way to fight your way back.
- **Inland water:** ponds and lakes are a regular feature of normal islands (not only the strange inland-seas islands). Most ponds are wadeable shallows, like the shoreline: you can walk and fight in them, but slowly, and you don't drown. Some have a deep middle, and only deep water drowns you. Shallows are light, clear water and deep is dark blue, so the difference is visible. Riders skim over and throw spray.
- **Idle sound beacons:** unridden discs hum quietly in their own voice (blue a soft drone, yellow a faint electric whine, red a low growl); heal kits give off a very quiet, occasional shimmer or chime. All positional with short range, so you find them by ear when nearby.
- **Disc altars:** discs spawn resting on a small stone dais with a faint glowing ring, planted by the system. Once the disc is taken the altar stays empty, a cue that someone has it.
- **Mechanics ladder:** introduce one mechanic at a time. Rounds 1–3 have no discs. Round 4 brings a single blue disc, a mystery with no explanation. Round 6 brings 2 blue discs for jousting, round 8 adds a yellow, and round 10 adds a red (max 4). Weapon unlocks stay as they are. Heal kits, portal and hazards should ramp gradually too.
*(Empty — all v5.6 items built.)*

## Later ideas
- **Vector arena (Warrior throwback):** a rare arena where the simulation glitches into a 1979 vector style: black floor, glowing line art, two pits, same physics underneath. Homage to the style only, not Warrior's exact art or layout.
- **Structures build (next after the queued list):** buildings designed as whole objects, then dropped in at a random angle: ring arena, symmetrical keep, ruined town, pillared cloister, rotated maze. Arenas and courtyards can have shallow fountains you can fight in at a slow wade. Man-made stone breaks and natural rock doesn't, and they look different.
- Tundra ice and frozen sea.
- Archipelago maps you can only cross by disc.
- Early-round homage look: flowers, an irregular grid, older colors.
- AI factions; fire pits with wind-blown smoke; nightmare-war filth deep in.
- Web multiplayer: players hunt each other while weak AI are a nuisance.
