* What does combat interactions look like? Knockback? Does player have Knockback when it receives damage from enemy? etc._

# Mechanics
## Switching Perspectives - Dual-Control System
The player alternates between two roles:
* **Primary Character (Imperator)**
* **Secondary Character (Automatum)**

Only one can be directly controlled at a time.

Switching modes changes:
* Input handling
* Camera behaviour
* Movement systems
* Combat responsibility

## Controls
Imperatoris Automatum is currently built with a Keyboard and Mouse controller scheme in mind.

* Movement: WASD
* Move camera: Mouse movement
* Jump/Double jump: Spacebar
* Imperator/Automatum Mode perspective switch: Tab
* Attack: Left mouse button
* Pause: Escape

## Signal Link System
The Imperator and Automatum are connected via a **signal tether system**, representing command strength and stability.

Signal affects:
* Attack speed
* Responsiveness of Automatum actions
* Combat fluidity under stress

A strong signal produces fast, precise mech control, while weaker signals introduce delay and reduced responsiveness.

## Environmental Combat System
The battlefield is a destructible district space containing:
* Enemy units
* Destructible buildings. Some destructible buildings, such as Temples, contribute to "District Health".

Enemies will prioritise:
* The Automatum (primary threat)
* Buildings (secondary target when Automatum is out of range)

Destroying buildings reduces district integrity, contributing to mission failure conditions.
***

# Gameplay
## Mission + Objective Structure
Missions are built around:
* Defending district health
* Surviving enemy onslaught
* Protecting key structures
* Eliminating hostile units
*Defeating the final "Boss" enemy.

Failure conditions include:
* Automatum destruction
* Imperator death
* District collapse (destruction of all temples)

## Primary Character (Imperator Gallienus)
### Role: Tactical / Vulnerable Controller
The Imperator does not directly engage in combat. Instead, he functions as the external pilot and command unit of his Automatum. Essentially, he is exposed inside the battle zone, directing a giant weapon that he does not physically control. 
* Modern controls with a more PS2 feel - free movement
* Emperor's Legally Mandated Double Jump Ability

###  Playstyle
**Strategic Positioning**
* Must stay within safe zones of the environment
* Avoid direct engagement with the enemy
* Reposition to maintain signal stability

**High Vulnerability**
* Cannot fight enemies directly
* Will take damage from: Collateral; Environment hazards; Falling or unsafe positioning (currently, only a very primitive collateral is implemented)

**Automatum Dependency**
* All offensive power is delegated to the Automatum
* Losing control or proximity reduces effectiveness

**Risk/Reward Loop**
* Staying closer improves signal stability
* But increases exposure to danger

## Secondary Character (Automatum Vulcani)
### Role: Heavy Combat Unit
The Automatum is the Imperator's main combat tool and acts as the physical embodiment of power in the world. Essentially, the Automatum is a massive controllable weapon that might squish you like a bug.

### Playstyle
**Combat-Driven Movement**
* Tank controls with momentum and inertia
* Directional turning and weight-based control
* Required positioning rather than agility

**Melee Combat System**
* Only melee (for now). Ancient Rome doesn't yet have a stick big enough for a javelin.
* Wind-up -> impact -> recovery
* Heavy impact feel
* Simple 1->2->3 hit combo with scaling damage
* Attack lunge and knockback

**Environmental Interaction**
* Can destroy buildings
* Engage enemy units directly
* Shapes battlefield through destruction (mechanic pending)

**Aggro Magnet**
* Enemies primarily target the Automatum
* Automatum acts as the frontline distraction and damage source

## Enemy
### Spawning
**Zones**

### Movement
**Patrol State**

### Combat
**Attack Mech State**
**Attack Temple State**
**Combat Style**

## Boss Enemy
### Spawning
**Final Zone**
* The Boss enemy will spawn on a specific spawn point in the final Zone.
### Movement
**Patrol State**

### Combat
**Attack Mech State**
**Attack Temple State**
**Combat Style**
***

# Core Gameplay Loop
1. Player positions Imperator safely
2. Automatum engages enemies and destroys threats
3. Imperator maintains signal stability
4. Enemies pressure Automatum and environment
5. Player constantly balances distance, risk, and control strength
6. Mission outcome depends on both survival and district integrity
***

# First 5 Minutes of Gameplay

Upon launching the game, the player is met with our main menu/senate screen. The screen serves as a tutorial, explaining the game's controls and the objective. There are also buttons to start the game and quit the game. Pressing start loads the player into District One.

District One acts as an example of the type of general gameplay players can expect from Imperatoris Automatum. As communicated to the player on the Main Menu, players are expected to navigate the environment, using the Automatum to destroy enemies and protect Temples from destruction. Pressing pause will allow them to restart, resume gameplay or return to the Main Menu.

Upon loading into District One, the player will be in a city environment, separated from the Automatum. Ahead of them is a single path with an enemy and a Temple in sight. The player can view vital stats in the level UI, such as health and signal strength. As the player navigates down the path, they come across a block that must be jumped over to proceed. Getting too close to the enemy will cause damage to the player, but there are nearby boxes for the player to jump up for safety. From here, the player can see the Automatum nearby. To begin controlling it, the player must switch to Automatum mode. If they are too far away, the Automatum will barely move, reflected by the low Signal Strength. Swapping to the Automatum, the player can move it with WASD and attack with the left mouse button to attack. The player can now protect the first Temple from the nearby enemy by engaging it in combat. If players are careless, their attacks will deal damage to the Temple, so they must consider the position of the Automatum and the direction of their attack. After defeating the enemy, the player can proceed to the next area.

As the player navigates the streets, they will come to a fork in the road. Both paths lead to more enemies and a Temple to protect; the player is free to choose which path to take.

The path on the right leads to a zone with more enemies to destroy. In the middle of this zone is a cluster of buildings that the player can access by using nearby boxes to jump up, giving them a good vantage point of the entire zone. Continuing through this area leads to the other open area with the final Temple to protect on this level.

Proceeding to this final area from the initial fork in the road allows the player to enter the last zone from a parkour vantage point. The player may notice that some jumps can only be succeeded by double jumping. Destroying the enemies in this zone, the player will learn that certain groups of enemies can spawn in waves and must fight a second wave of enemies in this location.

Defeating all enemies on the map without dying or having every temple destroyed allows the player to win.

***