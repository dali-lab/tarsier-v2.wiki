Video: https://www.youtube.com/watch?v=bxxGaJg75g4

1. Open your scene
2. Make sure you have cloned the VRTK repo somewhere and have dragged the VRTK folder into your project
3. Delete the main camera
4. Create empty game object (Rename to VRTKSDK)
5. Add the VRTK_SDKManager as a component to the empty game object
6. Create a child game object of this empty game object (Rename to Simulator)
7. Go to Prefabs under VRTK and find the VRSimulatorCameraRig Prefab. Drag that in as a child of the Simulator game object.
8. Add the VRTK_SDK Setup script onto the Simulator game object and change the quick select to Simulator.
9. Play the scene to populate the objects under VRTK_SDK Setup Script.
10. Search for SDKSetupSwitcher and drag it in as child of VRTK_SDKManager
11. Go to VRTKSDK and click Auto Populate. Simulator should be automatically under Setups
12. Uncheck Auto Manage, Auto Manage VR Settings, and Auto Load under Setups in VRTK_SDK Manager
13. Optional: Go to SDK_Input Simulator Script to change keys, etc.
14. Click Play and simulator should play in the game window. If not, try looking for a menu in the right hand corner and click Simulator.
15. To build onto the Oculus Quest properly, you must delete the SDKSetupSwitcher. You must recheck Auto Manage, Auto Manage VR Settings, and Auto Load under Setups in VRTK_SDK Manager when building on the Oculus.
