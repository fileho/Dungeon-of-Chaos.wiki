# Units

`Units` are all the active entities: `Character` and `Enemy`. Those are having a body part and a weapon part.

## Structure

The structure of the Object in a scene looks like this.

* Unit
  * Weapon pivot
    * Weapon

## Weapons

The weapon always rotates towards the cursor (or towards the `Character` in the case of `Enemies`). This is achieved by having a weapon as a child of the main `Unit`. The Weapon is composed of two Transforms - one is the middle of the `Unit` - works as a Weapon pivot for rotation and the Weapon itself. 

The Weapon-pivot deals with logic. It has a `Weapon` script attached. It handles the movement (attacks) and rotations of the Weapon and it contains the Weapon itself.

The Weapon part contains a `Sprite Redenderer` with the asset; `Collider2D` - with set `IsTrigger`; `RigidBody2D` - needs to be set to `Kinematic` to avoid unwanted movement. The responsibility of the Weapon is to detect hits. This is done with `HitChecker`. If it sees an `OnTriggerEnter2D`, it informs the `Weapon` script in its parent (Weapon-pivot) which deals the damage.

# Code

The `Unit` class is a base class for `Character` and `Enemy`. It uses a composition model - having multiple objects each dealing with a single task.

Composition elements are:
* Stats - encapsulates all the stats - HP, mana, stamina, movementSpeed, damage...
* Effects (IEffects) - VFX - TakaDamage, Death (**TODO**)
* Movement (IMovement) - moving the `Unit` in the scene
* Bars (IBars) - communicating the HP, mana, and stamina bars (for `Character`, `Enemy`, `Boss` (**TODO**)

Those elements are `ScriptableObject`. The reason is that we can easily change them in the inspector.

For example, we have `IMovement` abstract class deriving from `ScriptableObject`. containing two abstract functions: `Init(Transform, Stats)` and `Move()`. The `Init()` sets up the object - it finds a pointer to `RigidBody2D` and stores a pointer to `Stats` which contains a `movementSpeed`. The `Move()` function moves the Unit when called. We have `CharacterMovement` that is derived from IMovement and moves the `Unit` according to WASD buttons. We also have `EnemyMovement` deriving from `IMovement` that moves towards the `Character`. This approach is easily extendable - we can add `RangedEnemyMovement` that will try to keep a distance from the `Character`.

One disadvantage is that SciptableObject is shared. Therefore, we need to create a unique instance of each `Unit` in `Start`.

`[SerializeField] private IMovement movement;` // specifity movement in inspector

In `Start` we need to call

`movement = Instantiate(movement).Init(transform, stats);` // creates a new instance for this `Unit` and inits it

**Note:** The `Init()` is used because we can't call the constructor directly when instantiating a `ScriptableObject`. The `Init()` has a return type of `IMovement` - it means returning a `this` pointer. This is done to avoid chaining used in the example above.

**Note:** we could do the same by deriving from `MoveBehavour` and attaching those scripts as components. This would not need the extra initialization step. On the other hand, it would be more difficult to specify and ensure, that `Unit` has all the required components. Using `ScriptableObject` ensures having everything in the same place and it allows easy switches at run-time.

**Warning:** there are some dependencies - `Ibars` needs to be created before `Stats` - `Stats` are updating bars when HP, mana, and stamina are changed. `Stats` need to be created before `IMovement` - it contains a `movementSpeed`. This mean: `IBars` -> `Stats` -> everything else

## Character

`Character` derives from `Unit`. It is a Singleton as we are guaranteed to have exactly one in the scene.

It contains a few extra compositions objects:
* Dash - specify the type of the dash, which can be changed at run-time
* List<Skill> - active skills - can be changed at run-time

## Enemy
`Enemy` also derives from `Unit`.

It has an extra `Loot` element that specifies what will be dropped at death.

It will find an `EnemyAttack` prefab as its child and use it. However, the code architecture is not great and it will need significant refactoring.

**TODO:** Allow enemy to have multiple attacks and add the logic of its selection -> another `SciptableObject` to allow different behavior for different enemies

**TODO:** Wake up logic -> another `SciptableObject` to allow different behavior for different enemines

### Loot
Loot derived from ILoot. For now, there is only one `Loot` script. It takes a list of `GameObject prefab` and `double weight`, picks one of them uniformly according to weights, and instantiates it when `Enemy` dies.

For now, the only meaningful loot is `Essence`. It restores HP, mana, or stamina based on its type on pickup. The `Essence` will despawn after some time.

**TODO:** Add EXP - to loot? or directly to `Enemy` might be better if loot will be the same for most enemies? Maybe enable dropping more items, maybe add guaranteed drops, maybe change essence dropping to consider player needs - low HP -> higher change for HP essence.

**NOTE:** It makes sense to derive another more complex script to handle `Elites` and `Bosses`.


## Boss
**TODO**
