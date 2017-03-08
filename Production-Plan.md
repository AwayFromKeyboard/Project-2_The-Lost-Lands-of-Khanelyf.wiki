## General Calendar of work

For this Project we are going to produce 10 main releases through the development of the game:

* **v0.1** includes:
```
- Jump Point Search Pathfinding and implemented into a basic unit
- Camera culling
- Textures with layers to sort in blit
- Scene manager
```
Deadline - 2/27

* **v0.2** includes:
```
- Basic combat system for 1 unit
- Unit creation with limits (number decreasing for each unit created)
- Basic combat AI (auto-attack to a close unit within range)
```
Deadline - 3/13

* **v0.3** includes:
```
- Group selection
- Shortcuts to selected groups (save a selected group to a number)
- Jump Point Search implemented to groups
- Basic group combat
```
Deadline - 3/19

* **v0.4** includes:
```
- Map implemented (without all the elements)
- Minimap fully implemented (with pathfinding)
- User Interface visuals implemented (resources shown and implemented in the UI, not gathered)
```
Deadline - 3/26

* **v0.5** includes:
```
- Resource gathering
    > Killing enemies will give gold to the player
    > Hiring allies will increase the number of "human resources"
    > Hiring will be limited to a number of "human resources"
```
Deadline - 4/3

* **v0.6** includes:
```
- AI fully implemented
    > Predefined paths are followed by the enemies
    > Every x seconds an enemy will be spawned
    > Different behaviours
- Quest manager and dialogues
    > Player can accept quests or decline them
    > Completing quests will give the player resources and an upgrade to the hero
```
Deadline - 4/17

* **v0.7** includes:
```
- Fog of war
- Menu
    > Pause the game when entering the ingame menu
    > Silence music of the game (not stop it)
    > Return to main menu
    > Save and Load game
- More than one save game (every save game will be saved in one xml)
```
Deadline - 4/24

* **v0.8** includes:
```
- All particles of the game implemented
    > Projectiles
    > "Level up" particles
    > Fire and smoke:
         + For cinematic purposes 
         + When a building loses life points
- Sounds implemented
```
Deadline - 5/1

* From **v0.8.1** to **v0.9**
```
- Polish
```
Deadline - 5/8

* From **v0.9.1** to **v1.0** (not including v1.0)
```
- Development freeze (bug resolving)
```
Deadline - 5/28
* **v1.0**
```
- Gold (the last release of the game without bugs)
```
Deadline - 5/28

As seen above, each release will be launched with a difference of time that can vary from one to two weeks. After v0.8, we will be launching small releases each 2 two or 3 days (starting from 0.8.1) and from 0.9 we enter on development freeze in order to solve bugs for the v1.0.
 
We have designed a very resumed gantt chart in order to keep clear the milestones proposed for the releases:

![](http://i.imgur.com/By2F2LX.jpg)

## Risk and contingency list

In order to keep the prduction of the game stable in case something goes wrong, and keeping in mind that every aspect of the game planned on the calendar is very important for the mechanics of the game we decided that, each time something cannot be done in time, all the team will stop following the calendar and will make a sprint to finish it.

If even with that is not possible to keep working as planned because of the time left we will be reducing this aspects:

- Map scale: with less map we can control better how the player will play the game and all the content can be reduced so it is one of the first thing we will do if necessary to keep the project alive.

- IA complexity: this will need a lot of work to be done as well as we want to, but with a lack of time to work on it, the only thing we will be searching for is one IA that works well enough to play the game.

- Quests available: the quests are a huge part of the game, but if we do not have time enough the missions will turn repetitive, so we prefer to cut the number of quests to keep them fresh and different between themselves.

- Dubbed audio: this is a part of the project that we wanted to do ourselves, but if we do not have time, we will need to use all the original audio.

![](http://i.imgur.com/HTP56qM.png)

## Record of the meetings and postmortems of each sprint

We have planned to do 6 meetings per week, 5 during each weekday in the university and another one on sunday through discord.

![](http://i.imgur.com/N29wBvU.png)

As seen above, the release will be launched on monday night (if there is one that week), and in order to keep track on how the team should work in order to have it on time, the tuesdays we will talk about the next sprint.

All the other weekdays will be to talk breifly about how is doing everyone, and, if someone is having some kind of problem, we will resolve it. It is possible that some days the team will not need to do this kind of meetings.

And last but not least we have the meeting on sunday, where we will check if everything is ready for the release.


All the meetings will be recorded in order to keep a clear list of what has been done during the production, and the postmortem of each sprint will have this points:

- Accomplishments  
- Lessons learned  
- Problems found  
- Future considerations

And inside each point, there will be divisions depending on the type of information:

- Time scopes  
- Processes 
- Team members  
- Technology and tools