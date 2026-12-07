# Marked: top-down action prototype

A story-driven, top-down gun-fu action game in the crime-thriller genre. This is the first
combat prototype: one room, the Velvet Room, with four waves of enemies.

Open `index.html` in any modern browser. No build step or dependencies.

## Controls
- **WASD**: move · **Mouse**: aim, click or hold to shoot
- **E / right click**: strike; on a downed enemy, a finisher (+ammo, +health)
- **Space / Shift**: dodge roll (can't be hit while rolling)
- **R**: reload · **Esc**: pause · **M**: mute

## Core loop
Shoot or strike to knock enemies down, then finish them up close to get ammo and health back.
Downed enemies get back up after a few seconds. Gunmen show a red laser before they fire, and
knife men and brutes flash a red ring before they attack. Gunmen can hit their own people.
