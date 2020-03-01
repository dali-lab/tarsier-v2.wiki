# Black Screens During Scene Switching
When the user swaps to a new scene, the program needs to load the scene. This reduces the FPS to zero, and any motion made by the user is not reflected in the program.
In order to reduce dissonance between the user's actual movement and what they see in VR, we black out the screen when a new scene is being loaded.

To achieve this effect, place the **SceneTransitionFader** prefab anywhere in both the pre-transition and post-transition scene. 

If the script and object are set up properly, the scene should black out when switching scenes, and reappear after the new scene has loaded.
