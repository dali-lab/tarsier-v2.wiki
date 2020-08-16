# Dashboard Controller Prefab
Find this prefab under `Assets -> Prefabs -> Dashboard -> Dashboard Controller` and drag it into the scene under the `LeftControllerAnchor`. This prefab contains all three dashboard types as children.

# Dashboard Types
## Tutorial Dashboard 
Controlled by the `TutorialDashboard.cs` script. This script works in conjunction with the `TutorialController` to go through all the tutorial steps. When all the tutorial steps are done or when skip is pressed, it replaces this tutorial dashboard with the home dashboard.

### Children
**Dashboard TMP:** The TextMeshPro that displays text during the tutorial. Don't edit the text here as the tutorial steps will grab a reference to this TMP and override the text.
**Skip Button:** Skips the tutorial when pressed.

## Home Dashboard
Controlled by the `HomeDashboard.cs` script. This script controls the home dashboard and listens for button presses that replays the tutorial, goes back to the lobby, and switches to the vision select dashboard. 

It reveals a few different variables in the inspector:

**Dashboard Text:** The text that you want displayed on the home dashboard.
**TMP:** The TextMeshPro component that displays the text. (Drag in the `Dashboard TMP` parented under the `Home Dashboard`).
**Replay Button:** The button that, when pressed, will replay the tutorial.
**Replay Scene:** The name of the current scene to reload. (Example: to replay the Forest tutorial, put `ForestScene` in this slot)

* **Home Dashboard:** 
