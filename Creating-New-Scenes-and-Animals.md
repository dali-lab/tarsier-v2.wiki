# Creating a New Scene

## Core Prefabs
Create a new scene in Unity. There are a few prefabs that every scene should have. These are:
- **OVRCameraRig**: Found under `Asset > Prefabs > Core`. This is your main VR camera and allows the player to see in VR and also contains the models for the Oculus Touch Controllers. 
- **[InputManager](https://github.com/dali-lab/tarsier-v2/wiki/Input-Manager)**: Found under `Asset > Prefabs > Core`. This is a wrapper for the OculusSDK that manages inputs. There are is a function that allows you to attach callbacks when certain buttons are pressed/touched. 
- **[AnimalManager](https://github.com/dali-lab/tarsier-v2/wiki/Information-Flow-and-Architecture#Animal-Manager)**: Found under `Asset > Prefabs > Core`. This is in charge of switching between animal prefabs. You need to drag in the specific animal prefabs that this scene supports
- **[Animal Prefabs](https://github.com/dali-lab/tarsier-v2/wiki/Information-Flow-and-Architecture#Animal-Prefabs)**: Found under `Asset > Prefabs > Animals`. These are game objects that contain the vision and movement information for an animal. Animal Prefabs should include `AnimalController.cs`, `AnimalVision.cs`, `AnimalMovement.cs`. In the inspector for the `AnimalVision.cs` and `AnimalMovement.cs` scripts on each animal, choose the vision effects and movement that you want to apply for that animal. You should add these prefabs to your scene then drag them into the `AnimalManager.cs` script on the AnimalManager prefab.

## Vision Effects
There are two types of vision effects that are applied: renderer effects and material effects. Renderer effects are applied to the camera and Material Effects are applied to environment objects in the scene. An example of a renderer effect is colorblindness. An example of material effects is UV, since the amount of UV emitted is different on a per-object basis. All material effects inherit from the `MaterialEffect.cs` class.

### Material Effects
To add a material effect on an object in the world, make sure the game object and/or its children have renderers. Add a `MaterialController.cs` script to the gameObject. Then add the specific material effect scripts that you want this object to support (e.g. `UV.cs`, `MaterialSwap.cs`). Change the specific parameters as needed on these scripts.

### Renderer Effects
TODO: Fill this out

For more information on the Custom Universal Render Pipelines, read [this](https://github.com/dali-lab/tarsier-v2/wiki/Custom-Universal-Render-Pipelines).

**If you want to create a new vision effect, make sure you follow the steps [here](#Creating-New-Vision-Effects).** 

# Creating a New Animal
If you need to create a new animal that is not currently supported by the project, here are the steps:

1. Add your animal name to the `Animal` enum in `AnimalEnums.cs`
2. Create an empty game object.
3. Add `AnimalController.cs` to the game object. The required `AnimalVision.cs` and `AnimalMovement.cs` scripts should be added automatically.
4. Through the inspector, change the animal on `AnimalController.cs` to your new animal.
4. Adjust the parameters on the `AnimalVision.cs` and `AnimalMovement.cs` scripts. If you find that you need to create a new vision effect, read [this](#Creating-New-Vision-Effects). If you find that you need to create a new movement type, read [this](#Creating-New-Movements).
5. Add the game object to the list in the `AnimalManager.cs` script on the AnimalManager prefab through the inspector.

Make sure you drag this new animal game object that you've created to `Assets -> Prefabs -> Animals` so that it will be a prefab that you can easily reuse throughout the project.

# Creating New Vision Effects

You may find that you need to implement a new vision effect. Here is a checklist of things you must do to incorporate your new vision effect into the system. 

- [ ] Add your vision effect to the `VisionEffect` enum 
- [ ] If your vision effect is a Material Effect, make sure your script inherits from `MaterialEffect` and implements the necessary functions
- [ ] Make sure the namespace of your script (if you wrote a new one) is `Anivision.Vision`.
- [ ] Update `VisionParameters.cs` with any new properties/information you need.

TODO: Add stuff on renderer effects

# Creating New Movements

You may find that you need to implement a new movement. Here is a checklist of things you must do to incorporate your new movement into the system. 

- [ ] Update `MovementParameters.cs` with any new properties/information you need.
- [ ] Make sure your script is under the `Anivision.PlayerInteraction` namespace.
- [ ] Make sure your script is subscribed to the AnimalManager's `MovementSwitch` event.

