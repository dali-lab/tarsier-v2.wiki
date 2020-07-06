### OVRGrabbable
To make an object grabbable, first add a Rigidbody component to the object.  
Second, add the `OVRGrabbable` component to the object.  

### OVRGrabber
To allow the controller/hands to grab grabbable objects, first attach a Sphere Collider to both the `RightHandAnchor` and `LeftHandAnchor` under the `OVRPlayerController`'s `OVRCameraRig`'s `Tracking Space`.  
Set the Sphere Colliders' radii to something around 0.05.  
Check the `Is Trigger` box on both Colliders.  

Add the `OVRGrabber` component to both the `RightHandAnchor` and `LeftHandAnchor`.  
Check the `Parent Held Object` box in both `OVRGrabber` components.  

Expand the `RightHandAnchor` prefab and find the `RightControllerAnchor` child.  
In the `RightHandAnchor`'s `OVRGrabber` script, drag the `RightControllerAnchor` to the `Grip Transform` field.  
Under `Grab Volumes` in the same script, set `Size` to 1 and drag the `RightHandAnchor`'s Sphere Collider into the `Element 0` field.  
Choose `R Touch` in the `Controller` dropdown menu.  

Expand the `LeftHandAnchor` prefab and find the `LeftControllerAnchor` child.  
In the `LeftHandAnchor`'s `OVRGrabber` script, drag the `LeftControllerAnchor` to the `Grip Transform` field.  
Under `Grab Volumes` in the same script, set `Size` to 1 and drag the `LeftHandAnchor`'s Sphere Collider into the `Element 0` field.  
Choose `L Touch` in the `Controller` dropdown menu.
