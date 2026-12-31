# Bile — Design Doc

*Living document. Last updated Dec 30, 2026 (live build: v5.5).*
*Play: https://dukeboyne-debug.github.io/bile/*

## What Bile is
A physics-based, top-down axe-and-shield arena fighter. It's an homage to *The Bilestoad* (1982–83, Apple II) that captures its spirit without copying it: our own names, art, lore, discs and portals.

**End goal:** VR, where your hands hold the weapon and shield. **Step one:** a 2D game that runs in the browser, on phone, iPad and controller.

## Core rules (the soul of the game)
- **It's a duel between heroes.** You against a strong rival hero, later a real human player. New heroes come in gradually.
- **Reality breaks down.** Early rounds feel like the original. Deeper in, the simulation gets weirder and glitchier. Generic AI factions arrive late, with no explanation: slowly at first, then fast. They're weaker, fight everyone including each other, and can use weapons and discs.
- **No HUD information, like Hunt: Showdown.** No enemy counts, labels, weapon names, radar or meters. Everything is learned through play, sound and sight.
- **Physics first.** Inertia, knockback, shoving and bouncing are the fun. Damage comes from how fast the edge is moving.
- **Sound is information.** Everything is directional and gets louder as it gets closer, so you can find discs, portals and fights by ear.
- **Simple and fair.** Nothing to buy, no leveling, no upgrades. Not a mob shooter.
- **Surprises.** Weapons, fighters and strange regions are discovered, not announced. Rare finds should feel cool.

## Rounds
- Rounds 1–2 are axe only. New weapons unlock along the way: sword at round 3, daggers and sickle at 4, flail at 5, zweihander and maul at 6, lance at 7.
- You keep your weapon when you win or escape. Dying sends you back to round 1 with an axe.
- Enemy count ramps slowly, then steeply, capped at 12, with toughness rising after that.
- Strange islands show up occasionally from round 4 on.

## Weapons
| Weapon | Hands | Role |
|---|---|---|
| One-handed axe | 1 + shield | Starter. Small crescent double blades. Fast, like the dueling sword. *(new design queued)* |
| Two-handed battle axe | 2 | Today's big double-bladed axe with a slightly longer haft. Slow and destructive. Rare find. *(queued)* |
| Dueling sword | 1 + shield | A blend: swing or stab. About 10% shorter than today, trading reach to the zweihander for a real thrust with full arm extension. |
| Daggers | 2 (twin) | Pure thrust: wait for a gap and punch through it. Speed demon (+15% walking speed). Full reach turns them into a blender. Gets behind people. |
| Sickle | 1 + shield | Hooks around shields and yanks riders off discs. |
| Flail | 1 + shield | Whirlwind. Wraps around shields and staggers on a hit. Cracks shields (two solid hits to break), never one-shots them. |
| Maul | 2 | Devastating and slow. A clean hit knocks people back into water, pits or lava. A miss leaves you wide open. |
| Zweihander | 2 | A sweeper and basher with a weak stab by design. Shines on a disc. |
| Lance | 1 + shield | A disc weapon. |

- Heavy weapons (two-handed axe, maul, zweihander, lance) slow your walking by 10%.
- A two-handed weapon gets much slower and weaker after you lose an arm.
- Arc swings: the elbow leads with the weapon trailing the wrist, the arm is fully straight out front, then the elbow bends the other way as it comes around. Mirrored for the other direction, so a full 360 never looks broken.
- Thrusts: with the stick at neutral the blade stays close to your body; pushed all the way out, your arm goes fully straight.
- Spinning your body while you swing adds speed and damage. That's intentional physics, not a charge meter.

## Shield
- A shallow curved plank seen edge-on, blocking only from the front.
- Holding shield puts it across your front. Attacking swings it out to the side and leaves you open.
- Light weapons and glancing hits only knock it aside for a moment; a glance never breaks it.
- Only a full-power, square hit from the maul busts it in one blow.
- A solid hit from the flail, zweihander or two-handed axe cracks it, and a second solid hit within about 2 seconds breaks it. Back off and the crack heals.

## Discs
- Rare and worth fighting over: always 2 blue for jousting, then yellow, then red at higher rounds. Never more than 4.
- On a disc everyone moves at the same speed; weapon and wound slowdowns don't apply.
- Jump off or get knocked off and the disc keeps sliding until it stops, so you have to chase it down.
- A solid hit from someone on foot can knock a rider off. The sickle is best at it.
- Weapons and heal kits can only be picked up on foot. Riding over one plays a subtle "nope" sound (a dull buzz or hollow clunk), so players learn they have to get off.
- Lava kills a disc rider instantly; the disc doesn't care and keeps flying on its course, riderless. Lava fields are a refuge from disc riders.
- A small pointer on the rim shows where the rider is steering.
- Over water at speed, a disc kicks up a rooster tail of spray behind it, like a jet skimming the sea.

## Portal
- One per map. It pushes everything away instead of pulling things in.
- On foot, the push grows as you get close, so the last steps are the hardest and you may have to turn and fight.
- A disc that hits it is bounced away hard and the rider is thrown. You escape on foot.

## Wounds
- No bleed-out timer, because running away bloody is fun.
- No slowdown when badly wounded (adrenaline), so a near-dead fighter who reaches a heal kit can turn and win. Badly wounded fighters leave a heavier blood trail.
- 2–3 heal kits per map. Kits can be smashed as a denial move: about 3 solid hits, with visible cracking and a breaking sound. The AI rarely does it.

## Terrain
- Procedural islands with beach, forest, rocks, pits, lava, caverns and castle courtyards. Trees and walls can be chopped.
- Trees, buildings and lava give people on foot a refuge from disc riders.
- **Tundra ice:** big patches with almost no traction. You can turn but barely change direction, though you can still fight with good timing. Frozen sea along the coast: get knocked off the edge and you drown.
- Strange regions every couple of playthroughs: maze, inland seas, pit fields, and more.

## Controls
- Twin sticks: left stick moves, right stick works the weapon. Hold shield; tap shield to bash.
- PS4/PS5 controller: L1 or L2 for shield. Options will pause *(queued)*. Clicking the left stick will no longer mute *(queued)*.
- Test links: `?round=N`, `?weapon=axe|sword|daggers|sickle|flail|maul|zweihander|lance`, and `?god=1` *(queued)*.

## Queued for the next build (not built yet)
0. **Bug fix first:** walls, trees and rocks block weapons. No hitting people through walls.
1. Shield: a full-power maul hit busts it in one blow; flail, zweihander and big axe crack it and need two solid hits, glances never break it, and cracks heal; flail stagger; maul knockback.
2. Two-handed weapons weaken after losing an arm.
3. New one-handed axe; today's axe becomes the two-handed battle axe.
4. Full thrust extension for the sword and daggers; dueling sword blade about 10% shorter.
5. Walking speed changes from weapons (no wound slowdown); discs equalize.
6. Disc rules: max 4 (2 blue + yellow + red), sliding after dismount, on-foot knock-offs, on-foot pickups, instant death for riders over lava, steering pointer.
7. Portal pushes everything away.
8. HUD cleanup: remove the tip-speed meter (show speed on the weapon instead), the pop-up text and the disc dots.
9. Pause button, god mode test link, no mute on the left stick.
10. Disc rooster tail: a spray of white water behind discs over water that grows with speed, plus a hiss.
11. Procedural rocks and trees: rocks get random irregular outlines with shading; trees get canopies of overlapping leafy blobs in mixed greens (the red dot goes), and sometimes grow in dense groves that act as natural, choppable walls.
12. Breakable heal kits (about 3 hits, visible damage, a sound; AI rarely smashes them).

## Later ideas
- **Structures build (next after the queued list):** buildings designed as whole objects, then dropped in at a random angle: ring arena, symmetrical keep, ruined town, pillared cloister, rotated maze. Man-made stone breaks and natural rock doesn't, and they look different.
- Tundra ice and frozen sea.
- Archipelago maps you can only cross by disc.
- Early-round homage look: flowers, an irregular grid, older colors.
- AI factions; fire pits with wind-blown smoke; nightmare-war filth deep in.
- Web multiplayer: players hunt each other while weak AI are a nuisance.
