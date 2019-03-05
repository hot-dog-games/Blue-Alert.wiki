# Content
* [Overview](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#overview)
* [Main Functionalities](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#main-functionalities)
* [UML](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#uml)
* [Code Style Guide](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#code-style-guide)
* [Branching Policy](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#branching-policy)
* [Version List](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#version-list)
* [External Libraries](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#external-libraries)
* [External Software](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#external-software)
* [Target Hardware](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#target-hardware)
* [Performance budgets](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#performance-budgets)
* [Build Delivery Method](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#build-delivery-method)

# Overview
This document will take a look over the main functionalities needed for the game and an overall view of the class organization of the project.<br/> Also, inside we can find the Code Style Guide where all the basic rules and recommendations for the code style used in this project can be easily found. <br/>At the end of it, a version list can be found specifying what will each version of the game add untill the final version 1.0.
# Main Functionalities
* Randomized map creation
* Automated pathing and fighting of units
* Unit and base upgrading
* Energy based battle system

# UML
The organization of classes for this project is the next one. As always, this is an approximate start and it should change during the development of the project.

![](https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/TDD/UML.png)
# Code Style Guide
This next content is a set of rules and recommendations that everyone in this project should read and follow to ensure consistency with the code and good readability over the project.
## Content
* [Naming](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#naming)
  * [Variables](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#variables)
  * [Constants](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#constants)
  * [Function Naming](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#function-naming)
  * [Enumerators](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#enumerators)
* [Formatting](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#formatting)
  * [Line Length](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#line-length)
  * [Conditionals](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#conditionals)
  * [Loops and Switch](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#loops-and-switch)
  * [Pointer and Reference](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#pointer-and-reference)
  * [Function Format](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#function-format)
  * [Class Format](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#class-format)
* [Functions](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#functions)
  * [Short and Focused](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#short-and-focused)
  * [Reference arguments](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#reference-arguments)
* [Classes](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#classes)
  * [Declaration Order](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#declaration-order)
  * [Struct or Class](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#struct-or-class)
* [Basic file rules](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#basic-file-rules)
  * [Define guard](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#define-guard)
  * [Includes](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#includes)
  * [Comments](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#comment-style)
## Naming
As a general rule, names should descriptive, a everyone should be able to read your variable name and understand what is it about.<br/>
Try to avoid big abbreviations, as they usually make it hard to understand and a coder loses time trying to decipher the meaning behind it. If using an abbreviation, it should be a well known one.
```
int life;    // Good name, no abbreviation
int max_life;  // Acceptable, max is well known abbreviation.
int p // Cant understand what is it supposed to be.
int bsd // Not known abbreviation.
```
### Variables
Variable names should be written all lowercase and using underscore between words.
```
int max_life;    // Good.
int maxSpeed;    // Not for this project.
```
### Constants
Constant variables should be named with uppercase and underscore between words.
```
const int MAX_SPEED = 5;    // Good.
```
### Function Naming
Functions should start with a capital letter and have a capital letter for each new word.
```
SpawnEntity()
DestroyAllHumans()
```
### Enumerators
Enumerator names should start with a capital letter and have a capital letter for each new word. As for the enumerators they should be written like constants.
```
enum EnemyType {
  SOLDIER = 0;
  TANK = 1;
};
```
## Formatting
### Line Length
The line length should be at a maximum of 110 columns, because of two reasons. A shorter line length, keeps the code more readable and this maximum of 110 columns ensures that a user can open two editors on the same screen, a practical use for the usual wide monitors.
### Conditionals
No spaces inside parentheses. Space between statement and condition, and space between end parentheses of condition and brace.
```
// Good format
if (condition) {
  ...
}

// Everything bad with this one
if( condition ){
  ...
}
```
The if and else should be in separate lines. 
```
// Good format
if (condition) {
  ...
} else if (other_condition) {
  ...
} else {
  ...
}
```

Braces are not needed if there's only one line inside. Code line should be always separate line from conditional to ease debugging.
```
// Good
if (condition) 
  MyFunction();

// OK
if (condition) {
  MyFunctiion();
}
```
If the conditional has large amount of conditions or the condition names are very long, it should split the conditions in different lines to ensure good readability.
```
// Bad, hard to read
if (x && y && RandomFunction() && IS_READING && (length < TOO_MUCH && length > 0)) { 
}

// Good, easier to read
if (x && y && RandomFunction()
    && IS_READING 
    && (length < TOO_MUCH && length > 0)) { 
}
```
### Loops and Switch
Braces for switch statements are optional, but as always, be consistent in the same file.<br/>
Braces are optional for single-statement loops.
```
for (int i = 0; i < MAX_NUMBER; ++i)
  DoSomething();

for (int i = 0; i < MAX_NUMBER; ++i) {
  DoSomething();
}
```
### Pointer and Reference
There should be no spaces after * or &. Also, they can go either next to the type or the name of the variable, as always, be consistent in the same file.
```
// Good examples
int *i;
int &i;

int * i;
int & i;

// Bad examples
int * i;
int & i;
```
### Function Format
If the parameters of a function have long names, it has a large amount of them or the function name is quite long, the parameters should be split in different lines to ensure good readability.
```
// Bad, hard to read
void LongFunctionNameThatDoesSomething(int x, char c, int very_long_variable_name, int another_one) {
  ...
}

// Good, easier to read
void LongFunctionNameThatDoesSomething(int x, char c, 
                                       int very_long_variable_name) {
  ...
}
```
### Class Format
Class format should have the next order ```public```, ```protected```, ```private```. Also it should follow a declaration order of functions first, and have another ```public```, ```protected```, ```private``` section for variables.
```
Class Example {
public:
  PublicFunction();
private
  PrivateFunction();
public:
  int public_int;
protected:
  int protected_int;
private:
  int private_int;
}
```
## Functions
### Short and Focused
Try to keep functions short and focused to the point. If your function does one too many things, you should probably split it.
```
// This example is a bit extreme but it gets to the point. Function does two different things.
void AugmentAndDecrease(const int& x) {
  x += AUGMENT_VALUE;
  x -= DECREASE_VALUE;
}
// Good
void AugmentAndDecrease(const int& x) {
  Augment(x);
  Decrease(x);
}
void Augment(const int& x) {
  x += AUGMENT_VALUE;
}
void Decrease(const int& x) {
  x -= DECREASE_VALUE;
}
```
### Reference arguments
When passing parameters by reference, they should be labeled as const aswell.
```
// Good
void SomethingFunction(const int& x) {
  ...
}

// Not that good
void SomethingFunction(int& x) {
  ...
}
```
## Classes
### Declaration Order
Classes should have the next order ```public```, ```protected```, ```private```. Also it should follow a declaration order of functions first, and have another ```public```, ```protected```, ```private``` section for variables.
Group similar declarations together.
### Struct or Class
A struct should be used for objects that only carry data. If your object needs methods with usage other than setting or getting values you should use a Class instead.
## Basic file rules
### Define guard
All header files should use #define to prevent multiple inclusion. The format of the name should be __FILENAME_H_.
```
#ifndef _EXAMPLE_H_
#define _EXAMPLE_H_

...

#endif  // _EXAMPLE_H_
```
### Includes
Include order should be the following: C library, C++ library, external libraries .h, this project .h.
A blank line should be used to separate each section of the includes.
```
#include <vector>

#include "SDL\include\SDL_rect.h"

#include "Entity.h"
```
### Comment Style
For comments both // or /* */ are fine, as long as the same syntax is used on the whole file.
Be consistent, if you are editing someone else file, use the same comment syntax being used.

# Branching Policy
The branching method we will use on this project is the basic GitFlow method.
* Master branch will always have a functional version of the game. No pushes will be done to this branch, and it will only pull from release branch when the release of that version is finished.
* Development branch, this will be the branch where all the new features added to the game will be added, and because of that, it will be quite an unstable branch.
* Release branch, this branch will pull from development when all the features needed for a release are finished and we start the stabilization phase. Only fixes will be applied to this branch, no new content. When a release is stabilized, it will be merged back to development and master.
* Feature branches are personal and for each task that needs to be done on the project.

![](https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/TDD/gitflow.png)

We will use short-lived feature branches, to prevent conflicts on merge due to the amount of changes the development branch can receive in the period of a week. If a feature for some reason has to live longer, it should at least rebase ever 3-4 days, to keep up with the changes on development.

When a feature is finished, it will require a pull request to development, where the code will be reviewed to ensure code quality and functionality.

Also, if a bug is found on a release thats already in master, we will branch a hotfix from master and work on the fixes there. Once the fix is done, the fix will be merged to master and development.

# Version List
### 0.1
> Predefined Map<br/>
> Map to Encounter Transition<br/>
> Allied and Enemy Core
### 0.2
> Basic Unit<br/>
> Unit Spawn<br/>
> Energy System
### 0.3
> Unit Basic Movement<br/>
> Unit Attack<br/>
> Deck System
### 0.4
> Simple Opponent AI<br/>
> Building System<br/>
> Buff System
### 0.5
> Win/Lose<br/>
> Unit at end of combat<br/>
> Combat streak
### 0.6
> AI Difficulty System<br/>
> Unit Upgrade<br/>
> Building Upgrade<br/>
> More Units
### 0.7
> Mercenary Shop<br/>
> Random Map Generation<br/>
> More Units
### 0.8
> Final Boss<br/>
> All Units
### 0.9
> Bug Fixing<br/>
> Polish
### 1.0
> Bug Fixing
# External Software
The external software used for the development of this project will be the next one:
* Visual Studio 2017
* Tiled
* Adobe Photoshop
* Piskel
# External Libraries
For external libraries we will use the following:
* SDL
* STL
* pugixml
* Brofiler
# Target Hardware
| **Hardware**        | **Requirements**                       |
| ------------------- | -------------------------------------- |
| **CPU**             | Intel Core i7-2720QM @ 2.2GHz (8 CPUs) |
| **GPU**             | nVidia 4200M                           |
| **RAM**             | 8192 MB                                |
| **Free disk space** | 200 MB                                 |
| **OS**              | Windows 10 Enterprise                  |
# Performance Budget
The game will run at capped 60 frames per second.
# Build Delivery Method
AppVeyor will be used to create a new build for every new feature that is added to the development branch for testing purposes. When a release branch is created, it will also create new build for every new commit there.
<br/>Also we will setup Github Deployment where every new commit to master will create a new build and publish it to Github Releases on our repository.