# Night Keepers Test Plan & Results

_Department of Computer Engineering, Çankaya University_
***
| **Team Members** | 
|---|
| **Emir Özçelik** |
| **Burakhan Altay** |
| **Muhammed Atmaca** |
| **Buğra Mutluer** |
| **Berkay Demir** | 
***

# Introduction

## Overview

This test aims to measure the Night Keepers game's gameplay mechanics, in-game balance, optimization and the level of enjoyment that players will get from the game.

## Scope

This testing document covers all major aspects of the "Night Keepers" game, including but not limited to:

* Game Mechanics: Resource management, unit production, building construction, and battle mechanics.
* User Interface (UI): Main menu, in-game HUD, research tree, options menu, and building interface.
* AI Behavior: Enemy AI strategies, unit AI during battles, and adaptive difficulty.
* Performance: Load times, frame rates, and responsiveness across different hardware configurations.
* Functionality: Ensuring all game features work as intended, including resource gathering, unit production, and day-night transitions.

## Terminology
| Acronym | Definition |
| | --- |
| GP | Game Performance |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to remove or dismantle a previously constructed building within their base. Removing a building is a strategic decision that allows the player to adjust their base layout or repurpose resources. |
| Main Flow | • The player accesses the building management menu or interface.<br />• The player selects a specific building they want to remove.<br />• The game system presents a confirmation prompt to ensure the player's intent to remove the selected building.<br />• The system refunds a portion of the resources invested in the construction of the selected building.<br />• Once the dismantling time elapses, the building is successfully removed from the base. |
| Alternative Flow | If the selected building is currently under construction or upgrade, the system notifies the player that removal is not possible at the moment. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-08, UC-17 |





