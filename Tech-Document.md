## Code Style
The code is going to follow the next style for the entire project:
### Variables
Variables will be presented in snake_case style  
```c++
list<PathNode> node_list
```
They must be initialized when possible to avoid errors while compiling
```c++
char c = 0;
int i = 0;
float f = 0.0f
double d = 0;
uint ui = 0;
bool b = false;
enum_type e = enum_type::null
pointer* p = nullptr;
SDL_Rect r = NULLRECT
SDL_Color co = NULLCOLOR
iPoint ip = NULLPOINT
fPoint fp = NULLPOINT
```
### Enums
Enums will be written in snake_case style, and so will the cases inside. There wil be a on the enum that must be a null for initializing purposes
```c++
enum ui_element { ui_window, ui_button, ..., null } // the null case can have other names like player_null
```
### Defines
Defines will be created in ALL CAPS and snake_case styles   
```c++
#define CURSOR_WIDTH
``` 
When the define needs some value, it will be written with parenthesis   
```c++
#define METERS_TO_PIXELS(m) ((int) round(PIXELS_PER_METER * m))
```
If the define needs more than one line we will put "\" at the end of the line when going down to the next line    
```c++
#define RELEASE( x )					\
    {									\
    if( x != NULL && x != nullptr )     \
	    {								\
      delete x;							\
	  x = NULL;							\
	    }								\
    }
```
### Structs
Structs will combine CAPS and snake_case styles or will be in PascalCase style depending of its usage 
```c++
struct SDL_Rect
```
```c++
struct PathNode
```
### Classes
Base classes will be written in PascalCase
```c++
class j1Gui
```
Child classes and non-module classes will be created in combined CAPS and snake_case styles 
```c++
class UI_Element
```
### Functions
Functions will be implemented in PascalCase style, excluding some unique functions 
```c++
void SetEnabled(...) 
void TilesToDraw_x(...)
```
Function parameters will be in snake_case style and if the name of the parameter is used in the function it should have a "_" at the start of the name
```c++
void UI_Element::SetDebugColor(SDL_Color _color)
{
	color.r = _color.r; color.g = _color.g; color.b = _color.b; color.a = _color.a;
}
```
Comment for functions are not mandatory, but are useful to know what that function does
```c++
// Sets the value of enabled to true or false
void SetEnabled(bool value) 
```
### Files
Files will be added in PascalCase style
```c++
PerfTimer.cpp
```
### Naming
The names for the variables should be understandable at first sight to anyone that reads the code
```c++
int i // Wrong name
int value // Wrong name
int pos // if the position is just un number would be correct, but in normal cases the position has x and y coords
int pos_x // Good name
```
When iterating, the name of the iterator should be "it", or in the cases of iterations with a number, the names "i", "j", "k" and so are accepted
```c++
for (list<class>::iterator it = list.begin(); ...; ...)
{
  ...
}
// or
for (int i = 0; ...; ...) 
{
   for (int j = 0; ...; ...)
   {
     ...
   }
}
```
## Branching Policy
* Branches will only be acceptable if the task involves coding in different files.
* Before synching the branch, the one responsible of creating it should advise his team members.

## UML
https://creately.com/diagram/izphjilv2

## Target Hardware
Windows 8 or higher

## Version List
For this Project we are going to produce 10 main releases through the development of the game:
* **v0.1** includes:
```
- Jump Point Search Pathfinding and implemented into a basic unit
- Camera culling
- Textures with layers to sort in blit
- Scene manager
```
* **v0.2** includes:
```
- Basic combat system for 1 unit
- Unit creation with limits (number decreasing for each unit created)
- Basic combat AI (auto-attack to a close unit within range)
```
* **v0.3** includes:
```
- Group selection
- Shortcuts to selected groups (save a selected group to a number)
- Jump Point Search implemented to groups
- Basic group combat
```
* **v0.4** includes:
```
- Map implemented (without all the elements)
- Minimap fully implemented (with pathfinding)
- User Interface visuals implemented (resources shown and implemented in the UI, not gathered)
```
* **v0.5** includes:
```
- Resource gathering
    > Killing enemies will give gold to the player
    > Hiring allies will increase the number of "human resources"
    > Hiring will be limited to a number of "human resources"
```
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
* From **v0.8.1** to **v0.9** (not including v0.9)
```
- Polish
```
* From **v0.9.1** to **v1.0** (not including v1.0)
```
- Development freeze (bug resolving)
```
* **v1.0**
```
- Gold (the last release of the game without bugs)
```

Each release will be launched with a difference of time that can vary from one to two weeks until v0.9. After that, we will be launching small releases for 2 or 3 days (starting from 0.9.1+) while on development freeze in order to polish the game for the v1.0