## List of commonly encountered bugs and how to fix them

#### Problem 1
* **Problem**: A message like: `failed to install TGTutorial.apk: Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package com.DefaultCompany.tarsier1 signatures do not match the previously installed version; ignoring!]`

* **Solution**: Open `File -> Build Settings -> Player Settings` and make sure that the `Company Name` at the top is the same as the `Package Name` under `Other Settings`

#### Problem 2

* **Problem:** The gray Made with Unity screen appears in the headset and it doesn't load any further
* **Things to check:**
  * Is the `SDKSetupSwitcher` deleted from your scenes? It must be deleted in order for the project to load properly in the headset.
  * Check the `VRTK_SDK Manager` script on the `VRTK_SDK Manager` game object. Is `Auto Manage VR Settings` and `Auto Load` checked? They must be in order for the project to load properly in the headset.