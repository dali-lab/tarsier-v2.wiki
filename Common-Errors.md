## List of commonly encountered bugs and how to fix them

#### Problem 1
* **Problem**: A message like: `failed to install TGTutorial.apk: Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package com.DefaultCompany.tarsier1 signatures do not match the previously installed version; ignoring!]`

* **Solution 1**: Open `File -> Build Settings -> Player Settings` and make sure that the `Company Name` at the top is the same as the `Package Name` under `Other Settings`, build the project again

* **Solution 2**: From the command line, run `adb uninstall "nameOfPackageHere"`, then run `adb install "yourBuildName.apk"`