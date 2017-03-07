#Game Design Document

##1. Core concept (gameplay overview)

Lands of Khanelyf is a real-time role playing video game for PC. It follows the story of a Hero in advancing through our world and promoting in his status as he grows his power. The player controls the hero, as well as his mercenaries and tropes and some actions from buildings. As the player complete the quests he gains power in his hero and is more likely he can defeat the enemy civilization. Simple, clean cut graphics from the original AOE and controls combine to give an easy to learn but engaging play experience.
The game will be single player for the campaign mode which is most of the game and it will take you to different parts of the map and different challenges. The challenge for the player will be to know when it’s best for him to attack the enemy civilization without the hero or your home town dying. The game is specially design for PC because of the use the mouse brings.
The team choose to use the Breton civilization as the assets fitted our vision of the story.


##2. Game pillars

The player should be delivered the following experiences:
* Strategy based combat-players should be able to gather tropes to make an attack and backing up our HERO.
* Story- The player has to follow the narrative in the form of quests in order to successfully advance.
* Building Interaction- Allows you to obtain tropes and upgrades.
* Resource management- Gold is limited and expected to be used wisely.


##3. Controls

Controls will be mainly driven by  clicking with the mouse in a intuitive user interface. Also some shortcuts for keyboard will be accesible:

**Shortcut	**Description
Space Bar	Views the selected unit
Arrow Keys	Scroll the game view
ENTER	Enter chat mode or send chat message (Cheat mode as well)
ESC	Unselect a unit or building, cancel an order
+ / -	Increase / Decrease game speed
TAB	Display next unit or building if multiple units or buildings are selected.  Cycle through selected units and buildings.
SHIFT
(while selecting units)	Add this unit to the selection already made.  Select multiple units by dragging a selection box around them or shift-clicking individual units in turn.
SHIFT
(while selecting a place to build)	Build multiple buildings by shift-click on the map where you want the buildings to be.  Works for all buildings but the Town Center.
SHIFT
(while telling a unit where to go)	You can set waypoints (a path) for unit(s) to follow by shift-clicking on the map where you want the waypoint to be.
SHIFT+TAB	Cycle through units backwards, displays previous unit in a selection (Opposite direction of TAB)
F1	Help System
	
F3	Pause Game
F5	Debug Mode (Displays debug information in the top bar where the resource counters are normally)
PAUSE	Pause Game
F10	Game Menu
F11	Displays Elapsed Time and Game speed (1.0 = Normal, 1.5 = Fast, 2.0 = Very Fast)
1 - 9	Select group assigned to the number
CTRL+[1-9]	Assign selected units to the group number
ALT+[1-9]	Select group assigned to number and center view on that group
SHIFT+[1-9]	Select this group number in addition to units or groups already selected
CTRL+A	Select and view Archery Range (Repeat to cycle through other Archery Ranges in turn)
CTRL+B	Select and view Barracks (Repeat to cycle through other Barracks in turn)
H	Select and view Town Center (Repeat to cycle through other Town Centers in turn)


##4. Game Subsystems

###4.1 World

Our world in the game is a single map made by tiles simulating grass, water, sand, bricks and more materials. The world is in 2D with isometric view. We can freely move through the map as long as we are inside land and not colliding with buildings, walls or resources so we can force paths inside the game.
Fog of war will be implemented in the map for the parts that we have left to explore, enemy territory or we don’t have any ally to give you complete vision.
The world will have interactive buildings such as town center, barracks, blacksmith, archery… and also some buildings as props as farm or mining camp.
Also some non-playable character(NPC) can appear in the map in the form of citizens or workers.
Customization is not a feature.

###4.2 Hero

As an RPG our game revolves in the Hero character, our avatar. You will start your game with him and he is the most powerful of the tropes and the catalyst of the adventure. If your Hero dies the game is over.
His main mechanics are movement and attack. His statistics can be upgraded by completing quests and receiving new titles. You can assign tropes to protect and follow him. It is expected that you use him in all the challenges you face during the game to make sure you succeed.


###4.3 Resources

The map will have some resources like the original AoE but just as obstacles in the map and props for the world. The only useful resource is gold. Gold cannot be gathered working on mines and will instead be an award you get from quests or conquers. Gold can be spent on upgrading tropes in the respective buildings or to hire new mercenaries for your army. It will be a limited resource so you need to decide on what you will be investing at every stage.


###4.4 Enemies

Enemies are key to the gameplay. They will be a civilization controlled by IA that will attack us accordingly to their level of growth during the length of the game. The more it lasts the more their hero will gain power stats to compete with ours. He will try to kill your hero and your town center to make you lose the game but also defend himself from you destroying their town center and capturing his towns and cities.


##5. Structure

###5.1 Menu

The game starts in the menu were we select our game mode which is a journey to defeat an enemy going through faces of quests to get power in order to fulfil the goal described.
After the game is over you will return to the main menu to restart from the beginning. If the game is paused there will be a return to menu option. If the game is saved you can access it from there (only 1 saved adventure at a time).


###5.2 Quests

Quests are a guide through the gameplay and the story of the game to advance, it is required to do them so the experience is complete, you get rewards that will drive you to your goal of finally defeating the enemy.


###5.3 Rewards

Rewards are received after completing a quest or capturing a city: these are in form of gold to spend and in form of titles for your hero. After your hero receives a title he obtains more attack and life making him stronger and also unlocks more things to do.
They are an intrinsic motivator to keep interesting in growing inside the game.

###5.4 Story

The story of the game situates you in the middle of the lands of Khanelyf a land of warriors and kings that seek conquest of others and power. Our hero starting as a simple beggar has one mission: become the lord of all Khanelyf.


##6. Closing comments
This document represents a factual accounting of our game currently in progress and concrete planning for future features. This is more than an “idea”, this is something that is in motion being created by on a quest to make something really fun.

