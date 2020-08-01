# Information Flow

The primary components involved in the animal switch system are:
* [AnimalManager prefab](#AnimalManager)
* [Animal Prefabs](#AnimalPrefabs)
* [World Objects](#WorldObjects)
* [Movement Prefabs](#MovementPrefabs)
* [Renderer Controller](#RendererController)

## Animal Manager

The Animal Manager prefab keeps track of all of the animals and their specific vision and movement parameters. The prefab has the `AnimalManager.cs` script on it. The script exposes two events: `VisionSwitch` and `MovementSwitch` that other scripts can subscribe to. `AnimalManager.cs` has a function `SwitchAnimal` that takes in an `Animal` enum as a parameter. This function can be called by another script whenever the animal needs to be switched. When it is called, `SwitchAnimal` searches through its list of animals then invokes the `VisionSwitch` and `MovementSwitch` events, passing in the appropriate `VisionParameters` and `MovementParameters` respectively.

#### Main Scripts
* `AnimalManager.cs`

#### Usage
Through the inspector, drag in animal prefabs (prefabs with the `AnimalController.cs` script on them) into the Animal Controllers list of `AnimalManager.cs`

## Animal Prefabs
These are per-animal prefabs that contain the vision and movement information for each specific animal.

#### Main Scripts
* `AnimalController.cs`
* `AnimalVision.cs`
* `AnimalMovement.cs`

#### Usage
Add the `AnimalController.cs` script onto a game object. The required `AnimalVision.cs` and `AnimalMovement.cs` scripts will be added automatically. Set the parameters on the `AnimalVision.cs` and `AnimalMovement.cs` scripts that are appropriate for that animal. Don't forget to set the animal type in `AnimalController.cs`.

Then, drag in all of your animal prefabs into the Animal Controllers list of the `AnimalManager.cs` script.

## World Objects
Sometimes, the vision effects you wish to apply should differ per object (e.g. UV is a per-object effect because the amount of UV light emitted is dependent on the object). These effects are [material effects](#MaterialEffects). To use material effects, you need a `MaterialController.cs` on every object whose material you wish to change on animal switch.

#### Main Scripts
* `MaterialController.cs`
* Any material effects you wish to apply

#### Usage
Add `MaterialController.cs` on each world object that you wish to change the material of. Then add the material effects that you want to apply. 

## Movement Prefabs

These are prefabs that control a specific type of player movement, like teleport or fly.

#### Main Scripts
* Each movement prefab has its own script depending on the type of movement (e.g. the Teleport prefab should have the `Teleport.cs` script)

#### Usage
Add the movement prefabs you want your scene to support and adjust the movement parameters on your `AnimalMovement.cs` scripts.


## Renderer Controller
TODO: fill this out




