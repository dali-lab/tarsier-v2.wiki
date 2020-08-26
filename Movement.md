# Movement
Currently, the movement does not change with vision switch. Therefore, you must consider what the main movement of the native animal is, then add the relevant movement prefabs to the scene to allow for that movement.

## Movement Prefabs

These are prefabs that control a specific type of player movement, like teleport or fly. 

### Main Scripts
* Each movement prefab has its own script depending on the type of movement (e.g. the Teleport prefab should have the `Teleport.cs` script)

### Usage
Add the movement prefabs you want your scene to support.

#### Teleport
The Teleport prefab consists of the `TeleportController.cs` script. On the `TeleportController.cs` script, you can adjust which layers the raycast can detect, which layers can be teleported to, the teleport distance, and the button to trigger teleportation. You can also adjust the line renderer colors.

#### Fly
The Teleport prefab consists of the `FlightController.cs` script. This takes care of moving the headset forward and turning on wind particles and wind sound to simulate flying.