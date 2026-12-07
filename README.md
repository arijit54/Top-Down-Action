# Marked: top-down action prototype

A story-driven, top-down gun-fu action game in the crime-thriller genre. This is the first
combat prototype: one room, the Velvet Room, with four waves of enemies.

Open `index.html` in any modern browser. No build step or dependencies.

## Controls
- **WASD**: move · **Mouse**: aim, click or hold to shoot
- **E / right click**: strike; on a downed enemy, a finisher (+ammo, +health)
- **Space / Shift**: dodge roll (can't be hit while rolling)
- **F**: pick up a dropped shotgun or SMG · **Q**: throw your gun (knocks down whoever it hits)
- **R**: reload the pistol · **Esc**: pause · **M**: mute

### Controller (Xbox layout; PlayStation equivalents in brackets)
- **Left stick / D-pad**: move · **Right stick**: aim (light aim assist) · **RT** [R2]: shoot
- **X** [Square] or **RB** [R1]: strike / finish · **A** [Cross] or **LT** [L2]: dodge roll
- **Y** [Triangle]: pick up gun · **B** [Circle]: throw gun · **LB** [L1]: reload · **Start**: pause / begin / retry

On-screen prompts switch to controller buttons when the pad is used, and back on mouse movement.
Supports rumble where the browser allows it. If the pad isn't detected, press any button on it.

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
