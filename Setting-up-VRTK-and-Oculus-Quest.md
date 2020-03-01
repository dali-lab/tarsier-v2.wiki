
Video: https://www.youtube.com/watch?v=JttsJhSc00E

1. Make sure you clone/download VRTK from its github
2. Download Oculus Integration from Unity assets store
3. Import Oculus Integration
4. Extract VRTK from VRTK/Assets/VRTK into project’s assets folder
5. Make sure you have Android SDK installed (Download Android Studio if you don’t)
6. Go to Packages and install Oculus(Android) and Oculus(Desktop)
7. Copy VRTK_SDKManager Game Object from [005 - Interactions] InteractableObjects example scene in VRTK
8. Expand VRTK_SDKManager and delete SDKSetupSwitcher (unless you are using that for the VRTK Simulator)
9. Expand VRTK_SDKSetups. Delete everything but Oculus
10. Click on VRTK_SDKManager. Make sure SDK_OCULUS_AVATAR under Standalone and Android are unchecked. Check Auto Manage VR Settings and Auto Load.
11. Delete VRTK Example_Fix Setup Script
12. Delete everything except oculus under Setups
13. OVRCameraRig under Oculus might be empty → drag in new OVRCameraRig in under Oculus. 
14. VRTK_SDK Setup Script on Oculus, enable it, and click Populate Now
15. Change Oculus Quick Select to GearVR
