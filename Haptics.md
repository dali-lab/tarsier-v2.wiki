### OVR haptics

To trigger haptics, use `OVRInput.SetControllerVibration(frequency, amplitude, controller)` where frequency and amplitude are between 0 and 1. Refer to [this page](https://developer.oculus.com/documentation/unity/unity-haptics/?locale=en_US) for more info.

Example use: `OVRInput.SetControllerVibration(1, 0.5f, OVRInput.Controller.RTouch);`