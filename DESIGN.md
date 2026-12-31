# Bile — Design Doc

*Living document. Last updated Dec 30, 2026 (live build: v5.9.3).*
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
- Homage rounds 1–2 *(built in v5.9)*: a bright Apple II-style green field with a grid of straight horizontal and vertical lines with uneven spacing *(v5.9.2)* and tiny flowers. The earlier wild warped grid is retained for later homage zones. No pits, lava, inland ponds, or obstructions. Since v5.9.3, these rounds are rectangular arenas with hard, impassable borders and solid black outside; there is no ocean or surf. Round 1 is small and has a fixed layout every run; round 2 is a bit bigger and procedural, with rare subtle visual and musical glitches. The portal slow zone is smaller to fit these arenas. Normal generation resumes at round 3. Explicit `?weird=` test links still generate the requested strange island.
- Music *(built in v5.9)*: quiet, soft sine-wave arrangements of Für Elise in round 1 and In the Hall of the Mountain King in round 2. The music loops while no opponent is near and fades out as one approaches. Since v5.9.2, both pieces are one octave lower, with gentle attacks and releases; Für Elise plays at one-third of its previous tempo as a slow funeral dirge, while Mountain King keeps its tempo. No music from round 3 on; mute and pause are respected.

## Fighters
- Every enemy hero has a unique vibrant armor colorway with a contrasting accent on the shoulders and helmet, chosen from curated pairs. The player's scarlet is reserved *(built in v5.9)*.
- Every fighter wears a simple helmet. The head turns quickly toward the aim or look direction, and the rendered body follows more slowly; this is visual only *(built in v5.9)*. The helmet is the head; no separate head circle is drawn beneath it *(fixed in v5.9.1)*.
- Decapitation *(built in v5.9.1)*: the head and knocked-off helmet fall as two separate pieces. The neck shoots weakening heartbeat-pulsed arterial jets for a few seconds, leaving splatter and a big red pool. Cartoon bloodbath with bounded particles.
- Blood staining *(built in v5.9.1)*: hits splatter nearby fighters, and stains fade slowly. Arterial spray drenches everyone nearby, with the killer soaked the most. Helmet and shoulder colorways remain faintly readable.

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
- Rare and worth fighting over. Mechanics ladder *(built in v5.7)*: no discs in rounds 1–3, 1 blue at round 4, 2 blue at round 6, plus 1 yellow at round 8 and 1 red at round 10, never more than 4. Weapon unlocks are unchanged.
- On a disc everyone moves at the same speed; weapon and wound slowdowns don't apply *(built in v5.6)*.
- Jump off or get knocked off and the disc keeps sliding on its momentum until friction stops it *(built in v5.6)*.
- A solid hit from someone on foot can knock a rider off. The sickle is best at it *(built in v5.6)*.
- Weapons and heal kits can only be picked up on foot. Riding over one plays a subtle dull "nope" sound *(built in v5.6)*.
- Lava kills a disc rider instantly; the disc keeps flying on its course, riderless *(built in v5.6)*. AI riders look ahead according to their speed and steer away from lava, though momentum can still carry one in *(built in v5.8)*.
- The steering pointer is part of the disc's outer rim and matches its color. The disc has its own facing, which turns smoothly and quickly toward the steering direction independently of its sliding momentum, for both the player and AI *(built in v5.9)*.
- Over water at speed, a disc kicks up a white rooster-tail spray behind it that grows with speed, plus a hiss *(built in v5.6)*. Riders also skim over inland ponds and throw the same spray.
- Disc altars *(built in v5.7)*: each disc spawns on a small stone dais with a faint glowing ring. Once the disc is taken, the altar stays empty.
- Disc camera *(built in v5.7)*: while riding, the camera zooms out noticeably further, more so at speed, so a fast joust shows the approach and the other rider's direction, then pushes back in as riders close. Other camera rules stay.
- Idle sound beacons *(built in v5.7)*: unridden discs, on their altars or loose, hum quietly in their tier's voice (blue a soft drone, yellow a faint electric whine, red a low growl). Positional and short range.

## Portal
- One per map. It pushes everything away instead of pulling things in, with outward-flowing visuals *(built in v5.6)*.
- On foot, the portal's slow zone is 30 units in radius, three times its previous size (capped on very small maps). Walking slows and the outward push grows steeply toward the center; a determined straight push from the edge takes about 10 s. It remains reachable on foot, including for escaping AI, and fighting is still allowed *(built in v5.8)*.
- The zone has haze and warping visuals starting at its edge, along with a lower sound, all growing stronger toward the center. Nothing labels or hints that it is the exit *(built in v5.8)*.
- After being open for a random 60–120 s, the portal closes for 3 s and reopens on reachable dry ground elsewhere, away from fighters, with a deep map-wide directional sound at closing and reopening *(built in v5.8)*.
- A disc that hits it is bounced away hard and the rider is thrown. You escape on foot *(built in v5.6)*.

## Wounds
- No bleed-out timer, because running away bloody is fun.
- No slowdown when badly wounded (adrenaline), so a near-dead fighter who reaches a heal kit can turn and win. Badly wounded fighters leave a heavier blood trail.
- 2–3 heal kits per map. Kits can be smashed in 3 solid hits, with visible cracking and a breaking sound; AI rarely does it *(built in v5.6)*.
- A used or smashed kit respawns about 60 s later at a different valid spot, with a map-wide directional sound cue *(built in v5.7)*.
- Heal kits give off a very quiet, occasional shimmer, positional and short range *(built in v5.7)*.

## Terrain
- Procedural islands with beach, forest, rocks, pits, lava, caverns and castle courtyards. Trees and walls can be chopped.
- Procedural rocks with irregular shaded outlines and trees with overlapping leafy canopies in mixed greens (no center dot), sometimes clustered in dense choppable groves that act as walls *(built in v5.6)*.
- Trees, buildings and lava give people on foot a refuge from disc riders.
- Tiny decorative flowers are scattered on meadow and green ground and baked into the cached terrain *(built in v5.9)*.
- Lava only forms in rocky, desert, or cavern regions and stays away from water. Pits favor rocky regions and castle ruins. From round 8, every island has a rocky or desert region. About 1 in 10 seeded maps from round 3 on is an anomaly that breaks a hazard rule *(built in v5.9)*.
- Strange regions every couple of playthroughs: maze, inland seas, pit fields, and more.
- Inland water *(built in v5.7)*: ponds and lakes are a regular feature of normal islands, not only the strange inland-seas islands. Most are wadeable shallows, like the shoreline: slow walking, fighting allowed, no drowning. Some have a deep middle, and only deep water drowns. Shallows are light, clear water and deep is dark blue. AI pathing treats shallows as slow ground, not walls.

## Controls
- Gamepad input switches to gamepad mode, which ignores mouse movement and hides the cursor over the canvas. A mouse click switches back to mouse mode. Keyboard, touch and the on-screen pause button continue to work *(built in v5.8)*.
- Twin sticks: left stick moves, right stick works the weapon. Hold shield; tap shield to bash.
- PS4/PS5 controller: L1 or L2 for shield. Options pauses *(built in v5.6)*. L3 no longer mutes; use the on-screen speaker button *(built in v5.6)*.
- Small on-screen pause button beside the speaker button *(built in v5.6)*.
- Test links: `?round=N`, `?weapon=axe|battleaxe|sword|daggers|sickle|flail|maul|zweihander|lance`, `?safe=1`, and `?god=1` *(built in v5.6)*.

## Queued for the next build (not built yet)
- **Homage maps go big (Duke, Dec 31 6:13 AM; replaces the v5.9.3 small box with a hard square black border, which looks like a mistake and feels cheap):** rounds 1–2 use the same large size as later maps and should feel like an infinite green field (the original let you run forever). Spawns are spread across the central area, but out of sight of each other (never on the same screen): warriors have to find each other, so the dirge plays for a while and sets the tone before the first fight (it needs to land so it hits when it returns later). Edges are irregular like island coastlines, not a square. Instead of ocean, the edge is an impassable barrier you bounce off: 'you hit the edge of the world.' Fights usually happen long before anyone reaches it. Keep the glitchy nature (the living-border hum and round 2 glitches now apply to this irregular barrier). Round 1 stays fixed-seed; flowers, the straight irregular grid, and the dirge stay.
- **Sickle and field look (Duke's feedback, Dec 31 6:09 AM):** (1) tone down the round 1–2 green field: still a homage, but softer and less cartoony; (2) the sickle/scythe looks like a question mark, so redesign only it to look dangerous and mean (keep its gameplay length and hitbox). Final shape spec (Duke, Dec 31 10:43 AM, reaper-scythe reference; sketches rejected): the blade comes off the end of the shaft, widest at the shaft, tapering steadily to a point with only a slight curve, mostly straight. No narrow neck at the joint. Sharp inner edge keeps the hook/yank. Correction (Dec 31 6:10 AM): do NOT change any other weapon; their shapes are good as they are.
- **Grim armor (Duke, Dec 30 11:58 PM, replaces the vibrant colorways):** the bright, contrasting, football-uniform look reads like Rollerball. Go back to the dark feeling of the original (a red guy and a blue guy on a green field). Heavily desaturate and grime all armor, with colorways closer together in tone (dull ochre, rust, slate, moss, bone). The player stays a deep, dirty red for self-identification. Remove the contrasting shoulder stripes. Add more variety in uniform designs instead (worn markings, a dark band, rune shapes, scratches, a half-blackened tabard), so it reads as different warriors, not teams.
- **Gaze camera replaces the off-screen arrows (Duke, Dec 30 11:58 PM):** remove the enemy-pointing arrows (they break the no-HUD concept). The camera frames what the hero has seen. The look/run direction gets the longest view distance, and the camera pulls back/up enough to include enemies seen in that direction (allow a higher max zoom-out than now). Recently seen enemies stay framed after you turn away, then their hold decays over a few seconds and the view creeps back in, so you track them by sound. Two fighters: the view tightens toward close one-on-one framing. Many participants: pull back to hold all recently seen. On discs: pull back much farther, biased strongly in the travel direction (what's behind matters little), so riders for jousting and hazards ahead (lava, pits) are always visible. Line of sight: trees, groves, and walls block seeing. Cap the max zoom-out by screen size so phone fighters stay readable.
- **Living border (Duke, Dec 30 11:14 PM):** in rounds 1–2 the black beyond the hard border emits a low directional hum, louder as you approach, as if something is there you're not allowed to see. Round 1: pure, clean black. Round 2: glitchy black, with rare single-frame glitches in the darkness, and the boundary jittering back and forth by a couple of pixels like it's malfunctioning.
- **Death falls and death sounds (Duke, Dec 30 11:01 PM):** pit deaths use an incredibly rapid fall (real falling); ocean and lava deaths use a slower sink (liquid). Death sounds are silly, cartoony, over-the-top screams of agony, several variants rotated so each death lands. Other computer SFX stay. Beheaded: no voice, a wet gurgle plus pulsing spray hiss. Lava: screaming death. Water: bubbles and gurgling. Pit: a scream that rapidly attenuates to nothing, with echo. Don't use the actual Wilhelm scream recording (unclear rights); use synthesized screams, CC0 recordings, or Duke's own recorded screams (preferred, fully his).
- **Portal haze opacity:** reduce the portal zone haze/warp opacity by about half. Still obviously something going on, but pits inside are easier to see (learning them is fine).
- **Death camera (Duke, Dec 30 10:57 PM):** when the player dies by decapitation, the camera slowly descends straight down onto the body toward the neck hole while the arterial spray gets ridiculous: blood splatters on the 'camera lens' (drops accumulate and run) until the whole screen is solid red. The slow Für Elise dirge from the original program plays throughout. Then any button starts a new run. Other deaths use the same slow descent and dirge, but for pit, lava, and ocean deaths the camera instead falls rapidly, following the body down into the blackness, the lava glow, or the deep water, as if you're going in with them (Duke, 10:59 PM).
- **Pickup bug (Duke, Dec 30 10:54 PM):** grabbing a downed enemy's weapon sometimes fails, and sometimes your old weapon seems not to drop while his weapon still appears on his corpse. Likely causes: the corpse still draws a held weapon after it becomes a pickup; your dropped weapon lands at the same spot and pickups draw under bodies; the grab radius (1.4) is tight and same-type pickups are refused. Fix: the corpse stops drawing its weapon once dropped, pickups draw above bodies, the old weapon drops a step to the side, and the grab radius is slightly larger.
- **No words, no UI (Duke, Dec 30 10:37 PM):** remove all win/lose text, buttons, map/sound controls, reset, instructions, round numbers, and the version label. No English, and not a human language. Death: no text; you lie in your pool of blood while arterial spray slowly fills the entire screen red; any button after a few seconds starts a new run. Win: the simulation freezes, you de-rez (glitch) and re-instantiate on the next map. Sound is on by default; because browsers need a user gesture to start audio, the first screen is a single alien glyph you press. Any message uses alien glyphs (an invented alphabet, later in a lore bible). Exceptions: phone on-screen controls stay (faint, glyph-like), and pause stays on the Options button with a glyph only. Test links (?round=, ?weapon=, ?god=, ?weird=) remain as hidden URL params; add ?debug=1 to show the version. Goal: so alien that people play just to figure out what is going on. Guiding rule (Duke): the controls are the human interface; the world you view has no interface. You watch from a god's-eye view something you don't understand, and it never explains itself. No round counter, no 'continue', no 'next level', no 'good luck', and no typical video game tropes. Round ends: de-rez and re-instantiate somewhere else. At most, a corner glyph that subtly changes with depth, a hidden counter attentive players might decode. Tone: mystical with a computer edge, another dimension, human history (Vikings), possibly the beginning of man on another planet or in another dimension. At heart it's deathmatch in a weird place, like the original and Warrior. Lore logic to be worked out later.
- **Faster ramp (Duke, Dec 30):** after the homage rounds, introduce new mechanics fairly rapidly (something new nearly every round), since dying sends players back to round 1 and each run needs fresh surprises.
- **Marshes:** inland water isn't always round or small. Generate irregular shapes, sometimes large shallow marshes or swamps you fight in or slog across at reduced speed. Deep water is optional: only some ponds have it, often as small scattered deep holes rather than a central bullseye.

v5.7 notes: the ladder note that heal kits, portal and hazards should ramp gradually was not given specific thresholds, so only the disc ladder was changed. Heal kits and the portal keep their existing timing.

## Later ideas
- **Telling humans from AI (DECIDED by Duke Dec 31 10:34 AM: no aura; subtle glitch plus an unmistakable invasion sound, to be finalized in the audio pass):** no aura. Invaders are foreign code from another instance of the program, so their bodies glitch subtly (occasional single-frame jitter or smear, like the round 2 cracks), missable at range and recognizable up close once learned. On a human's arrival, a deep wordless map-wide tearing sound plays: you know someone real is out there, but not who or where. This keeps the adrenaline spike without a HUD-style marker.
- **Rune secret: the M60 (Duke, Dec 31 6:24 AM):** a hidden combination of runes unlocks an anachronistic super weapon (an M60 machine gun) and the game briefly turns into a twin-stick shooter, Rambo-style. Guardrails (bot suggestion, to confirm): extremely rare and never hinted; short-lived (one belt or permanent overheat/jam); loud enough that the whole map hears and converges; no new controls (the right stick aims). It's a glitch in the program, not a mode, to respect the 'not a mob shooter' rule. Needs a rune system first, which could unlock other anomalies too.
- **Perspective shift idea (Dec 31):** isometric or tilted pseudo-3D view is possible (the sim is 2D top-down; it's a rendering change). Costs: arcs and spacing read less clearly, occlusion behind trees and walls, rotated stick mapping, and gaze-camera complexity. Possible story use: the old program stays flat top-down, and the deeper you escape, the more the world tilts into depth. After the visual pass.
- **Escaping the program (Duke, Dec 30 10:24 PM):** the core story is escaping from the computer program. Never jump straight to a totally different map at round 3. Round 3 starts in the familiar green homage grid with the dirge, but the map extends beyond it. At the green's edge the grid glitches and tears into the wildlands (the music cuts out as you cross), like escaping the Matrix. The starting green pocket shrinks each round until it's gone and anything goes; later, homage zones reappear as fragments of the old program. Build together with homage zones. World progression (Duke): rounds 1–2 are boxed green programs; round 3 tears out onto a real island with ocean that drowns you; discs (round 4+) let you cross the ocean to discover other islands with stranger content; occasionally you find another parallel copy of the original green program running elsewhere, with other heroes fighting in it. Needs a larger streamed world (archipelago), the biggest build, after the core combat is locked. Influences: Bilestoad, Warrior, The Matrix, Dark Souls, Hunt: Showdown.
- **Homage zones (Duke, Dec 30 10:07 PM):** the original round 1–2 style (bright green, irregular grid, flowers) creeps back later as large biome regions inside the wildlands. Entering one brings the old music back, sometimes perfect, sometimes transformed (detuned, different key, major to minor, slowed): familiar but wrong, haunting. Breaking out returns you to the wildlands. Context decides which version plays. Principle (Duke, Dec 30): the opening rounds are a serious homage; only later do the homage zones play with the genre (odd pitches, cartoon speeds, warped grids).
- **Factions (Duke, Dec 30):** non-hero armies with muted but matching colors, a bit smaller and weaker, yet capable. They fight heroes and other factions, and groups merge into bigger mobs when they meet. Introduce one faction at a time; later, maps vary procedurally from no factions to up to four warring factions. Not built yet; needs its own build.
- **Fire build (red disc):** the red disc lays fire only at full throttle. Rip across the field and it leaves a fire wall behind you; slow down to turn and it stops. Each wall lasts about 20–30 s (tune in play) and is impassable on foot. No fuel tank: the full-speed requirement means you can't turn tight enough to ring someone in, only slash long walls. Any disc can fly over fire, but lava kills any rider. Water extinguishes a red disc and ejects its rider. Fire spreads through trees and sends smoke across the parallax layer; burned trees turn to ash and reopen the ground. No health bar: fire never spawns on a fighter's spot and never kills directly, it only blocks, and a rider who closes in can be knocked off by any solid hit. No new controls. Emergent play: cut people off, then jump off and fight or joust.
- **Vector arena (Warrior throwback):** a rare arena where the simulation glitches into a 1979 vector style: black floor, glowing line art, two pits, same physics underneath. Homage to the style only, not Warrior's exact art or layout.
- **Structures build (next after the queued list):** buildings designed as whole objects, then dropped in at a random angle: ring arena, symmetrical keep, ruined town, pillared cloister, rotated maze. Arenas and courtyards can have shallow fountains you can fight in at a slow wade. Man-made stone breaks and natural rock doesn't, and they look different.
- Tundra ice and frozen sea.
- Archipelago maps you can only cross by disc.
- AI factions; fire pits with wind-blown smoke; nightmare-war filth deep in.
- **Multiplayer = Dark Souls-style invasions:** no lobbies, no server browser, and no invade button. If another player is online, the game silently pairs you: one becomes the other's rival hero. If nobody is, you fight the AI. Nobody chooses, and you never know which you're facing. Just turn it on and fight. A tiny hidden matchmaker connects them. Weak AI remain a nuisance. Physics sync over the internet is the hard part, so this comes after the solo game is locked.
