# Core Mechanics
## Dual-Control System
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
* Imperator/Automatum Mode switch: Tab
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
* Destructible buildings contributing to "district health"

Enemies will prioritise:
* The Automatum (primary threat)
* Buildings (secondary target when Automatum is out of range)

Destroying buildings reduces district integrity, contributing to mission failure conditions.

## Mission + Objective Structure
Missions are built around:
* Defending district health
* Surviving enemy onslaught
* Protecting key structures
* Eliminating hostile units

Failure conditions include:
* Automatum destruction
* Imperator death
* District collapse

***
# Primary Character (Imperator Gallienus)
## Role: Tactical / Vulnerable Controller
The Imperator does not directly engage in combat. Instead, he functions as the external pilot and command unit of his Automatum. Essentially, he is exposed inside the battle zone, directing a giant weapon that he does not physically control. 
* Modern controls with a more PS2 feel - free movement
* Emperor's Legally Mandated Double Jump Ability

## Playstyle
### Strategic Positioning
* Must stay within safe zones of the environment
* Avoid direct engagement with the enemy
* Reposition to maintain signal stability

### High Vulnerability
* Cannot fight enemies directly
* Will take damage from: Collateral; Environment hazards; Falling or unsafe positioning (currently, only a very primitive collateral is implemented)

### Automatum Dependency
* All offensive power is delegated to the Automatum
* Losing control or proximity reduces effectiveness

### Risk/Reward Loop
* Staying closer improves signal stability
* But increases exposure to danger
###
***
# Secondary Character (Automatum Vulcani)
## Role: Heavy Combat Unit
The Automatum is the Imperator's main combat tool and acts as the physical embodiment of power in the world. Essentially, the Automatum is a massive controllable weapon that might squish you like a bug.

## Playstyle
### Combat-Driven Movement
* Tank controls with momentum and inertia
* Directional turning and weight-based control
* Required positioning rather than agility

### Melee Combat System
* Only melee (for now). Ancient Rome doesn't yet have a stick big enough for a javelin.
* Wind-up -> impact -> recovery
* Heavy impact feel
* Simple 1->2->3 hit combo with scaling damage
* Attack lunge and knockback

### Environmental Interaction
* Can destroy buildings
* Engage enemy units directly
* Shapes battlefield through destruction (mechanic pending)

### Aggro Magnet
* Enemies primarily target the Automatum
* Automatum acts as the frontline distraction and damage source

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

Upon launching the game the player is met with our main menu/senate screen. The screen acts as a way to tell players the controls of the game and what the objective is. There are also buttons to start the game and quit the game. Pressing start loads the player into District One.

District One acts as an example of the type of general gameplay players can expect from Imperatoris Automatum. As communicated to the player on the Main Menu, players are expected to navigate around the environment, using the Automatum to destroy enemies around the stage and protect Temples from destruction. District One also serves as a small tutorial of sorts, gently introducing the player to mechanics and expectations of them to succeed. Pressing pause will allow them to restart, resume gameplay or return to the Main Menu.

Loading into District One the player will be in a city environment separated from the Automatum, ahead of them is a single path with an enemy and a Temple in sight. The player will also be able to see their current health, the Automatum health, strength of the signal between them and the Automatum and the general health of the district. Navigating down the path the player comes across a block in the way that the player must jump over to proceed. Continuing along the path the player will then be able to see the first temple in sight. Getting too close to the enemy will cause damage to the player, however there are nearby boxes for the player to jump up to access a building rooftop to get to safety. Sticking to the rooftops, the player will be able to see the Automatum nearby, in order to begin controlling it the player must swap to Automatum mode. If they are too far away the Automatum will barely move, reflected by the low Signal Strength. Players learn through this interaction that they must balance their distance to the Automatum while also keeping themself safe. Swapping to the Automatum the player is able to move it using WASD and also lunge forward to attack. The player is now capable of protecting the first Temple from the nearby enemy by engaging it in combat. If players are careless they will notice that their attacks are able to deal damage to the Temple, so they must consider the position of the Automatum and the direction of their attack. After defeating the enemy the player is able to proceed to the next area of the stage.

Navigating through the streets the player will come across a fork in the road. Both paths lead to more enemies and a Temple to protect, the player is free to decide which direction they go down.

The path on the right leads to an open zone with more enemies to destroy. In the middle of this zone is a cluster of buildings the player is able to access the roofs of by using some nearby boxes to jump up, giving them a good vantage point of the entire zone to manage the Automatum from while maintaining healthy signal distance. Continuing through this area leads to the other open area with the final Temple to protect on this level.

Proceeding to this final area from the initial fork in the road allows the player to enter the last zone from a vantage point by jumping across archways, fallen pillars and rooftops. The middle of the area can be accessed through more platforming. The player may notice that some jumps can only be succeeded by double jumping. Destroying the enemies in this zone the player will learn that certain groups of enemies can spawn in waves and must fight a second wave of enemies in this location.

Defeating all enemies on the map without dying, or having every temple destroyed allows the player to win.
