# Requirements Document
Unity Development Game: Ambedo

Thomas Dykstra - 



Alexander Pattison - 001403728

Corey Szeto -  400025728

Zhiwen Yang -  400023048

Jiaan Zhang - 400006216  

**Instructor:** Dr. Jacques Carette  

**Course:** Software Engineering & Game Design

**Date:** 2019-10-20  
  
## The Purpose of the Project
### Overview
Project Ambedo is a final year capstone project that is currently being developed by team Nodus Tollens. This team consists of five students attending McMaster University and are all enrolled in the Software Engineering and Game Design program. This project is mandatory in order to complete the requirements of the program and gives students the opportunity to apply their knowledge in a year long project.

### Goals
The purpose of this project is to challenge students to implement all the knowledge acquired about Software Engineering and Game Design and successfully apply it into making a video game. This will include requirements gathering, design, prototyping, testing, documentation and coding. The goal of Ambedo is to provide players with an experience where they can discover a mysterious and terrifying world, learn how to maneuver and survive within it and truly understand that the choices and decisions they make within the game have a lasting impact on the events and the character they play.


## Stakeholders
### Dr. Jacques Carette, McMaster University
Dr. Carette is the main administrator and professor for the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. Requirements and project deliverables/deadlines are designated by him and grading of the final project will also be done by him.
### Sasha Soraine, McMaster University
Teaching Assistant for the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. She will aid Dr. Carette in providing information about project deliverables, help students by providing valuable feedback and will also help in marking deliverables.
### Developers (Team Nodus Tollens)
The developers of Ambedo:  this team consists of five people enrolled in the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. The members are Thomas Dykstra, Alexander Pattison, Corey Szeto, Tim Zhang and Zhiwen Yang. The game, the deliverables and the content will be made by these members and will be presenting a live demo of Ambedo at the end of the year to a panel of judges who have experience in the video game field. The team will be responsible for designing, requirements gathering, documentation, developing, prototyping, testing and organizing the task distribution amongst the members.

### Players/Users
The target demographic for Ambedo will be of the rating Teen (according to ESRB standards) and will also include people who are familiar with PC gaming and understand the basic movement controls of a generic platformer. 
### Testers
Testers will provide valuable feedback as to whether or not the game is providing the intended player experience. They will also provide any suggestions for improvements, any major bugs found and any other general info they can provide in their evaluation of the game. Team Nodus Tollens will also do thorough testing of the game (both manual and automated) to ensure the game runs smoothly and correctly.
### Judges Panel
The judges will be evaluating the game at the end of the course. They will be given a live demo of Ambedo and will also potentially have the opportunity to play the game themselves. The judges will have significant experience in the field of video games and specifically the game design process. Their evaluation will be taken into consideration in the final grading of the capstone project.

## Mandated Constraints
**All constraints provided by Dr. Carette must be accounted for and demonstrated in the deliverables throughout the year and the final project.**

### Solution Constraints
The game must be developed using the Unity game engine and the final product must be able to run on a computer.  

### Implementation Environment
The game must run on either a Windows operating system to ensure accessibility to the game. The primary form of control will be a keyboard.

### External Resources
Any external assets or content at all must be properly and accurately credited. External resources can only be used if academically allowed and is licensed for academic use. 

### Schedule Constraints
All deliverables must be completed on time according to the deadlines provided by Dr. Carette and will be graded as such. The final game must be finished before the final deadline (2020 Winter Term.)

### Budget Constraints
There are no budget constraints for the project. External assets can be purchased for use if appropriate but must also be properly and accurately credited.

### Final Product Constraints
The final product must have at least 15 minutes of gameplay in which a new user could both learn and play the game for the duration. This demo will be presented to the judges panel at the end of the winter term.

## Naming Conventions and Terminology

### 2D - Platformer
A style of game where players can move in a 2D space (up, left, down and right) and can walk, run, jump and climb around their environment.
 
### Morality
The scale used to determine the evilness of a ghost. All ghosts will begin at neutral morality and can only go down from there. They lose their morality by commiting sinful acts such as murder. The lower the morality a ghost has, the stronger they will become. The ghosts will also lose their sanity and sense of themselves as their morality decreases. The state of the character’s morality at the end of the game will determine the ending of the game.

### Ghosts
The entities that exist within the world of Ambedo. Ghosts are not immortal and can perish by being slain or die to light. If ghosts stay too long in light, their bodies will disintegrate and they will die. Ghosts can kill other ghosts and will become stronger in doing so. However, they will also lose their morality when acts of murder are comitted. As ghosts lose their morality, they will also lose a sense of themselves and the environment around them will slowly start to become a part of their bodies and disfigure them.

### Nodus Tollens
The name of the world that the game Ambedo takes place in. It has significant meaning to the overall theme of the game and is a world filled only with ghosts. It is a hostile and cruel world. Ghosts can kill other ghosts and will become stronger in doing so. However, they will also lose their morality when acts of murder are comitted. 

### Unity (Game Engine)
Unity is a cross-platform game engine developed by Unity Technologies. 
### Personal Computer (PC)
A personal computer (PC) is a multi-purpose computer which will be the main and intended platform of play for the game Ambedo.
### Hit Points/Health Points (HP)
A scale used to determine how many hits a player can take. Players will start off with only being able to take one hit and can acquire more hit points as they kill more bosses.
### Level
Each level will have a platforming and combat aspect, as well as a final boss at the end of each level. There will be 6 levels throughout the whole game.
### Special Ranged Weapon
In every level, there will be a special ranged weapon that players can find and pick up. This item is a single use item and will be consumed upon use.

## Relevant Facts and Assumptions
### Relevant Facts
* The Unity game engine is free to use and will be used for academic purposes.
* The Unity game engine has an asset store that features both free and purchasable assets. All assets used from this store will be properly credited and will only be used for academic purposes.

### Assumptions
* Players will have a basic knowledge of platformers and the use of a keyboard to move a character (i.e. arrow keys)
* Models and assets may not be original.
* There will be a minimum of 15 minutes of gameplay in the final product for the final demo at the end of the Winter term.


## The Scope of the Work
### Existing Inspirations
**Undertale**
A Role-Playing game where the player’s decisions has a huge and lasting impact on the story, the characters in the world and the outcome of the game. The player’s decision on how they want to play the game also greatly impacts the mechanics within the game. Ambedo aims to give players a very similar experience and is notable inspired by Undertale. Ambedo will also make use of a morality system similar to the one in Undertale.

**Limbo**
A 2D side-scrolling platformer where the player must survive a mysterious and cruel world. Ambedo takes heavy inspiration from the melancholic and gloomy art style, as well as the hostile and dangerous environment. Ambedo will have a heavy emphasis on puzzle solving during the platforming aspect of the game.

**Little Nightmares**
Another platformer where the player plays a little girl who must survive in a world filled with treacherous creatures who will not hesitate to consume her if they find her. This feeling of helplessness and the horrifying monsters are a huge inspiration for the monsters that will be features in Ambedo. Similar to Little Nightmares, Ambedo will have a variety of enemies that will look terrifying and disfigured.

### Context of the Work
* The final product can continue to be developed even after the end of the Winter term.
* Ambedo should showcase and demonstrate the aptitude of the students with regards to Software Engineering and Game design as a whole.
* The team will use all they have learned from their own gaming experiences, content taught in schools and knowledge acquired about game design in order to successfully deliver the intended player experience to the various stakeholders.

## The Scope of the Product
### Product Boundary
* The final version will be a single world with 6 levels that each features their own unique challenges and a final boss.
* The product will not be commercially viable and will solely be compatible on the PC.
* It will only include the main story mode and players will not be able to start a new game from a previously passed checkpoint.


### Product Use Case (PUC) Table
 
| PUC | PUC Name      | Actor(s) | Input/Output                             |
| ----|:-------------:| :--------:|:----------------------------------------:|
| 1   | Move Camera   | Player 1 | Key Input(IN), Camera Position x,y (OUT) |
| 2   | Move Player   | Player 1 | Key Input(IN), Player Position x,y (OUT) |
| 3   | Jump          | Player 1 |                                          |
| 4   | Interact  | Player 1 |                                          |
| 5   | Attack   | Player 1 | Key Input(IN), Hit Bool(OUT)|
| 6   | Pause Game   | Player 1 | Key Input (IN), Game Status (OUT)|
| 7   | Unpause Game | Player 1 | Key Input(IN), Game Status (OUT) |
| 8   | Change Options  | Player 1 |                                          |
| 9   | Quit to Main Menu  | Player 1 | Key Input(IN), Game Status (OUT) |
| 10   | Quit to Desktop | Player 1 | Key Input (IN), Game Status (OUT) |
| 11   | Kill Enemy  | Player 1 | Enemy Health (IN), Enemy Status (OUT) |
| 12   | Kill Boss | Player 1 |                                          |
| 13   | Damage Enemy  | Player 1 |                                          |
| 14   | Damage Boss  | Boss | Damage(IN), Boss Health(OUT)|
| 15   | Player Dies  | Player 1 | Player Health (IN), Player Status (OUT) |
| 16   | Player Respawns | Player 1 | Player Status (IN), Player Location x,y (OUT) |
| 17   | Reach Checkpoint  | Player 1 |                                          |
| 18   | Touch Light   | Player 1 | Player Status(IN), Light Damage(IN), Player Health(OUT) |
| 19   | Push Object  | Player 1 | Keyboard Input (IN), Object Position (OUT) |
| 20   | Pick Up Object  | Player 1 | Keyboard Input (IN), Player Holding Boolean (OUT) |
| 21   | Drop Object  | Player 1 |                                          |
| 22   | Climb Ladder  | Player 1 |                                          |
| 23   | Fire Weapon  | Player 1 | Key Input(IN), Ammo Remain(IN),Hit Bool(OUT), Ammo Left(OUT) |
| 24   | Enter Cutscene | Player 1 | Game Status (IN), Cutscene Start Boolean (OUT) |
| 25   | Exit Cutscene   | Player 1 | Cutscene End Boolean (IN), Game Status (OUT) |
| 26   | Enter Level  | Player 1 |                                          |
| 27   | Exit Level | Player 1 | Key Input(IN), Game Status (OUT) |
| 28   | Damage Player from Light   | Player 1 | Light Damage Contact (IN), Player Health (OUT) |
| 29   | Damage Player from Enemy/Boss  | Enemy/Boss | Enemy/Boss Damage Contact (IN), Player Health (OUT) |
| 30   | Heal Player  | Player 1 |                                          |
| 31   | Start New Game   | Player 1 |                                          |
| 32   | Enemy Attack  | Enemy| Player Position(IN), Hit Bool(OUT) |
| 33   | Boss Attack  | Boss | Player Position (IN), Boss Hit Bool (OUT) |
| 34   | Enemy Move   | Enemy| Player Position (IN), Current Enemy Position (IN), Enemy Position (OUT) |
| 35   | Boss Move  | Boss |                                          |
| 36   | Enemy Touch Light | Player 1 | Enemy Status(IN), Light Damage(IN), Enemy Health(OUT) |
| 37   | Player Interact with Button   | Player 1 | Keyboard Input(IN), Door or Area Status(OUT) |
| 38   | Skip cutscene   | Player 1 | Keyboard Input (IN), Game Status (OUT) |
| 39   | Player upgrade (Health/Damage)  | Player 1 |                                          |
| 40   | Load Level   | Player 1 |                                          |
| 41   | Start Game  | Player 1 | Key Input(IN), Initial Game Conditions(OUT) |
| 42   | Delete Save File  | Player 1 | Key Input(IN), Save File Existence(OUT) |     
| 43   | Load title screen  | Player 1 | Game Status(IN), Menu display boolean (OUT) |


### Individual Product Use Cases

| PUC No. 1     | Event: Move Camera |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Player moves and the camera follows.|
| Preconditions | Game is in playable mode. |
| Procedure     | 1. Player moves. |
| Outcome       | Camera will pan to the 2D vector x,y position of the character.                             |

| PUC No. 2     | Event: Move Player |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Key Input of binded keys for movement.|
| Preconditions | Game status is in play mode and player is in-game inside the map.|
| Procedure     | 1. Game status is in play mode. <br /> 2. Player presses an arrow key. |
| Outcome       | Player Position (2D Vector x,y) will move in the designated direction for the duration the key is held.|

| PUC No. 7     | Event: Unpause Game |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Player presses escape key to return back to the game. |
| Preconditions | Game Status must be in pause mode. |
| Procedure     | 1. Player presses Escape key. |
| Outcome       | Game status will return back to play mode and the player will exit the options menu. |

| PUC NO. 11    | Event: Kill Enemy |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Player attack contacts enemy and enemy takes damage bringing it to below zero. |
| Preconditions | Enemy is alive and its health is above zero. |
| Procedure     | 1. Player presses attack button <br /> 2. Attack hits enemy |
| Outcome       | Enemy health falls to zero and dies. The enemy death animation is played and is removed off of the screen and its death is saved to the save file. |

| PUC NO. 16    | Event: Player Respawns |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Player dies and Player Respawn is triggered. |
| Preconditions | Game status must be in play mode and player respawn must have been triggered by player death. Save file must have the most recent checkpoint. |
| Procedure     | 1. Player dies. <br /> 2. Player respawn is triggered.|
| Outcome       | Player respawns at most recent checkpoint. Player position is moved to the x,y of the checkpoint. |

| PUC NO. 20   | Event: Pick up Object |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Player press interaction key and the player is nearby an object that can be picked up. |
| Preconditions |Game status is in play mode. Object can be picked up. Player position is near to the object position. |
| Procedure     | 1. Player move near to the object position.<br /> 2. Player hold the interaction key to hold the object|
| Outcome       | Player model will have object in hand and the player model will have isHolding to true. |

| PUC NO. 25   | Event: Exit Cutscene |
|:-------------:|---------------------------------------------------------------|
| Trigger       | Cutscene ends |
| Preconditions | Game status is in cutscene mode and cutscene is playing. |
| Procedure     | 1. Cutscene plays until the end |
| Outcome       | Cutscene ends and game status returns to game mode.  |



## Functional Requirements

## Look and Feel Requirements
### Appearance Requirements

### Style Requirements

### Requisite Assets
**Audio**

**Visual**


## Usability and Humanity Requirements
### Ease of Use Requirements

### Personalization Requirements


### Learning Requirements


### Understandability and Politeness Requirements

### Accessibility Requirements


## Performance Requirements
### Speed and Latency Requirements

### Precision or Accuracy Requirements

### Reliability and Availability Requirements

### Robustness or Fault Tolerance Requirements

### Capacity Requirements

### Scalability and Extensibility Requirements

### Longevity Requirements

## Operational and Environmental Requirements
### Release Requirements
### Expected Physical Environment

## Maintainability and Support Requirements
### Maintenance Requirements
### Supportability Requirements
### Adaptability Requirements

## Security Requirements

## Cultural Requirements

## Legal Requirements
### Compliance Requirements
### Standards Requirements

## Project Schedule

## Risks

## Costs

### User Documentations and Training
## User Documentation Requirements
## Training Requirements

