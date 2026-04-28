# Asset List

## Art, Models, and Textures
### Character Assets
* 

### Environment Assets
* 

***
## Scenes
### Menu Scenes
* MainMenu.unity
* SenateScene.unity

### Game Scenes
* DistrictOne.unity
* DistrictTwo.unity

***
## Animation
### Character Animation
* 

### Automatum Animation
* 

### Enemy Animation
* 


***
## UI
District Health

Player Health

Mech Health

***
## Scripts
### Management
GameManager.cs
* Manages the transition between game scenes.
* Manages the functionality of UI buttons that activate transition between game screens and UI.

GameModeManager.cs
* Manages the switches between the perspective states and transfers control from primary controller (player) to secondary controller (mech).
* Contains the code for the secondary controller signal strength.

DistrictManager.cs
*

MissionManager.cs
*

State.cs
*

UIManager.cs
* Responsible for toggling the UI overlays for each scene/menu (is called by the Game Manager script). 
* Sets the cursor visibility for each scene/menu.
* Also manages pausing/resuming.

UpdateUIStats.cs
* Responsible for updating the in-game UI to show the player, mech and district health as it changes.  

### Movement
CameraController.cs
* Manages the camera position and behaviour depending on which perspective state it is in.

PrimaryController.cs
* Manages the primary player object's movement, including jump and double jump. 
* This is starting state and controller that the player can use, until the perspective is switched from primary to secondary controller.
* Deactivated once the perspective is switched from the primary to secondary controller.

SecondaryController.cs
* Manages the secondary mech object's movement.
* Activated once the perspective is switched from the primary to secondary controller.

EnemyController.cs
* Description


### Combat
Health.cs
* Description

CombatBase.cs
* Description

MechCombat.cs
* Description

EnemyCombat.cs
* Description

***
