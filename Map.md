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

## Saves

Respawn is achieved by loading the scene again. Therefore, we need to save all things that should change.

`Save` is a `ScriptableObject`. There is a `SaveSystem` singleton to access the current `Save`.

Things to save
* `Character` position
* equipped skills
* Collected loot (chests) -> don't respawn it again

`Stats` should be stored directly in a `ScriptableObject`.
We don't need to save enemies as they will be respawned. 

Might need to save killed enemies to reduce XP gain in killing them again. 

## Chests
**TODO** after MVP

## Traps
**TODO** after MVP

