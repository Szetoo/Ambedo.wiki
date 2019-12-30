# **Implementation 1**
## **Scripts can be found on the "thomas_develop" branch under "Ambedo/Ambedo (UNITY PROJECT)/Assets/Scripts/"**

### Functionality
 
| Requirement | Function      | Actor(s) | Location                         |
| ----|:-------------:| :--------:|:----------------------------------------:|
| 1   | Move Camera   | Player 1 | CameraMovement |
| 2   | Move Player   | Player 1 | PlayerMovementController |
| 3   | Jump          | Player 1 |  PlayerMovementController                                        |
| 4   | Interact  | Player 1 |  PlayerMovementController                                        |
| 5   | Attack   | Player 1 | PlayerMovementController)|
| 6   | Pause Game   | Player 1 | UIManager|
| 7   | Unpause Game | Player 1 | UIManager |
| 8   | Change Options  | Player 1 | UIManager                                         |
| 9   | Quit to Main Menu  | Player 1 |UIManager |
| 10   | Quit to Desktop | Player 1 | UIManager |
| 11   | Kill Enemy  | Player 1 | EnemyHealth |
| 12   | Kill Boss | Player 1 |    BossHealth                                      |
| 13   | Damage Enemy  | Player 1 |    EnemyHealth                                       |
| 14   | Damage Boss  | Boss | BossHealth |
| 15   | Player Dies  | Player 1 | PlayerHealthController |
| 16   | Player Respawns | Player 1 | PlayerHealthController |
| 17   | Reach Checkpoint  | Game |  CheckPointController                                        |
| 18   | Touch Light   | Player 1 | PlayerInteractionController |
| 19   | Push Object  | Player 1 | PlayerMovementController |
| 20   | Pick Up Object  | Player 1 |PlayerMovementController/PickUpByPlayer |
| 21   | Drop Object  | Player 1 |PlayerMovementController/PickUpByPlayer                                          |
| 22   | Climb Ladder  | Player 1 | In Progress                                       |
| 24   | Enter Cutscene | Player 1 | In Progress |
| 25   | Exit Cutscene   | Player 1 | In Progress |
| 26   | Enter Level  | Player 1 | UIManager/LoadScene                                          |
| 27   | Exit Level | Player 1 | UIManager/LoadScene  |
| 28   | Damage Player from Light   | Player 1 |PlayerHealthController  |
| 29   | Damage Player from Enemy/Boss  | Enemy/Boss | PlayerHealthController  |
| 30   | Heal Player  | Player 1 |  PlayerHealthController                                         |
| 31   | Start New Game   | Player 1 | UIManager/LoadScene                                           |
| 32   | Enemy Attack  | Enemy| EnemyController |
| 33   | Boss Attack  | Boss | In Progress |
| 34   | Enemy Move   | Enemy| EnemyController  |
| 35   | Boss Move  | Boss |  BossController                                        |
| 36   | Enemy Touch Light | Player 1 | EnemyInteractionController |
| 37   | Player Interact with Destroyable Object   | Player 1 | DestroyableObjectController |
| 38   | Skip cutscene   | Player 1 | In Progress |
| 39   | Player upgrade (Health/Damage)  | Player 1 | In Progress                                          |
| 40   | Load Level   | Player 1 | UIManager/LoadScene                                       |
| 41   | Start Game  | Player 1 | UIManager/LoadScene     |
| 42   | Delete Save File  | Player 1 | In Progress |     
| 43   | Load title screen  | Player 1 | UIManager/LoadScene     |


### Scripts

| Script Name    |Function |
|:-------------|:---------------------------------------------------------------|
| CameraMovement| Main camera script to control camera and ensure player is on screen |
| CheckPointController     | Checkpoint functionality, calls save function when touched |
| CursorController      | Player mouse movement and clicks |
| DeathZoneController  | Kills player when touched |
| DestroyableObjectController  | Destroys designated object when attacked|
| EnemyAggroZone  | Logic for aggro zones of enemies|
| EnemyController  | Generic controller for enemy movement|
| EnemyHealthController  | Logic for enemy health damage and healing|
| Game  | Game Controller|
| LoadScene  | Scene Switcher |
| PickUpByPlayer  | Logic for objects that can be picked up by player |
| PlayerHealthController  | Logic for player health amount, damage taken, invincibility and healing |
| PlayerMovementController  | Script for player movements, interactions and attacks|
| RockController  | Logic for triggering rock events|
| Save  | Class that defines the save file|
| UIManager | Controls the canvas for menus |
| PlayerInteractionController | Logic for interactions with world obstacles (i.e. light) |
| BossHealthController  | Logic for boss health damage and healing |
| BossController  | Generic controller for boss movement |
| CutsceneManager | Manages cutscene starts and exits|
| Spider | Enemy Script|
| SwampMonster | Enemy Script|
| GhostBoss | Boss Script|
| OptionsManager | Game Settings Controller|
| DynamicEnvironmentController | Controller that defines the movement of any dynamic environment pieces|

### **Design Decisions:**
Ambedo is designed with the idea that the player should understand and feel the weight of their actions. A player can choose to kill or not to kill enemies by either attacking them or avoiding them respectively. When a player kills a boss, the player loses their morality and this is reflected visually by a change in the sprite. The background, environments and music are all very melancholic and spooky to represent the cruel nature of this world.
