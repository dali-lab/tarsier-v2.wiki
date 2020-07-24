## List of commonly encountered bugs and how to fix them

#### Signatures do not match
* **Problem**: A message like: `failed to install TGTutorial.apk: Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package com.DefaultCompany.tarsier1 signatures do not match the previously installed version; ignoring!]`

* **Solution 1**: Open `File -> Build Settings -> Player Settings` and make sure that the `Company Name` at the top is the same as the `Package Name` under `Other Settings`, build the project again

* **Solution 2**: From the command line, run `adb uninstall "nameOfPackageHere"`, then run `adb install "yourBuildName.apk"`

#### Collisions are not detected
* **Problem**: For some reason, when two things collide/when one thing enter the collider of the other, nothing happens.

* **Trigger colliders**: `OnTriggerEnter`, `OnTriggerExit`, etc.
     * At least one of the objects involved must have a rigidbody
     * `IsTrigger` must be on for only 1 object
* **Non-trigger colliders**: `OnCollisionEnter`, `OnCollisionExit`, etc.
     * At least one of the objects involved must have a **non-kinematic** rigidbody (`IsKinematic` needs to be unchecked)
     * `IsTrigger` must be off for all objects involved
