# **There are two testing branches where the following test cases are found: testing, and thomas_testing**

## **Note: For all test cases to run, you must edit project settings and change input by the name of "Fire1" and "Fire2" to "Attack" and "Interact"**

## **Run Instructions**

### thomas_testing
Start by pulling the branch. Note that while the prefabs exist in this branch, for some inexplicable reason, the only script files that I could push to the repo were the .meta files of the scripts. This means two things. One, you must move all of the files in the thomas_testing branch into a valid Unity project (probably master) and set up the Unity testing again. Two, the prefabs that I WAS able to make require several of the scripts which are now likely missing, so there will be errors on that as well. As an aside, I desperately wish that I could fix these git issues, but I was unable to. If need be, I can prove it works on my machine, because I recognize that the amount of setup to run this test file borders on insanity. 

All of the test cases written reside in a single testing suite.

### testing

## Test Cases

Test Number: 1

Test Author: Thomas

Test Name: TestSaveCheckRespawnPosition

Requirements Satisfied: PUC16

Justification: When saving the game, want to make sure the player's spawn position upon reloading is correct.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------

Test Number: 2

Test Author: Thomas

Test Name: TestSaveCheckSaveFileNotNull

Requirements Satisfied: PUC40

Justification: Want to make sure the save file is actually created.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------

Test Number: 3

Test Author: Thomas

Test Name: TestCheckpointControllerCheckEnabledIsTrue

Requirements Satisfied: PUC17

Justification: Check that the checkpoints are enabled upon instantiation.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 4

Test Author: Thomas

Test Name: TestCheckPointControllerCheckPlayerInteractsWithSavePoint

Requirements Satisfied: PUC17

Justification: Check that the player can properly interact with the save point.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 5

Test Author: Thomas

Test Name: TestCheckPointControllerCheckSavePositionIsCorrect

Requirements Satisfied: PUC16, PUC40

Justification: Check that the position in the save file is the same as the position of the last checkpoint the player visited.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 6

Test Author: Thomas

Test Name: TestCameraControllerCheckRegularBounds

Requirements Satisfied: PUC1

Justification: Ensure the camera's bounds are correct upon instatiation

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 7

Test Author: Thomas

Test Name: TestCameraControllerCheckDeadZoneBounds

Requirements Satisfied: PUC1

Justification: Ensure the camera's dead zone bounds are correct upon instantiation.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 8

Test Author: Thomas

Test Name: TestCameraControllerCheckInitialVelIs0

Requirements Satisfied: PUC1

Justification: Ensure that the camera is stationary upon instantiation.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 9

Test Author: Thomas

Test Name: TestCameraControllerCheckPlayerReachingBoundsChangesPosition

Requirements Satisfied: PUC1

Justification: Ensure that the camera moves with the player when the player reaches the bounds of the dead zone.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 10

Test Author: Thomas

Test Name: TestBossHealthCheckStartingHealth

Requirements Satisfied: PUC12, PUC13

Justification: Want the boss' starting health to be equal to its max health

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 11

Test Author: Thomas

Test Name: TestBossHealthCheckInvincibility

Requirements Satisfied: PUC12, PUC13

Justification: When the boss takes damage, check that it cannot take another hit during its invincibility frames.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 12

Test Author: Thomas

Test Name: TestBossHealthCheckTakesDamage

Requirements Satisfied: PUC12, PUC13

Justification: Test that the boss can actually take damage.

Results (Pass/Fail): Fail (Possibly due to error via player not attacking correctly)

----------------------------------------------------------------------------------------------------------


Test Number: 13

Test Author: Thomas

Test Name: TestBossHealthCheckHealthRegen

Requirements Satisfied: PUC12, PUC13

Justification: Test that the boss recovers health after not being damaged for a long time.

Results (Pass/Fail): Fail (Possibly due to error via player not attacking correctly)

----------------------------------------------------------------------------------------------------------


Test Number: 14

Test Author: Corey 

Test Name: TestPlayerStartsWithCorrectHp

Requirements Satisfied: PUC 16

Justification: Test to ensure that player begins with correct hp on load and on respawn.

Results (Pass/Fail): Pass 

----------------------------------------------------------------------------------------------------------


Test Number: 15

Test Author: Corey

Test Name: TestPlayerHealthCheckInvincibility

Requirements Satisfied: PUC 29

Justification: Test to ensure that player is invincible for invincibility duration after taking damage from an enemy.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 16

Test Author: Corey

Test Name: TestPlayerHealthCheckTakesDamage

Requirements Satisfied: PUC 29

Justification: Test to ensure that the player takes the correct amount of damage after being hit by an enemy.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 17

Test Author: Corey

Test Name: TestPlayerHealthCheckHealthRegen

Requirements Satisfied: PUC 30

Justification: Test to ensure that the player does in fact heal after taking damage.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 18

Test Author: Corey

Test Name: TestPlayerDies

Requirements Satisfied: PUC 15

Justification: Test to ensure that the player dies once health reaches zero.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 19

Test Author: Corey

Test Name: PlayerStartsNotWielding

Requirements Satisfied: PUC 20

Justification: Test to ensure that the player does not begin the game wielding a weapon.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 20

Test Author: Corey

Test Name: TestCannotPickUpIfTooFar

Requirements Satisfied: PUC 20

Justification: Test to ensure that the player can only pick up an object if they are close enough.

Results (Pass/Fail): Pass


----------------------------------------------------------------------------------------------------------

Test Number: 21

Test Author: Corey

Test Name: TestCanPickUpIfWithinMaxDistance

Requirements Satisfied: PUC 20

Justification: Test to ensure that the player can pick up an object if they press interact and are within max distance.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 22

Test Author: Corey

Test Name: TestPickedUpItem

Requirements Satisfied: PUC 20

Justification: Test to ensure that if a pickup was registered that the item was in fact picked up by the player.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 23

Test Author: Corey

Test Name: TestDroppedItem

Requirements Satisfied: PUC 21

Justification: Test to ensure that the item after being picked up can be dropped and is in fact dropped.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 24

Test Author: Thomas

Test Name: CheckPlayerMovement

Requirements Satisfied: PUC 2

Justification: Test to see if player is moving properly according to inputs.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 25

Test Author: Thomas

Test Name: CheckPlayerSpeed

Requirements Satisfied: PUC 2

Justification: Test to see if player moves at correct assigned speed.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 26

Test Author: Tim Zhang

Test Name: CheckPlayerNerbyTrue

Requirements Satisfied: PUC 34

Justification: Check the result if the player is inside the Zone

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 27

Test Author: Tim Zhang

Test Name: CheckPlayerNerbyFalse

Requirements Satisfied: PUC 34

Justification: Check the result if the player is not inside the Zone

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 28

Test Author: Tim Zhang

Test Name: EnemyRestTest

Requirements Satisfied: PUC 34

Justification: Check initial state of the enemy.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 29

Test Author: Tim Zhang

Test Name: EnemyMovetoPlayerTest 

Requirements Satisfied: PUC 34

Justification: Check the enemy's movement once the player is close-by. 

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 30

Test Author: Tim Zhang

Test Name: TestEnemyStartsWithCorrectHp

Requirements Satisfied: PUC 13

Justification: Test Enemy's initial health.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 31

Test Author: Tim Zhang

Test Name: EnemyHealingCheck

Requirements Satisfied: PUC 32

Justification: Test the healing effect which will increase the health of the enemy

Results (Pass/Fail):  Pass

----------------------------------------------------------------------------------------------------------


Test Number: 32

Test Author: Tim Zhang

Test Name: EnemyReceiveDamageCheck

Requirements Satisfied: PUC 13

Justification: Test the health decrease once the enemy receive the damage

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 33

Test Author: Zhiwen Yang

Test Name: PlayerCouldNotDestroyWall

Requirements Satisfied:

Justification: Player could not destroy the wall without the weapon on

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 34

Test Author: Zhiwen Yang

Test Name: PlayerDestroyWall

Requirements Satisfied:

Justification: Player could destroy the destroy-able object with weapon.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 35

Test Author: Zhiwen Yang

Test Name: PlayerNotTouchDeathZone

Requirements Satisfied:

Justification: Player object would not be destroyed when player object is not touching the death zone.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 36

Test Author: Zhiwen Yang

Test Name: PlayerTouchDeathZone

Requirements Satisfied:

Justification: When player touch the death zone, the player object would be destroyed.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 37

Test Author: Zhiwen Yang

Test Name: RockEventNotBeenActivated

Requirements Satisfied:

Justification: Rock does not fall down when player is not in the specific area.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 38

Test Author: Zhiwen Yang

Test Name: RockEventTriggered

Requirements Satisfied:

Justification: Rock falls down when player goes into the specific area.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 39

Test Author: Zhiwen Yang

Test Name: RockEventDetroyPlayerObject

Requirements Satisfied:

Justification: Rock could kill the player, when player touches the rock.

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 40

Test Author: Alex

Test Name: GameToMainMenu

Requirements Satisfied:

Justification:

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------


Test Number: 41

Test Author: Alex

Test Name: MainMenuToGame

Requirements Satisfied:

Justification:

Results (Pass/Fail): Fail

----------------------------------------------------------------------------------------------------------


Test Number: 42

Test Author: Thomas

Test Name: TestCameraControllerCheckPlayerMovingInDeadZoneDoesNotAffectPosition

Requirements Satisfied: PUC1

Justification: Having the camera move constantly would be annoying, so we want to make sure the player moving around inside the "dead zone" of the camera doesn't move it.

Results (Pass/Fail):

----------------------------------------------------------------------------------------------------------

Test Number: 43

Test Author: Thomas

Test Name: TestPlayerMovementCheckFalling

Requirements Satisfied: PUC2

Justification: Ensures that the player falls correctly, i.e. is subject to the correct physics

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------

Test Number: 44

Test Author: Thomas

Test Name: TestPlayerMovementCheckMovementLeft

Requirements Satisfied: PUC2

Justification: Ensures that the player can move left correctly

Results (Pass/Fail): Fail (Test Case Error)

----------------------------------------------------------------------------------------------------------

Test Number: 45

Test Author: Thomas

Test Name: TestPlayerMovementCheckMovementRight

Requirements Satisfied: PUC2

Justification: Ensures that the player can move right correctly

Results (Pass/Fail): Fail (Test Case Error)

----------------------------------------------------------------------------------------------------------

Test Number: 46

Test Author: Thomas

Test Name: TestPlayerMovementCheckShortJump

Requirements Satisfied: PUC3

Justification: Ensure that the player is able to perform a short jump (single frame jump input)

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------

Test Number: 47

Test Author: Thomas

Test Name: TestPlayerMovementCheckTallJump

Requirements Satisfied: Ensure that the player is able to perform a tall jump (holding down jump input), and that this jump is higher than the short jump

Justification:

Results (Pass/Fail): Pass

----------------------------------------------------------------------------------------------------------

Test Number: 48

Test Author: Thomas

Test Name: TestPlayerMovementCheckAttack

Requirements Satisfied: PUC5

Justification: Ensures that, when the player attacks, a hitbox is properly created.

Results (Pass/Fail): Fail (Test Case Error)
