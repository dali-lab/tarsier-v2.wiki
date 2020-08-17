# Using the Teleport Controller prefab 
The `TeleportController` script allows users to teleport around a scene. To use it, add an instance of the script to any object in the scene. There is already a `TeleportController` prefab setup in prefabs that you can just drag into your scene. It can be used with the `HapticsController` prefab to use haptics to indicate what is a valid teleport location. 

* In the `Camera Rig` parameter, drag your `OVRCameraRig`. This is the object that will be moved whenever a teleport occurs.  
* In the `Ray Origin` field, put the object that you wish to be the source of the teleport ray. In virtually all cases, this will be either the `RightHandAnchor` or `LeftHandAnchor` under the `OVRCameraRig`'s `TrackingSpace`.  
* `Valid Raycast Layers` is the list of layers that the raycast will collide with. The teleport ray will pass through layers not on this list.  
* `Valid Teleport Layers` is the list of layers that the user is allowed to teleport to. If the ray intersects an object on a layer on this list, it will change to the valid color, indicating the teleport is valid. If the ray intersects an object on a layer not on this list, it will turn to the invalid color.  
* Set `Teleport Button` to the button that must be pressed (and held) to show the teleport ray. When this button is released while the ray intersects an valid teleport layer, the `Camera Rig` will be moved to the ray's point of intersection.  
* Set `Teleport Range` to the maximum range a user can teleport.  
* For the teleport ray to appear visually, it must be represented by a `Line Renderer`. Pass any `Line Renderer` to the `Line Renderer` parameter, which will then be used to render the teleport ray.  
* Set `Valid Color` to the color you want the teleport ray to become when intersecting a valid surface.  
* Set `Invalid Color to the color you want the teleport ray to become when intersecting an invalid surface.  
## Line Renderer Settings
Generally, you should reduce the line's width to somewhere around `.01'. 
Also, ensure that `Element 0` under `Materials` is set to `Default-Line`. (a default Unity material).  
# Using the Teleport Prefab  
The `Teleport` prefab already has most of the correct settings, and is therefore simpler to use.  
Drag an instance of the prefab into the scene.  
Make sure to set the `Camera Rig` and `Ray Origin` properties properly, as mentioned above.  
Additionally, you may want to modify the `Valid Raycast Layers`, `Valid Teleport Layers`, and `Teleport Range` to tailor the `Teleport` to the scene.  
