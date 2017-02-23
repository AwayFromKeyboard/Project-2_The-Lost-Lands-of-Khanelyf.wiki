## Code Style
The code is going to follow the next style for the entire project:
### Variables
Variables will be presented in snake_case style  
```c++
list<PathNode> node_list
```
### Enums
Enums will be written in snake_case style, and so will the cases inside   
```c++
enum ui_element { ui_window, ui_button, ... }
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
### Files
Files will be added in PascalCase style
```c++
j1PerfTimer.cpp
```
### 

## Branching Policy
* Branches will only be acceptable if the task involves coding in different files.
* They won't be accepted during development phase, only during QA phase.
* Before synching the branch, the one responsible of creating it should advise his team members.

## UML
https://www.gliffy.com/go/share/slld3d03qqot138cc5di

## Target Hardware
PC

## Performance Budgets

## Version List

version list, changelist and build delivery method.