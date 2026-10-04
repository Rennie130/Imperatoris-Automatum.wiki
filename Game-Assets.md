# Asset List
## Character Assets
* **Guidelines for exporting and importing models from Maya to Unity:**
- In Maya, set the project units to Meters.
- Export as an .FBX file - use export selection settings.
- Adjust the advanced FBX export setting: in units, uncheck "automatic" and set file units to convert to "centimeters".
- In Unity, make sure "convert units" is checked. 

* **Guidelines for exporting and importing Character models with rigs from Maya to Unity:**
- Follow above guidelines in addition to these
- Select all of the character mesh and the root bone ONLY. Do not select controls.
- Ensure the following FBX settings are checked
<img width="660" height="265" alt="image" src="https://github.com/user-attachments/assets/40765473-7605-473b-8f09-b57a4327ca4b" />

<img width="629" height="345" alt="image" src="https://github.com/user-attachments/assets/fad41880-ed3e-45ff-94e7-531eeec432d9" />

<img width="627" height="421" alt="image" src="https://github.com/user-attachments/assets/3f80c23b-45d9-444e-99a7-24c55501dc6f" />

- These should allow for proper exports with the joint system and mesh in tact

- Import the file into Unity
- Select the FBX from the project window to change the import settings
- Under the Rig tab choose "Humanoid" for any human characters and "generic" for non humanoids
- Select "Create From This Model" to create an animation Avatar and apply
- Unity can sometimes incorrectly use the root bone as the hips or miss certain joints in their humanoid system press "Configure" under Avatar Definition and check that all bones are correctly assigned.
- Press apply when you are done configuring the import settings



* **Guidelines for exporting and importing animation from Maya to Unity:**
- Generally follow the above guidance with some differences
- ONLY select the root joint to export as an FBX. Do not select any mesh or controls
- Ensure "Bake Animation" is checked under the Bake Animation tab and correctly contains your entire animation length
- Import the animation FBX
- In the Rigging import settings match the animation type to the target model's animation type (Humanoid animation for a humanoid character etc)
= Under "Avatar Definition" choose "Copy From Other Avatar" and select the avatar you are assigning the animation to
- In the "Animation" tab you can rename your animation clip and adjust other settings for the animation sequence
- Apply these changes when you are done



* **Guidelines for importing textures into unity**
- Ensure texture files are saved as PNG
- Place in the "Materials" Asset folder in a necessary subfolder of your choosing
- Set max size of texture file
- If texture uses Alpha channel
  - Ensure "Alpha Source" is set to "Input Texture Alpha"
  - Tick "Alpha is Transparency"
- Apply texture to material of mesh
- If backface culling needs to be turned off
  - Set material shader to Custom -> CullOffTransparency

### Emperor - Gallienus
* **Model**
<img width="403" height="626" alt="image" src="https://github.com/user-attachments/assets/e23fc304-61a6-4012-a4d9-2e3b5d87bea6" />
<img width="228" height="632" alt="image" src="https://github.com/user-attachments/assets/1818d8d6-49bc-4910-912b-22337ecb9407" />
<img width="339" height="624" alt="image" src="https://github.com/user-attachments/assets/0fbba199-09a5-468e-828e-e38be4a8afc8" />

* **Texture**
<img width="512" height="512" alt="Gallienus_Body" src="https://github.com/user-attachments/assets/83c3aad2-342f-4284-943a-fe6ee2eb93bd" />
<img width="512" height="512" alt="Gallienus_Clothes" src="https://github.com/user-attachments/assets/f767a09c-9d9d-422e-a2f4-6cc35887a3ad" />
<img width="512" height="512" alt="Gallienus_Face" src="https://github.com/user-attachments/assets/596930be-569b-4068-994a-f07b4914846f" />

* **In-Game**
<img width="384" height="530" alt="image" src="https://github.com/user-attachments/assets/35cd8039-fc9a-45b0-bab5-42479e370abe" />


### Mech - Vulcani
**Model**
* **Mech Model**
<img width="237.6" height="286.4" alt="Screenshot_2026-05-01_202425" src="https://github.com/user-attachments/assets/a275e346-5857-412f-8bce-046eba9a73cb" />
<img width="134.21" height="286" alt="Screenshot_2026-05-01_202436" src="https://github.com/user-attachments/assets/6b438b3b-8e10-4a34-9c06-b438b1136de1" />
<img width="242.06" height="286" alt="Screenshot_2026-05-01_202415" src="https://github.com/user-attachments/assets/e2b214d7-6765-4dc8-b77e-f50b6a711114" />
<img width="174.16" height="286" alt="Screenshot_2026-05-01_202443" src="https://github.com/user-attachments/assets/b86f56ee-f963-443d-85ca-f81b94e35047" />

In game screenshots:
- Player
<img width="538.4" height="262" alt="Screenshot 2026-05-09 222904" src="https://github.com/user-attachments/assets/d485c05b-0835-4459-aac3-8777cd870210" />

- Enemy
<img width="537.6" height="252.8" alt="Screenshot 2026-05-09 222942" src="https://github.com/user-attachments/assets/e492aa8f-34a3-4b3a-b4e7-bb3a6d613f55" />

* **Texture**

### Enemy - Basic Model
* **Model**
* **Texture**

### Facade Buildings
* **Models**
* **Texture - Trim Sheet**

### Temple
* **Model**
* **Texture**

### Destructible Buildings
* **Models**
* **Textures**
***

### Environment Assets
* All of the current environment assets are objects created with Unity's ProBuilder package.
* In game screenshots:
<img width="866" height="547" alt="image" src="https://github.com/user-attachments/assets/81d081a3-4898-4127-8d1c-ed2be8b1ee63" />
<img width="864" height="562" alt="image" src="https://github.com/user-attachments/assets/842883bc-2846-4c9a-a3eb-7128041c7505" />
<img width="1007" height="486" alt="image" src="https://github.com/user-attachments/assets/18849bc6-9eb5-4fc6-9f45-9348dc81c51a" />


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
* Run.anim (not implemented)

### Automatum Animation
* Plap.anim

### Enemy Animation
* Plap.anim

***
## UI
All UI objects are located under the GameManager.prefab.

### MainMenuUI

* RobertImage
* MainText
* StartButton (linked to GameManager.cs script)
* QuitButton (linked to GameManager.cs script)
* TutorialText (1)
* TutorialText (2)
<img width="538.8" height="300.45" alt="Screenshot 2026-05-09 231729" src="https://github.com/user-attachments/assets/5ce2fbc5-c315-4cc9-b1fd-53bd916d7124" />

### LevelUI

* PlayerHealthScrollbar (Red)
* MechHealthScrollbar (Red)
* SignalStrengthScrollbar (Blue)
* DistrictHealthScrollbar (Green)
<img width="509" height="288" alt="Screenshot 2026-05-10 134003" src="https://github.com/user-attachments/assets/8c33e170-6ca1-4432-b1cf-9748db0ecaa0" />

The stats text displayed on the scrollbars is updated in the UpdateUIStats.cs script.

### PauseMenuUI

* PauseText
* ResumeButton (linked to UIManager.cs)
* MainMenuButton (linked to GameManager.cs)
* QuitButton (linked to GameManager.cs)
<img width="560" height="317" alt="Screenshot 2026-05-10 133211" src="https://github.com/user-attachments/assets/a72c684d-fcc8-4aca-91c9-d6e751b8b263" />

### GameOverUI

* YouLoseText
* RestartButton (linked to GameManager.cs)
* MainMenuButton (linked to GameManager.cs)
* QuitButton (Linked to GameManager.cs)
<img width="561" height="313" alt="Screenshot 2026-05-10 133753" src="https://github.com/user-attachments/assets/3ffba503-01da-4fe0-b4a4-6ff2a717bf3a" />

### LevelCompletedUI

* CongratulationsText
* RestartButton (linked to GameManager.cs)
* MainMenuButton (linked to GameManager.cs)
* QuitButton (linked to GameManager.cs)
<img width="561" height="312" alt="Screenshot 2026-05-10 133704" src="https://github.com/user-attachments/assets/44afa662-04ee-436e-a3e7-9893e8d693f6" />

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
* Responsible for calculating the District health. 
* Manages the loss condition when the District health reaches zero.

MissionManager.cs
* Responsible for spawning new waves of enemies.
* Manages the win condition when all waves of enemies have been destroyed.

State.cs
* A state machine script. 
* Is referenced by the EnemyController.cs script to change the enemy behaviour state (Patrol, Chase, and Attack).

UIManager.cs
* Responsible for toggling the UI overlays for each scene/menu (is called by the Game Manager script). 
* Sets the cursor visibility for each scene/menu.
* Also manages pausing/resuming.

UpdateUIStats.cs
* Responsible for updating the in-game UI to show the Player, Mech and District Health, as well as the Secondary Controller's Signal Strength as it changes.  

HitStopManager.cs
* Adds a very subtle little freeze frame on every hit to enhance the combat.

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
* Handles the Enemy AI behaviour and state system.

### Combat
HealthBase.cs
* Acts as the central damage-handling system for all destructible entities.
* Shared health logic for all entities.
* Stores health values.
* Applies damage logic.
* Triggers death conditions.
* Requires derived classes to define their own Die() function.

Damageable
* Defines a universal contract for anything that can take damage.
* Ensures all damageable objects implement a consistent method.
* Only guarantees that a class can receive damage.

Health.cs
* Implements standard animate object behaviour (player, mech, enemies)
* Handles death behaviour for characters.
* Disables movement, physics, and interactions on death.
* Acts as a standard "unit health" system.

Building.cs
* Handles destructive inanimate objects such as buildings and structures.
* Tracks structural integrity.
* Handles destruction and removal from world systems.

CombatBase.cs
* Acts as the bridge between attack logic and health systems.
* Detects hit targets (via overlap or triggers)
* Applies damage through Damageable.cs
* Handles attack timing (wind-up, hit frame, recovery)

MechCombat.cs
* Links to CombatBase.cs.

EnemyCombat.cs
* Links to CombatBase.cs.

CollateralDamageZone.cs
* Is on the EnemyBase prefab to damage the player if they get too close.
* Damages only the Imperator, not the Automatum.

***
## Rigging

### Creating rig skeleton

**Use the create joints tool and create necessary joints along the model**
- Ensure you have a Root joint set at 0,0,0 in the scene
- Ensure that joints have been correctly positioned on the model, snap to projected center can help with this
- If joints are too small/large you can use the Radius setting to adjust their size to help with visibility

**Create your joint hierarchy**
- Go through and parent your joints to one another in a chain the makes sense for the model
- Root joint MUST be the top of the hierarchy 
- If you need to adjust joint locations after parenting use the "D" hotkey to help move them in isolation of the rest of the skeleton
- Ensure your joints have clear and consistent names
<img width="613" height="755" alt="image" src="https://github.com/user-attachments/assets/745f86e0-a5e7-40d5-a7c0-0d5b45ae8c23" />

**Joint Orientation**
- Select joints and use Display -> Transform Display -> Local Rotation Axes to see the joint orientation (re-do this to hide them again)
- Freeze transforms of the joints first
- Use the Orient joint tool settings to correctly set up orientation
- Recommend watching the relevant sections of this video for more precise instructions https://youtu.be/FN05iGspldI?list=PLgala72Uap1p0U_nBa20OzBx7yC0NOYJW&t=112

**Rotation Order**
- Use the attribute editor to set the rotation order
- The Gallienus rig uses XYZ for limbs and accessories and YZX for the hip up to the head

**Mirror Joints**
- Use the mirror joint tool options
- use the settings YZ, Behaviour
- Assuming your names label left/right use the replace name option to quickly rename the mirrored joints to the correct side

**Bind Mesh**
- Freeze transforms and delete history of the mesh
- Use the bind skin options
- Max influences must be set no higher than 4 for Unity
- Gallienus rig used these settings
<img width="551" height="374" alt="image" src="https://github.com/user-attachments/assets/ff4282d3-59b2-46fa-9da4-d790c64b6aee" />

**Adjust the skin weights through weight painting**
 