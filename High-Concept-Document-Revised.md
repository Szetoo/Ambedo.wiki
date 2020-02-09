# **High Concept Document**

## **High Concept**

### **Concept**
Ambedo is a 2D single-player game, where the player controls a young ghost character that has been tragically separated from their family. Cast astray, the character is encompassed to an estranged world of lost beings living in a dark world. Lost, helpless and all alone, the player must find their way back home by encountering hostile ghosts and puzzles. Along the way, the player will soon realize that the decisions they make, and how they choose to play the game, will have an impact on the character's development and the events that unfold.

Ultimately, the player may combat or flee enemies, which contributes to the sanity of the character. Using combat mechanics will develop a deranged play-through with corresponding special items and areas, while platforming will develop a sane play-through with special items and areas of its own. Travelling through the estranged world, the player will have an illumination of their character's stability or loss of sanity from how deranged the character becomes based on interaction cues (blue/red bloom). Upon finding the way back to the start of the story, before falling astray, the character has either developed into an estranged being or held onto sanity. This character state will determine the ending when they return home to their family.

### **Player’s Goal**
The player has one main goal: survive and return to their family. The player will control the young ghost and choose between solving combat puzzles, or platforming puzzles. Both styles of play will feature their own respective sets of challenges and skills. 

The game will have a morality system that will affect gameplay. Throughout any given level, the player can choose to either kill enemy ghosts or avoid them. Killing ghosts will increase a value that determines your level of violence throughout the level. Each ghost will have a certain "weight", so killing some ghosts will add to your level of violence more than others. This value cannot go down. There will be visual cues to how violent you are in a level; the blue-ish light surrounding the ghost will pulse red faster and faster as the value gets higher. Once you've passed a certain threshold, a flag will be set that states you played the level "violently". Killing enemies past this point will not affect anything. The boss fight will be directly affected by this flag. If the flag has been set, you _have_ to kill the boss. If the flag has not been set, you _have_ to avoid/escape/trap it, depending on the boss. Avoiding the boss will not affect the player in any way. Killing the boss will change the player's visual appearance, i.e. changing the sprite and making the character physically larger, and will increase the player's health. These changes cannot be undone. 

### **Win/Loss Conditions**
The game completes when the player returns the young ghost to their family. They achieve completion by successfully completing each level, each ending with a boss. For any given level, it is possible for the player to die and revert back to a previous checkpoint. We are not going to have a life counter, nor are we going to have a "game over" screen; when the player dies, their punishment will be to lose level progress by reverting back to a specific checkpoint. Their level of violence will not go back down to what it was when they originally reached the checkpoint. Additionally, any enemies killed will not respawn. If the player dies during the boss fight, they will have to restart the fight from the beginning. 

The player can die in one of three ways:
1. Being attacked by enemies for a sufficient amount of damage
2. Physically remaining in a lit area for a specified amount of time
     -Lit areas will be clearly identifiable to the player
3. Falling into a bottomless pit (instant kill)

The player will have a set amount of health that slowly regenerates for a while after taking damage. This will be the only way of recovering lost health. Instead of GUI elements, the player will have visual/audio cues as to how much damage they've taken, such as increasingly muffled sound effects, screen distortion, and zooming the camera closer to the player. These effects will fade as the player regains health before returning to normal.

As the player's morality decreases (i.e. as they kill more bosses), their max health will go up. Enemies will take longer to kill the player, and they can stay in the light for longer periods of time before dying. Bottomless pits will remain an instant kill.

	
### Context (Background Story)
In the universe of Ambedo, ghosts all begin as innocent entities. The world is cruel, and most have to commit immoral actions in order to survive, including and especially murdering other ghosts trying to kill them. As they do this, they lose their sense of morality and become increasingly aggressive and powerful, viciously attacking anyone they see. As they kill, their bodies become bigger and more demented as they "absorb" features from the environment around them. E.g. a ghost that routinely hides in bushes and ambushes other ghosts will start to grow jagged branches and leaves out of its body. The more disturbed they look, the more likely it is that they've done a lot of terrible things. 

For the baby ghost and his/her family, the family has opted to remain innocent and tries to live their lives in hiding away from any dangerous ghosts. They run an orphanage and try to raise kids in such a way where they avoid the power of corruption and live a good life. One day, they go on a trip with several other kids from the orphanage, on their way back home, they encounter the bridge that they usually cross when they bring kids out for training. Unfortunately this time when they crossed it, the bridge broke and the baby ghost fell through. Knowing how dangerous the unknown is, the family with deep sadness decides to just return home for the sake of those on this trip, leaving the baby ghost helpless and all alone. The baby ghost wakes up in a completely unknown environment and the player gains control.

## **Design Goals**
	
### **Goal**
The overall goal of Ambedo is to provide the player a gaming experience where they can choose how they want to play. While still maintaining a traditional 2D platforming and combat experience, we want to guide players to learn themselves that their actions and decisions have actual weight in this game and will impact the events that unfold. We also want to show the player that in the quest for power and strength, in this case by killing other ghosts to get stronger, other sacrifices must be made. Surviving and winning isn't always what a player may truly want and we go against the grain of normal platformers to showcase this. As there are different ways to play the game, it is a goal of Ambedo to provide a relatively similar level of difficulty no matter the method of play.
	
### **Player Experience**
		
The experience that we are trying to provide to players with Ambedo is to truly feel the weight of their actions and decisions. We want to give players autonomy within the world we created and show them the consequences of their actions. Feelings such as guilt, regret, confusion, understanding and acceptance are just some of the various feelings that would occur when they understand the weight of their decisions. 

We also don't want players to feel as if they can erase their actions. What's done is done and if they want to change how the events unfold, they will need to start all over again. This sense of engagement allows for replay-ability of the game and may lead to a more cautious approach when making decisions.

### **Principal Camera Model**
		
In Ambedo, the camera will follow the player most of the time moving left to right, zooming out and remaining static on big maps. The camera will not always be perfectly centered on the player, only moving when the character is close to the edge of the screen. For certain cutscenes and keypoints, the camera will fade to black to indicate a significant transition. This will be used at the beginning of the game when the baby ghost gets separated from the family and after every major boss. 

### **Primary Interaction Model**

The player can either use a keyboard or a controller to move. On the keyboard, they player can use the arrow keys to move, spacebar to jump, the "d" key to interact and the "f" key to fight. The escape key will be used to access menu options. The controller will follow normal bindings. We will allow the play to customize their bindings for personalization purposes.


## **Player Motivation**

### **Player Motivation**

In Ambedo, players are given the opportunity to choose how they would like to play the game, while still maintaining most of the fundamental basics of a platforming game. Understanding that their choices will impact the state of the character and the events of the game will put an extra weight on how they choose to play. Player's will also be given the opportunity to overcome challenging puzzles, while slowly uncovering how hostile this world can be. Furthermore, due to the nature of Ambedo, replayability will be a significant motivation as players will have to replay the game in a different way in order to discover different events and endings.
		
### **Player’s Role**

The player's role in Ambedo will be to play as the main character which starts off as a cute little baby ghost. As the player tries to find their way back to the ghost's family, they will have to overcome several levels that feature various puzzles and challenging enemies. Throughout the game, there will also be key events such as bosses/boss levels which will significantly impact the state of the character and the events of the game. The platforming aspect in this game will include traditional platforming challenges such as movement, timing, stealth and other skills. The player can also, if they choose to do so, fight enemies and improve their mechanics in that regard through strength and general experience.

## **Target Market**

The target audience for this game will be all-level gamers looking for a nice little twist on the generic 2D platforming experience. <span style="Color:red"> some * We are trying to connect the player who could follow our storyline and be mature enough to understand consequences of actions that could impact the game experience.* text</span>
 We expect people who have played Super Mario, Limbo and litter Nightmares will be more familiar with the interaction mechanics of the game. The overall theme and level designs are very similar to Limbo except we have a combat system. So the experience of playing Limbo will help a lot to understand Ambedo’s story and theme. Players, even those are new to the genre, will be able to quickly learn the intuitive mechanics of the game. Overall Ambedo has a lot of horrifying elements and the design theme is intended to be dark and gloomy. The target player is more likely people who love the horror game. Additionally, since this game offers the player multiple ways to play the game, players are able to defer different play methods that may be more suitable to their styles and this required player is engaged and enjoy the game story.  As the narrative will feature a plentiful amount of violence and disturbing imagery, Ambedo will fall around the Teen rating according to ESRB ratings. Since the major of gameplay is solving the puzzle and also the ending is associated with the game story, the target audience’s age should be above 10.  


## **Software Survey**

### **Game Genre**

Ambedo is a 2D Puzzle/Combat platformer.

### **Simillar Games**

**Undertale**

A huge inspiration for Ambedo is a RPG game called Undertale made by Toby Fox. In Undertale, the player's choices significantly impact the events of the game, even so much to lead to different endings. These choices also lead to different playstyles; featuring an aggressive vs. passive method of play which is similar to the gaming experience that Ambedo strives for. The decisions in Undertale have extreme weights to them and a player cannot simply undo their mistakes without starting over. Ambedo is also strict in that aspect as we want our player to feel the weight of their decisions and all the associated feelings that come with it. Undertale is also an inspiration in regards to the art style of our game. Our game will feature pixel graphics similar to that of Undertale but with a more smooth and gloomy look/feel.
		
**Little Nightmares**

Another inspiration for Ambedo is a game produced by Tarsier Studios. In Little Nightmares, the player plays as a helpless child that must survive a treacherous environment filled with hostile enemies. The player must solve various puzzles for both a platforming aspect and a stealth aspect. As the player progresses through the story, it is apparent that the character shares certain traits with the hostile environment and slowly begins to lose their innocence all the way to the climactic end. For our game, we wanted to feature a loss of innocence of our main character to show the tragic results of surviving in a hostile environment. We also wanted to feature that feeling of helplessness that was so prevalent in Little Nightmares.

**Limbo**

Limbo is another amazing 2D side-scrolling puzzle platformer made by Studio Playhead where the player plays a boy that must trek through dangerous environments in search of his lost sister. The atmosphere and art style is very eerie and the presentation overall is very melancholic, dark and gloomy. As the character in Limbo is also helpless and can only manipulate the environment around him to survive, we also wanted to feature that as an aspect in Ambedo, while keeping the presentation to also be very eerie and dark. For the puzzle in the Limbo, player using the blocks which could be interested to destroy the enemies, or escape from the enemies, Ambedo’s boss fight will be designed by his style. Players could use everything which could be interested in the environment to beat or stun the enemy.

**Celeste**

Celeste is a platforming video game by Canadian video game developers Matt Thorson and Noel Berry, with art of the Brazilian Studio MiniBoss. In Celeste, players become a climber and using only jumping movement to complete the battle, or escaping from boss. The level design and the smooth player movement in this game is very impressive. And the most important thing is the art style from this game. Ambedo’s art style will be designed based on pixel art style close to Celeste. The player movement will be based on the design in Celeste. For example, the wind and water in this game and also the background environment filled with blocks and dark style in the chapter 4, this kind of design we will redesigned and recreated in Ambedo. 

**Ori and the blind forest**

Ori and the Blind Forest is a platform-adventure Metroidvania video game developed by Moon Studios and published by Microsoft Studios. This game used a great atmosphere of background art style and an ancient background music and sound effect. Although the player movement is not smooth and clear in this game, Ambedo’s music part will be come from the Ori and the blind forest. For example the final escape in the ori and the blind forest, the music and the sound effect give players a feeling of nervous and exciting. Although we could not provide the art style in this game, Ambedo will provide an excellent feeling in background music and sound.

**Hollow Knight**

Hollow Knight is a Metroidvania video game developed and published by Team Cherry. This game is famous as good design in characters and smooth boss fights. In Ambedo, every characters will have their own story and its own art style which is the same as Hollow knight. In Ambedo we also provide two kinds of boss fights, one is escaping from the boss attacks, which is more like Celeste and Ori and the blind forest. The other is to kill the boss. For the kill part, Ambedo will recreate the player experience in hollow knight. The smooth attack style and the concrete jump movement will be embedded in the Ambedo. 


## **Unique Game Features**

1. Morality/Sanity meter that changes depending on the players's choices and actions. As the character loses its sanity and innocence, there is no returning to previous states as actions in this game cannot be undone. The state of this meter will significantly impact both the character and the events of the game.
	
2. Unique styles of play in which the player can choose how they want to play either due to preferred style, experimentation/discovery or replayability. Players are not forced to commit to one style of play, giving them the freedom to choose. Players can either choose a passive method of play, which has an increased focus on traditional platforming mechanics, or they can choose an aggressive/violent method of play, which will focus more on combat mechanics. Players can also mix and match methods of play throughout the various levels of the game.

3. Ambedo offers a high level of replayability. Due to the nature of the game, the player must replay the game in order to access different endings/outcomes. This allows players to implement different playstyles and get the full experience that Ambedo has to offer.


## **Unique Selling Points**

* An interesting twist on the traditional platforming genre
* Unique and distinct playstyles for all fans of the platforming genre
* A haunting and memorable art design and atmosphere
* Famous ghosts across cultures and history
* Replayability along with intense endings
* Various environments that offer new challenges

## **Game World**

### **Basic Idea (World/Characters)**

The world of Ambedo is called Nodus Tollens and is filled with various entities known as ghosts. All ghosts when born start off as innocent beings and through sinister/immoral acts, they become more violent, aggressive and lose a sense of themselves. Those that are obsessed with and seek power can slay other ghosts in order to become more powerful, but not without a cost. As ghosts become more powerful, they begin to absorb objects around them and their physical characteristics will also mimic the environment that surrounds them. Ghosts also live in the darkness and light is deadly to them. A ghost can withstand some time in the light but will quickly perish if light touches them for too long. 

The baby ghost is an unnamed ghost that is a part of a ghost family. The ghost family, unlike the majority of ghosts in this hostile world runs an orphanage. The family raises ghost kids and tries to teach them the way of a non violent life. They also teach the kids how to survive in the real world. Tragically when taking a group of kids out to train them, on their way back the bridge that they must cross to return breaks and one of the kids gets left behind. The family cannot afford to look for the child as it is too dangerous. The baby ghost, all and alone and helpless must find their way back to the family or will be a tragic victim of this hostile world.


### **Player/Character Motivation**

* The motivation of the player is to survive the treacherous world Nodus Tollens and return back to the family. The player must solve various challenging puzzles, fight difficult and unique enemies and can also choose how they would like the play the game.

* The motivation of the unnamed baby ghost is to simply survive and return to its family. In a hostile world, the baby ghost must take any means to return safely.

* The motivation of the family is to protect all innocent children that they raise. They are trying to find and foster good in an extremely cruel world.

* The motivation of the enemy ghosts is to consume all that surrounds them by killing other ghosts. They thirst for power and are obsessed with the idea of it. Most of them have lost all sense of themselves and operate only on instinct.

### **“Special” Items or Locations**

**Special Item**

In Ambedo, players will be able to complete level into two ways. One way to clear a level is to kill all the enemies. The other way is to dodge all the obstacles and maneuver your way through the levels. To empower the player, there are three items which are melee weapons, a light torch and throwing weapons.

1. Melee weapons — A dagger. It will be picked up at the early game. The player can use it to kill the enemy or boss in the level. The player can use it for unlimited times.

2. Throwing weapons — It only can be used for one-time. It can stun or freeze to the enemy. It can be found in the hidden room on each level.

3. Light torch  — It will be picked at the beginning of the game. It will be a key component to solve some puzzles. It could be also used as a weapon to stop some enemy or boss. The player can use it for unlimited times.
	
**Special Location**
	
1. Bridge — It is a narrow stone bridge. There is a river 10 meters under the stone bridge. The bridge is the start scene and end scene in the Ambedo. The different ending will lead to a different looking of the bridge. In the beginning, the bridge looks aged and rough with the setting of a clear night. In the happy ending, the bridge looks shine and good with the setting of a bright morning. In the bad ending, the bridge looks damaged with the setting of a cloudy night.

2. Orphanage — It is a small, tall and Baroque architecture style building. It is the destination of the player. It looks slightly different from the ambient environment. It will look brighter and cleaner since it is the home of the ghost.

3. Boss room — Every level will have a boss room. This room will contain traps, bosses, other enemies, and the exit. Every room will have a different theme which will be corresponding to the theme of the level design.

4. Hidden room — This room is design to give the player the throwing weapon. The entrance has restrictions on the size of the player. Since it is a treasure room so the general theme will be bright. There will be some golden coins and a stunning diamond in the background.

5. Tunnel — Tunnel is the entrance for a place that only a certain size of character is allowed. The wall inside the tunnel shows a lot of marks of digging. The environment will be very dark. Only a few lights inside and they are 50 meters away from each other. The rock's color is dark brown. 
	

### **Aesthetics (art/sound direction)**
		
We want a minimalistic art style, giving the game an overall depressing, gloomy, melancholic, and mysterious feel. We definitely want to include horror elements through the environment, with a lot of things that can't be seen clearly (dark corridors, fog) while keeping platforms and gameplay elements obvious and separate from purely aesthetic elements. To add to this feeling of dread, we want enemies that look super unnatural (although humanoid in a lot of cases), but still look like they “belong” in the environment, which means the ghosts will be significantly darker than the player, but light enough that they can actually be seen. This will be in direct contrast to the cute, innocent player character, which will play into our idea that ghosts reflect their immediate environment as they kill people.  I.e. the player sees a really messed-up ghost, they wonder what it must have done to get that messed up. We also want this idea to be reflected by the player’s actions as well; as the player kills enemies, the sprite will slowly become darker, as if it “belongs” more in its cruel environment.

The music is going to be ambient, if existent at all, for the levels. Even when the player is in combat situations throughout the level, the music shouldn’t change. Our reasoning for this is that the level itself is not changing despite the players’ actions, so the music shouldn’t either. We only really want two songs per level: a slow, ambient piece for the level itself, and a slightly hectic/panicked sounding piece for the boss fights. In order to add to the sense of unease/paranoia, our sound effects not directly caused by the player character are going to have a similar ambient tone so the player won’t be entirely sure if the sound they’re hearing is coming from something in game or not. The player’s sound effects should be sound soft or echo-y at first, then become crunchier as the player kills more. As a simple example, the player hitting a ghost at first should sound similar to the real-life action of hitting a pillow with a section of PVC pipe, then should turn into smashing a watermelon with the same piece of pipe. It should still be ambient in order to fit with the rest of the game.


## **Lore**

In Ambedo, the world is called Nodus Tollens. It is a cruel world filled with ghosts. All ghosts start off innocent, but are quickly consumed by cruelty and a thirst for power. By killing other ghosts, ghosts can become stronger but will being to lose a sense of themselves. The more they kill, the more they begin to consume those around them, even inanimate objects. They become more powerful, bigger and become disfigured physically. The family is trying to find and foster good as best they can in a cruel world. They do not agree with how the world works and tries their best to raise ghost kids with this mentality. They own and run an orphanage which is a safe haven from hostile ghosts. In order for the child ghosts to truly survive in Nodus Tollens, the parents sometimes take children outside the haven to train them on how to survive. They usually follow a safe path that no other hostile ghosts know of. To cross outside the safe haven, they must cross a damaged bridge to the other side. On the return of one of the trips, a part of the bridge breaks and a baby ghost tragically gets left behind. This is where the story of Ambedo begins.

## **Additional Art/Sound Direction Details**

Royalty free horror music (CC License)
https://patrickdearteaga.com/horror-music/