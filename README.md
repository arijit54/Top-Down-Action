# Marked: top-down action game

A story-driven, top-down gun-fu action game in the crime-thriller genre, in three chapters.

## Story
Rook walked away from the city's underworld six years ago. Tonight someone opened a contract on them.
- **Chapter one: The Velvet Room.** A nightclub that used to be neutral ground. Juno, Rook's old handler, calls.
- **Chapter two: The Ashgrove.** A hotel where no business is done, until the council revokes Rook's sanctuary.
  Hale, the concierge, gives up the name in the book: Vesper Crane, Rook's former partner. Juno confesses to giving up Rook's house.
- **Chapter three: The Foundry.** Vesper's ground. Boss fight: SMG bursts behind a laser, a telegraphed dash, and
  reinforcements at two-thirds and one-third health. Once Vesper is down, finish Vesper (ending: **The Seat**) or walk
  out the west door (ending: **The Door**).

Dialogue scenes play between chapters (Enter, click, tap or A to advance; Esc, B or Skip to skip) and characters talk
over the radio during fights. Progress is saved in the browser so you can continue from the last chapter reached.

Open `index.html` in any modern browser. No build step or dependencies.

## Controls
- **WASD**: move · **Mouse**: aim, click or hold to shoot
- **E / right click**: strike; on a downed enemy, a finisher (+ammo, +health)
- **Space / Shift**: dodge roll (can't be hit while rolling)
- **G**: grab a human shield, again (or strike) to throw them · **C**: bullet time
- **F**: pick up a dropped shotgun or SMG · **Q**: throw your gun (knocks down whoever it hits)
- **R**: reload the pistol · **Esc**: pause · **M**: mute

### Controller (Xbox layout; PlayStation equivalents in brackets)
- **Left stick / D-pad**: move · **Right stick**: aim (light aim assist) · **RT** [R2]: shoot
- **X** [Square] or **RB** [R1]: strike / finish · **A** [Cross]: dodge roll
- **LB** [L1]: grab human shield / throw · **LT** [L2]: bullet time
- **Y** [Triangle]: pick up gun · **B** [Circle]: throw gun · **View** [Share]: reload · **Start**: pause / begin / retry

On-screen prompts switch to controller buttons when the pad is used, and back on mouse movement.
Supports rumble where the browser allows it. If the pad isn't detected, press any button on it.

### Touch (phones and tablets)
Play in landscape; the page goes fullscreen and asks you to rotate if the phone is upright.
- **Left thumb**: floating move stick, anywhere on the left side
- **Right thumb**: floating aim stick; push past halfway to fire. Aim assist helps, and with no
  aim input you face the nearest visible enemy
- **Buttons**: Strike (becomes Finish or Throw when relevant), Roll, Grab, Focus (bullet time,
  with a meter ring), a Pick up / Throw button that appears only when needed, and Pause
- Strike and Grab reach enemies in any direction on touch, since you can't aim and strike at once

## Core loop
Shoot or strike to knock enemies down, then finish them up close to get ammo and health back.
Downed enemies get back up after a few seconds. Gunmen show a red laser before they fire, and
knife men and brutes flash a red ring before they attack. Gunmen can hit their own people.

## Weapons
The pistol is your sidearm and always reloadable. SMG gunmen and shotgunners drop their weapons
when killed. Picked-up guns can't be reloaded: empty them, then throw them (click when empty, or Q).

| Weapon  | Ammo | Notes |
|---------|------|-------|
| Pistol  | 12 + reserve | Accurate, ammo from finishers and pickups |
| SMG     | 30   | Fast automatic fire, wider spread |
| Shotgun | 6    | 7 pellets, short range, huge knockback |

Enemy tells: gunmen and SMG gunmen show a red laser before firing (the SMG fires a 5-round burst);
shotgunners show a red cone.

## Moves
- **Tackle**: roll into an enemy to knock them down. Brutes stop you and get staggered.
- **Counter**: strike an enemy during their wind-up (red ring, laser or cone) to drop them instantly, brutes included.
- **Human shield**: grab a non-brute enemy up close. They absorb 3 hits from the front, break free after 5 seconds,
  and can be thrown: the body knocks down everyone it hits on the way.
- **Chain finishers**: while a kill chain is active, the finisher reaches 240px and dashes you to the next downed enemy.
  Strikes pressed during a finisher are buffered so chains flow.
- **Bullet time**: a meter fills from knockdowns, kills, finishers, tackles, counters and throws. At 30% or more,
  activate it to slow the world to 30% speed while you move and shoot at full speed. Press again to stop early.

## Presentation

- **3D view.** The game renders with Three.js (r160, vendored in `vendor/three.min.js`, so it works offline) through a tilted orthographic camera. Gameplay is still 2D underneath; only the drawing changed. If WebGL is unavailable the original 2D renderer takes over.
- **Characters** are jointed low-poly rigs (hips, two-bone legs and arms, torso, head) posed procedurally from game state: walk cycles, two-handed and long-gun aiming, recoil, knife and brute wind-ups, lunges, hostage hands-up, rolls, falls and get-ups, and bodies that stay where they drop.
- **Cinematic takedowns.** Finishers (three variants: kneeling shot, stomp, knee drop), counters (front kick), chain finishers, human shields, multi-body throws, big combos and the boss going down slow time, push the camera in, and add letterbox bars with a caption.
