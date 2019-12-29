# **Implementation 1**
## **Scripts can be found on the "master" branch under "Ambedo/Ambedo (UNITY PROJECT)/Assets/Scripts/"**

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
| Trigger       | Player moves and the camera follows.|
| Preconditions | Game is in playable mode. |
| Procedure     | 1. Player moves. |
| Outcome       | Camera will pan to the 2D vector x,y position of the character.                             |