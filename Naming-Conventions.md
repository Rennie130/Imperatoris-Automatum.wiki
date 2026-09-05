## Naming Types

Camel case (camelCase)
- Example: examplePlayerController, maxHealthPoints, endOfFile

Pascal case (PascalCase)
- Example: ExamplePlayerController, MaxHealthPoints, EndOfFile

Snake case (snake_case)
- Example:  example_player_controller, max_health_points, end_of_file

***

## File Naming Conventions

**Folder**

PascalCase


**Art Assets**

snake_case



**Sounds Assets** 

snake_case



**Scripts**

PascalCase



**Scene Elements**

PascalCase


***

## Script Naming Conventions

**Local Variables**

camelCase


**Class Names**

PascalCase



**Method Names**

PascalCase



**Method Parameters**

camelCase

***

## Code Formatting
**Header Attribute**
* Use this [PropertyAttribute] to add a header above some fields in the Inspector.
* Used to organise and differentiate between different variables and their uses. 
* Keep these at the top of the script where these variables should be declared.

**Declaring Variables**
* When declaring variables at the top of the script, public variables are declared first, and then private variables are declared below the public variables.

***

## Model Rigging Naming Conventions
**Deformation Joints**

snake_case
* end with the suffix "jnt" e.g. head_jnt
* chain of joints should be numbered 01, 02, 03 etc. e.g. neck_01_jnt, neck_02_jnt etc.
* Label joints on the left and right with L and R e.g. hand_L_jnt, finger_02_R_jnt etc.
