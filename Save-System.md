# Save System

The `SaveSystem` is responsible for saving and loading game progress.

There are two important public functions
* `void Save()` - saves the progress
* `void Load()` - loads the progress

The `Save()` should be called when the player rests at the `Checkpoint`. The `Load()` should be called when a dungeon scene loads - both of these are provided by a `GameController`.

Internally the `SaveSystem` uses a `BinaryFormatter` to write data into a file. All data to be saved needs to be in a `SaveData` class.

## Save Data

`SaveData` contains several members - all of them are classes with raw data (these classes have to be `[System.Serializable]`)

Those data are
* `SavedStats` - for `Stats` as such strength - only `PrimaryStats` are saved here + `Levelling` - xp, level, skill points, stat points
* `SavedSkillSystem` - for the state of skill system - active skill, equipped skills, skill levels, and state
* `Timestamp` - to provide time info to the player
* `Dungeon` - id of the current dungeon player is in
* `CharacterPosition` - the current position of the `Character` to spawn him at a correct `Checkpoint`, uses a `Vector3s` which is a serialized version of a `Vector3`

For adding new data to save -> add a member to `SaveData` and implement `Save()` and `Load()` functions for converting between the raw saved data and the state of the class to be saved.

## Save Slots

`SaveSystem` supports several save slots. These work by saving the index of the current save slot into a different file. When the current save is queried, we will use this index as a part of the path to the given file.

Therefore we have a single file with an index and then a file with `SaveData` saved for every save slot.