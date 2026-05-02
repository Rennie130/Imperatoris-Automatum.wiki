# Asset List

## Art, Models, and Textures
### Character Assets
* Mech - Maya Model:
<img width="330.6" height="398.4" alt="Screenshot_2026-05-01_202425" src="https://github.com/user-attachments/assets/a275e346-5857-412f-8bce-046eba9a73cb" />
<img width="187.43" height="398" alt="Screenshot_2026-05-01_202436" src="https://github.com/user-attachments/assets/6b438b3b-8e10-4a34-9c06-b438b1136de1" />
<img width="337.85" height="398" alt="Screenshot_2026-05-01_202415" src="https://github.com/user-attachments/assets/e2b214d7-6765-4dc8-b77e-f50b6a711114" />
<img width="243.22" height="398" alt="Screenshot_2026-05-01_202443" src="https://github.com/user-attachments/assets/b86f56ee-f963-443d-85ca-f81b94e35047" />



### Environment Assets
* 

***
## Scenes
### Menu Scenes
* MainMenu.unity
* SenateScene.unity

### Game Scenes
* DistrictOne.unity
* TestScene.unity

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
* 


### Combat
Health.cs
* 

CombatBase.cs
* 

MechCombat.cs
* 

EnemyCombat.cs
* 

***
