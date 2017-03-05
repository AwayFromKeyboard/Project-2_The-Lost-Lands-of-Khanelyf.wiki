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
https://creately.com/diagram/izphjilv2/a7UwZD63G0BMYD72EA5C5j3NrTk%3D

## Target Hardware
PC

## Version List
For this Project we are going to produce 10 main releases through the development of the game:
* v0.1- Pathfinding of a unit and camera culling. 27/2
* v0.2- Unit attack, punching bag (entity that receives attacks) and unit creation. 13/3
* v0.3- Troop pathfinding and attack with troops. 19/3
* v0.4- Full map, minimap and UI art implemented. 26/3
* v0.5- Resouce gathering (gold), unit creation with recources and minimap pathfinding. 3/4
* v0.6- Enemies AI and dialog/quest manager. 17/4
* v0.7- Fog of war. 24/4
* v0.8- Scene manager, menu and pause. 1/5
* v0.9- All particles and sounds implemented. 8/5
* v1.0- Gold. 22/5

Each release will be launched with a difference of time that can vary from one to two weeks until v0.9. After that, we will be launching small releases for 2 or 3 days (starting from 0.9.1+) while on development freeze in order to polish the game for the v1.0