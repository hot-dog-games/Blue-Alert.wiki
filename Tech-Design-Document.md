# Index
* [Overview](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#overview)
* [Main Functionalities](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#main-functionalities)
* [UML](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#uml)
* [Code Style Guide](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#code-style-guide)
* [Branching Policy](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#branching-policy)
* [Version List](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#version-list)
* [External Libraries](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#external-libraries)
* [Target Hardware](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#target-hardware)
* [Performance budgets](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#performance-budgets)
* [Build Delivery Method](https://github.com/hot-dog-games/Project-2/wiki/Tech-Design-Document#build-delivery-method)

# Overview
# Main Functionalities
* Randomized map creation
* Automated pathing and figthing of units
* Unit and base upgrading
* Energy based battle system

# UML
# Code Style Guide
# Branching Policy
The branching method we will use on this project is the basic GitFlow method but with short-lived feature branches, to prevent conflicts on merge due to the amount of changes the development branch can receive in the period of a week. If a feature for some reason has to live longer, it should at least rebase ever 3-4 days, to keep up with the changes on development.
When a feature is finished, it will require a pull request to development, where the code will be reviewed to ensure code quality and functionality.
On the main branch we will always keep a functional version of the game.

We will implement a release branch also, that will be worked on during the stabilization phases of each release, only fixes will be applied to that branch, no new content, and by the end it will be merged to main and development.

# Version List
# External Libraries
sdl stl pugixml brofiler ?
# Target Hardware
# Performance budgets
# Build Delivery Method