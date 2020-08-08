# Information Flow

[Flow Chart](https://www.figma.com/file/RQXoJ7DzNuxUVa5v7UGdB6/Anivision-20X?node-id=342%3A4)

## Components

The primary components involved in the animal switch system are:
* [AnimalManager prefab](#Animal-Manager)
* [Animal Prefabs](#Animal-Prefabs)
* [World Objects](#World-Objects)
* [Skybox Manager Prefab](#Skybox-Manager)
* [Movement Prefabs](#Movement-Prefabs)
* [Renderer Controller](#Renderer-Controller)
* [Environment Controllers](#Environment-Controllers)

## Animal Manager

The Animal Manager prefab keeps track of all of the animals and their specific vision and movement parameters. The prefab has the `AnimalManager.cs` script on it. The script exposes three events: `VisionSwitch`, `MovementSwitch`, and `AnimalSwitch` that other scripts can subscribe to:

  * `VisionSwitch`: any function that takes in a `VisionParameters` object can be subscribed to this
  * `MovementSwitch`: any function that takes in a `MovementParameters` object can be subscribed to this
  * `AnimalSwitch`: any function that takes in a `Animal` enum can be subscribed to this

`AnimalManager.cs` has a function `SwitchAnimal` that takes in an `Animal` enum as a parameter and an optional boolean `setAsNewAnimal` (which is by default true). `setAsNewAnimal`, if true, sets the animal passed in as the new animal that is being explored, so that on button press, it will switch automatically between that animal and human. The `SwitchAnimal` function can be called by another script whenever the animal needs to be switched. When it is called, `SwitchAnimal` searches through its list of animals then invokes the `VisionSwitch`, `MovementSwitch`, and `AnimalSwitch` events, passing in the appropriate `VisionParameters`, `MovementParameters`, and `Animal` parameters respectively.

`VisionParameters` and `MovementParameters` are both classes containing vision parameters/information and movement parameters/information, respectively. `VisionParameters.cs` can be found under `Assets > Scripts > Vision` and `MovementParameters.cs` can be found under `Assets > Scripts > PlayerInteraction`.

### Main Scripts
* `AnimalManager.cs`

### Usage
Through the inspector, drag in animal prefabs (prefabs with the `AnimalController.cs` script on them) into the Animal Controllers list of `AnimalManager.cs`

## Animal Prefabs
These are per-animal prefabs that contain the vision and movement information for each specific animal.

### Main Scripts
* `AnimalController.cs`
* `AnimalVision.cs`
* `AnimalMovement.cs`

### Usage
Add the `AnimalController.cs` script onto a game object. The required `AnimalVision.cs` and `AnimalMovement.cs` scripts will be added automatically. Set the parameters on the `AnimalVision.cs` and `AnimalMovement.cs` scripts that are appropriate for that animal. Don't forget to set the animal type in `AnimalController.cs`.

Then, drag in all of your animal prefabs into the Animal Controllers list of the `AnimalManager.cs` script.

## World Objects
Sometimes, the vision effects you wish to apply should differ per object (e.g. UV is a per-object effect because the amount of UV light emitted is dependent on the object). These effects are [material effects](https://github.com/dali-lab/tarsier-v2/wiki/Vision-Effects#material-effects). To use material effects, you need a `MaterialController.cs` on every object whose material you wish to change on animal switch.

### Main Scripts
* `MaterialController.cs`
* Any material effects you wish to apply:
  * `MaterialSwap.cs`
  * `UV.cs`

### Usage
Add `MaterialController.cs` on each world object that you wish to change the material of. Then add the material effects that you want to apply. 

## Skybox Manager
Controls the skybox materials.

### Main Scripts
* `SkyboxController.cs`
* Any skybox effects you wish to apply:
  * `SkyboxSwap.cs`

## Movement Prefabs

These are prefabs that control a specific type of player movement, like teleport or fly. They have a function attached to the the AnimalManager's `MovementSwitch` event so that they will be notified when an animal switches of the specific movement parameters associated with the animal. 

### Main Scripts
* Each movement prefab has its own script depending on the type of movement (e.g. the Teleport prefab should have the `Teleport.cs` script)

### Usage
Add the movement prefabs you want your scene to support and adjust the movement parameters on your `AnimalMovement.cs` scripts.

#### Teleport
The Teleport prefab consists of the `TeleportController.cs` script. On the `Teleport.cs` script, you can adjust which layers the raycast can detect, which layers can be teleported to, the teleport distance, and the button to trigger teleportation. You can also adjust the line renderer colors.

#### Fly
The Teleport prefab consists of the `FlightController.cs` script. This takes care of moving the headset forward and turning on wind particles and wind sound to simulate flying.

## Renderer Controller
TODO: fill this out

## Environment Controllers 
Controls the environment based on animal switch. Connected to animal manager's `AnimalSwitch` event.

### Main Scripts
* `SoundController.cs`: controls an audio source's settings
* `LightController.cs`: controls a light source's settings

### Usage
Attach the script on the relevant component. For example, attach `SoundController.cs` to a game object with an audio source, `LightController.cs` to a game object with a light. Add the settings associated with each animal as needed. If an animal is not provided, it will default to the original settings found on the source.


# Architecture

[Visual](https://www.figma.com/file/RQXoJ7DzNuxUVa5v7UGdB6/Anivision-20X?node-id=270%3A4)

## Managers and Controllers
* `AnimalManager.cs`: Manages animal switching and notifying other scripts of animal switching
* `AnimalController.cs`: Per-animal controller. Synthesizes information from an animal's `AnimalVision.cs` and `AnimalMovement.cs` scripts so that the Animal Manager can access this information more easily.
* `MaterialController.cs`: In charge of applying material changes to objects when animal has been switched
* `SkyboxController.cs`: In charge of applying material changes to skybox materials
* `SoundController.cs`: In charge of switching sound settings on the assigned audio source
* `LightController.cs`: In charge of switching light settings on the assigned light source

## Base/Information Classes:
* `MaterialEffect.cs`: Inherited by all vision effects that affect a renderer's materials.
* `SkyboxEffect.cs`: Inherited by all vision effects that affect a skybox's materials.
* `VisionParameters.cs`: class that holds all of an animal's vision information so that scripts can access that information on animal switch.
* `MovementParameters.cs`: class that holds all of an animal's vision information so that scripts can access that information on animal switch.

## Vision Effects:
* `UV.cs`: A material effect. Inherits from `MaterialEffect.cs`. Applies UV false color to a renderer's materials by getting rid of a material's red channel, switching the green channel to the material's red channel, the blue channel to the green channel, and applying a UV amount to the blue channel.
* `MaterialSwap.cs`: A material effect. Inherits from `MaterialEffect.cs`. Swaps out materials for the appropriate one based on animal type.
* `SkyboxSwap.cs`: A skybox effect. Inherits from `SkyboxEffec.cs`. Swaps out skybox materials. 
