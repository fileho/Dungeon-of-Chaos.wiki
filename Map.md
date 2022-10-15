# Map

Each dungeon map is composed of several `Tilemap`.

Right now we have only `Walls`

**TODO** ADD remaining 
Tilemaps
* `Walls` - physical walls to block movement, contains `TilemapCollider2D`
* `Background` (**MISSING**) - floors, behind entities
* `Foreground` (**MISSING**) - Walls in front of entities - bottom walls
* `Decorations`? (**MISSING**) - decorations above `Background` but behind entities

## Checkpoints

`Checkpoint` serves as a place where you can save your progress and Level up.

It checks when the `Character` gets close and shows a `Canvas` with **F**.

On press of **F** it will set a respawn point to this `Checkpoint` and refill HP, mana, and stamina.

**TODO** add a check that no aggroed enemy is nearby - probably cache aggroed enemies in a `List`

**TODO** on interaction pause the game and show `Character Progression Canvas` when it is created. 

## Chests
**TODO** after MVP

## Traps
**TODO** after MVP

