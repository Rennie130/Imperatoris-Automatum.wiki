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