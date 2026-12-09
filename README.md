# Garrison Tactics: 1976 vertical slice

**Play in your browser: https://ofoje44.github.io/garrison-tactics/**

A small 2D tactical RPG prototype set in a 1976 Kingston-inspired neighborhood
during the "political garrison" era. Units act in agility order (no player or
enemy phases), and every attack, heal or buff plays a cutaway scene.

All characters, names, dialogue and art are original. Every sprite, portrait,
tile and backdrop is drawn in code. The game has no image, audio or font files
and makes no network requests.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move / cursor / menu | Arrow keys or WASD | D-pad (hold to repeat) |
| Confirm | Z or Enter | A (green) |
| Cancel / back | X or Esc | B (red) |
| Zoom in | E, + (or =), mouse wheel up | + button, or pinch |
| Zoom out | Q, -, mouse wheel down | - button, or pinch |
| Full screen | F11 or Alt+Enter | |

On a phone, play in landscape. The first load downloads about 40 MB, so give
it a moment.

## How to play

- **Yard:** walk Wray, the crew leader. Face a character or the stash crate
  and press Confirm to talk or manage weapons. Step onto the east exit to
  start a mission.
- **Battle:** on a crew member's turn, blue tiles show where they can move.
  Move there, then pick Attack, Ability or Stay. Red tiles are targets in
  range. Terrain changes movement cost, defense and, for ranged units, range.
- **Win** by defeating every enemy. You lose if Wray falls or the whole crew
  is down.
- Winning Mission 1 (The Zinc-Fence Blockade) unlocks Mission 2 (Blackwater
  Ford).

## Known limits

This is a vertical slice: one town map and two missions, with no saving, no
audio and no settings.

## About this repository

This repository holds only the exported web build (Godot 4, single-threaded
web export), which GitHub Pages serves. The game's source isn't published here.
