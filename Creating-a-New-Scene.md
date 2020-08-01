## Core Prefabs
There are a few prefabs that every scene should have. These are:
- **OVRCameraRig**: This is your main VR camera and allows the player to see in VR and also contains the models for the Oculus Touch Controllers. 
- **[InputManager](https://github.com/dali-lab/tarsier-v2/wiki/Input-Manager)**: This is a wrapper for the OculusSDK that manages inputs. There are is a function that allows you to attach callbacks when certain buttons are pressed/touched. 
- **[AnimalManager](https://github.com/dali-lab/tarsier-v2/wiki/Information-Flow-and-Architecture#Animal-Manager)**: This is in charge of switching between animal prefabs. You need to drag in the specific animal prefabs that this scene supports
- **[Animal Prefabs](https://github.com/dali-lab/tarsier-v2/wiki/Information-Flow-and-Architecture#Animal-Prefabs)**: These are game objects that contain the vision and movement information for an animal. Animal Prefabs should include `AnimalController.cs`, `AnimalVision.cs`, `AnimalMovement.cs`. In the inspector for the `AnimalVision.cs` and `AnimalMovement.cs` scripts on each animal, choose the vision effects and movement that you want to apply for that animal.

## Vision Effects
There are two types of vision effects that are applied: renderer effects and material effects. Renderer effects are applied to the camera and Material Effects are applied to environment objects in the scene. An example of a renderer effect is colorblindness. An example of material effects is UV, since the amount of UV emitted is different on a per-object basis. All material effects inherit from the `MaterialEffect.cs` class.

### Material Effects
To add a material effect on an object in the world, make sure the game object and/or its children have renderers. Add a `MaterialController.cs` script to the gameObject. Then add the specific material effect scripts that you want this object to support (e.g. `UV.cs`, `MaterialSwap.cs`). Change the specific parameters as needed on these scripts.
