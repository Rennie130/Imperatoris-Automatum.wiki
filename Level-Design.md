# General Info
Levels in Imperatoris Automatum take place across the city of Rome, each stage intending to take place in the different Districts of Rome that you must protect.

<img width="1323" height="1014" alt="image" src="https://github.com/user-attachments/assets/94755ea7-4f9c-4478-a970-66c6a2003184" />

There is only one stage implemented into the game as of the prototype.

***
# District One - Level 1
* Currently, the game scope only accommodates 1 level, District One, which is split up into multiple subsections called "Zones".
* Each Zone spawns a preset wave of enemies which the player is required to defeat before moving onto the next Zone.
* Zones are blocked off by a blockade wall. Once the Zone is cleared, the blockade is destroyed, revealing the next Zone's entry.

## Legend

<img width="519" height="467" alt="Level Layout" src="https://github.com/user-attachments/assets/5f0c4233-0d10-4a35-9e8b-c9406cafd519" />

Yellow: Zone 1

Blue: Zone 2

Green: Zone 3

Purple: Zone 4

Red: Zone 5

Dark Blue: Zone 6 (Final Zone)

## Level Design
* In the case where we encounter a bug that flings the Mech into space as his collider moves under a ledge, we will block off the ledge with an invisible collider on an isolated layer. This layer will be turned on for the Mech, but turned off for the player, allowing the player to still traverse that territory. 
* A cluster of buildings has been placed in the middle of most Zones, creating a vantage point for the Emperor. To access these roofs, small obstacles have been placed across the map, with a focus on the middle clusters. This allows for some light parkour.
* The level is made up of 2 types of buildings: facade buildings and destructible buildings.
- Facade buildings are decorative filler buildings that enclose the Zones. They are there to prevent players from leaving the map and provide context for the Ancient Roman time period. 
- Destructible buildings and temples are buildings that affect the overall district health. They are attacked by enemies and require protection. If all the destructible buildings in the level are destroyed, the game is over.

### Zone 1 - Tutorial
* Zone 1 acts as a tutorial level, allowing players to familiarise themselves with the controls and the mechanics of the game. This Zone will have the fewest enemies, with only 1 wave. 

### Zone 2 - 5
* These Zones have various levels of difficulty and waves, slowly directing the player towards the last Zone. 

### Zone 6 - Final Boss Zone
* This Zone has multiple temples and numerous waves of enemies, making it the most difficult of all the Zones. Once the last wave of enemies in this Zone is defeated, the player has completed the level and can progress to the next level.

***
# Design Philosophy
* Our final District One level was inspired by the real layout of the Roman Forum. 
* We wanted a more linear progression, since players in the past have been confused by the direction of play. We also wanted clearer, dedicated Zones for the enemies to patrol, which required the Zones to be more enclosed. 

<img width="556" height="414" alt="ForumMap" src="https://github.com/user-attachments/assets/d8bafdf1-f653-4b7a-b037-cc74b6d9cb3b" />

_Encarta Reference Library 2002. "Forum"_

## Previous Iterations
* When creating the original test layout for District One, maps from games such as Dynasty Warriors came to mind.

<img width="504" height="494" alt="image" src="https://github.com/user-attachments/assets/45df5ff7-f303-4a29-a62e-905eb7e729ac" />

* The main idea was to create multiple connected zones for the player to travel between, each zone containing a temple that needs protecting from enemies in that location. Further along in development, the intent is to have the player continuously navigate through the stage and respond to threats as they spawn into the level.
There also needed to be action in between the main zones of the stage, so enemies have also been placed in sections with downtime.

* Since the player is vulnerable to the enemies and has no way of attacking back without the mech, the level has been designed in a way for the player to be able to reach higher ground around enemies to create space between them and the enemy and safely use the Automatum for combat.

***
### Tutorial
As District One was intended to be a tutorial, thought has been put into creating scenarios that introduce mechanics to the player. 


* In the starting zone the player must use the jump to progress with the rest of the level.
<img width="657" height="676" alt="image" src="https://github.com/user-attachments/assets/e79e8861-fb04-44c9-a3bf-3b9b2b6e734f" />



* The starting section is too dangerous for the player to be near the enemy, so they should seek higher ground and be able to find the Automatum to defeat the enemy
<img width="802" height="604" alt="image" src="https://github.com/user-attachments/assets/ca913f6d-189a-44ff-a8ee-44b96362f6bd" />



* Since the player must be mindful of the signal strength care has to be put into ensuring the player is able to maintain a good distance to the Automatum even at higher ground within main zones of the stage.

<img width="867" height="495" alt="image" src="https://github.com/user-attachments/assets/74cf0676-432f-4767-ba1a-3bf674fb607d" />



* The player can decide to destroy the Archway object in order to get to the enemy faster, but they risk loosing a safe way to get to the other building.

<img width="842" height="643" alt="image" src="https://github.com/user-attachments/assets/275fa790-6dd8-48d5-b81d-c88bf5633c9c" />



* The Roman Colosseum can be seen in the distance, acting as a large landmark for the player to feel inclined to navigate towards.

<img width="880" height="510" alt="image" src="https://github.com/user-attachments/assets/6a942993-5bb2-4472-b96c-146ed8c0c736" />
 

