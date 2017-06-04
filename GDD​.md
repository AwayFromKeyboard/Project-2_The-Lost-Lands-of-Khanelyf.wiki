# Game Design Document

## 1. Core concept (gameplay overview)

Age of Empires: The Lost Lands of Khanelyf is a real-time role playing game for PC. It follows the story of a Hero in advancing through our world and promoting in his status as he grows his power. The player controls the hero, as well as his mercenaries and tropes and some actions from buildings. As the player complete the quests he gains power in his hero and is more likely he can defeat the enemy civilization. Simple, clean cut graphics from the original AOE and controls combine to give an easy to learn but engaging play experience.
The game will be single player for the campaign mode which is most of the game and it will take you to different parts of the map and different challenges. The challenge for the player will be to know when it’s best for him to attack the enemy civilization without the hero or your home town dying. The game is specially design for PC because of the use the mouse brings.
The team choose to use the Breton civilization as the assets fitted our vision of the story.


## 2. Game pillars

The player should be delivered the following experiences:

* **Agency**- The player follows the evolution of the hero having an emotinal connection.
* **World impact**- Everything is done changes how much you interact with the world.
* **Resource management**- Gold is limited so you have to decide what to get and what to discard.


## 3. Controls

Controls will be mainly driven by clicking with the mouse in a intuitive user interface. Also some shortcuts for keyboard will be accesible:

![](http://i.imgur.com/yT8a4nW.jpg)



## 4. Game Subsystems

### 4.1 World

Our world in the game is a single map made by tiles simulating grass, water, sand, bricks and more materials. The world is in 2D with isometric view. We can freely move through the map as long as we are inside land and not colliding with buildings, walls or resources so we can force paths inside the game.
Fog of war will be implemented in the map for the parts that are have left to explore, enemy territory or where there isn't any ally to give vision.
The world will have interactive buildings such as town center, barracks, blacksmith, archery… and also some buildings as props as farm or mining camp.
Also some non-playable character(NPC) can appear in the map in the form of citizens or workers.
Customization is not a feature.

Edit: NPC are there to give quests or aid by telling what to do, rather than doing their own things. You can create or udate buildings on set build places in the map.


### 4.2 Hero

As an RPG our game revolves in the Hero character, the avatar. The game starts with him and he is the most powerful of the tropes and the catalyst of the adventure. If the Hero dies the game is over.
His main mechanics are movement and attack. His statistics can be upgraded using level points obtained by completing quests and receiving new titles.
* Life points

* Armor

* Attack

* Armor penetration

* Critical percentatge 

Edit: Critical percentatge cannot be upgraded.

The player can decide what to increase as he advances. Also the hero has at his disposal three abilities:

Edit:
* Battle shout-that increases the attack of allies in a set range or a 5 second invulnerability depending on the mode you choose.

* Whirlwind-that makes you spin hitting a max of 2 enemies in range.

* Charge-that speeds up to a enemy and hits for a big chunk of damage.

It is expected that the hero is used in all the challenges the player faces during the game to make sure him succeeds.


### 4.3 Resources

The map will have some resources like the original AoE but just as obstacles in the map and props for the world. The only useful resource is gold. Gold cannot be gathered working on mines and will instead be an award the player gets from quests or conquers. Gold can be spent on upgrading tropes in the respective buildings or to hire new mercenaries for the army and rebuild some of that destroyed buldings. It will be a limited resource so it is needed to decide on what is going to be invested at every stage.


### 4.4 Enemies

Enemies are key to the gameplay. They will be a civilization controlled by IA that will attack the hero's domains accordingly to their level of growth during the length of the game. There is an antihero that has a lot of power stats to compete with the main Hero. He will try to kill your hero and your town center to make you lose the game but also defend himself from their town center beeing destroyed and capturing his towns and cities.
Also they will come to you in waves of 3 or 4 every 2 minutes to keep you busy defending.

## 5. Structure

### 5.1 Quests

Quests are a guide through the gameplay and the story of the game to advance, it is required to do them so the experience is complete, the player gets rewards that will drive him to the goal of finally defeating the enemy.
Preview:
Edit:

* Quest 1: Enemies defeated in the first town(4 enemies).
* Quest 2: Building your barrack and first troop.
* Quest 3: Reclaiming the towers (east).
* Quest 4: Conquering the citadel full of enemies.
* Quest 5: Escorting an old man to the town.
* Quest 6: Bringing the man an object from the enemy
* Quest 7: Go for the enemy and kill their base!

### 5.2 Rewards

Rewards are received after completing a quest or capturing a city: these are in form of gold to spend and in form of titles for the hero. After him receives a title he obtains more attack and life making him stronger and also unlocks more things to do.
Also you can upgrade your stats.
They are an intrinsic motivator to keep interesting in promoting your hero inside the game.
Titles are received after completing quests that:

Beggar -> Leader -> Sargent -> Lord.

This titles have clear scalation at the beggining forcing early power followed by militar ranged titles based on breton army as our graphics are from breton civilization and at the end the realization of our goal. 

### 5.3 Story

The story of the game situates the player in the middle of the lands of Khanelyf a land of warriors and kings that seek conquest of others and power. The hero starting as a simple beggar has one mission: become the lord of all Khanelyf.
This drives him from beeing a nobody to going into the adventure of promoting himself in this world. 

[Narrative story](https://github.com/viriato22/Project_2/wiki/Storyboard)


## 6. Closing comments
This document represents a factual accounting of our game currently in progress and concrete planning for future features. This is more than an “idea”, this is something that is in motion being created by on a quest to make something really fun.

