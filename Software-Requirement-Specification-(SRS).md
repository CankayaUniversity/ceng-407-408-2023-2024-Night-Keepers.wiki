# Night Keepers Software Requirement Specification (SRS)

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

Night Keepers, a unique addition to the real-time strategy (RTS) gaming genre, offers a special gaming experience that sets it apart from other traditional RTS titles. This game's innovative approach emphasises strong focus on time management, resource gathering, and population management within the time limit of a dynamic day-and-night cycle.

In Night Keepers, the day and night cycle serves as a fundamental gameplay element, demanding players' strategic skills to efficiently gather resources during the day time to fortify their defences, upgrade their buildings, learn new technologies and train more units for the challenging night raids. This concept adds an distinct layer of complexity to the game, creating a captivating gaming experience for all types of users.

Furthermore, the game's population management mechanics require players to protect every citizen of their city, making their decisions and strategies critical to the survival and prosperity of their stronghold and their people.

Night Keepers stands out in the world of RTS games by offering an engaging and distinctive gameplay experience, combining  time-sensitive decisions, population management, and resource management to challenge players in a fresh way.

## Purpose of This Document

The purpose of this Software Requirements Specification (SRS) document is to comprehensively define and describe the key components and unique features of the Night Keepers real-time strategy (RTS) game project. This SRS outlines the intricate mechanics of the game, including time and resource management, building construction, unit production, and battle dynamics, with a particular focus on the innovative day and night cycle concept. It highlights the importance of population management as a distinct feature of Night Keepers, setting it apart from traditional RTS games.

This document serves as a critical reference for all stakeholders involved in the development of Night Keepers, providing a clear and detailed understanding of the game's objectives, functionalities, and design principles. It acts as a foundation for the development team to create a unique and engaging gaming experience that will resonate with both novice and experienced players, capturing the enduring essence of the RTS genre.

## Scope of This Project

In our project, we have multiple resources regions and places where strongholds can be built on a 3D virtual plane. The aim is to develop and strengthen this village. This game project is a single-player game that is played against an AI. In Our project the user needs to survive with a day-night cycle according to risk/time management and decisions made. The difficulty of the game affects the number and statistics of enemies. AI's battle tactics varies depending on the user's development level or the tactics they apply. We will combine multiple engineering disciplines to address these applications. We will use the Unity artificial intelligence library and algorithms when designing the opponent's brain. In order to increase replayability, the map creation will use procedural algorithms to place recourses on the map plane. Our target audience in this project is players who love Real-Time Strategy games and want to test their survival skills. With user-oriented design and a successful management process, we are trying to provide an easy-to-learn gaming experience for new players.

## Glossary

1. **Day and Night Cycle:** The recurring transition between daytime and nighttime within the game, influencing gameplay, resource management, and enemy behavior.

2. **Resource Nodes:** Specific locations on the game map where players can gather essential resources such as wood, stone, iron, and research points.

3. **Population Management:** The strategic control and allocation of the in-game population to various tasks, including resource collection, construction, and research.

4. **Defence Structures:** Buildings and units strategically placed by the player to protect their base during night-time attacks.

5. **Unit AI:** The artificial intelligence controlling the behavior of military units, villagers, and enemy units during different phases of the game.

6. **Technology Tree:** A comprehensive system allowing players to unlock new technologies and upgrades using accumulated research points.

7. **HUD (Heads-Up Display):** The graphical user interface element providing real-time information to the player, including resource indicators, day-and-night cycle status, and other essential details.

8. **Unit Production:** The process of creating soldiers, vehicles, and other types of troops in the player's base to strengthen the army and prepare for potential night attacks.

9. **Upgrade:** The action of enhancing the capabilities of buildings or units in the game, providing advanced features, increased efficiency, or additional benefits.

10. **Night-Time Battles:** Intense battles that occur during the night phase of the game, where the player defends their base against enemy attacks.

11. **Base Breach:** The undesirable outcome of an enemy successfully infiltrating the player's base during night-time attacks.

12. **AI (Artificial Intelligence):** The automated system controlling various aspects of the game, including enemy behavior, unit actions, and strategic decision-making.

13. **Progress Indicator:** A visual representation, often in the form of a timer, displaying the progression of an ongoing process, such as building construction or unit production.

14. **Main Menu:** The primary interface allowing players to access key features of the game, including starting a new game, loading saved games, accessing options, and exiting the game.

15. **Procedural Algorithms:** Algorithms used to generate random or semi-random content, such as map layouts, to enhance replayability.

16. **Daytime Phase:** The period in the game where players focus on resource management, building construction, and strategic planning.

17. **Night-Time Phase:** The period in the game characterized by darkness and intense battles, where players defend their base against enemy attacks.

18. **Research Points:** In-game currency used to unlock new technologies and upgrades in the technology tree.

19. **UC (Use Case):** A detailed description of a specific interaction or action that a user (or system) can perform within the game, outlining the steps involved and potential variations.

20. **SRS (Software Requirements Specification):** A comprehensive document outlining the key components, features, and requirements of the Night Keepers real-time strategy game.

## Overview of the Document

#### **Title I: Document Information**

1. **References:**
List of external sources, articles, and references used in the SRS.

1. **Glossary:**
Definitions of key terms and concepts used throughout the document.

#### **Title II: Introduction to the System**

1. **System Overview:**
A high-level introduction to the Night Keepers system.

1. **Function Properties:**
Key functions and properties of the Night Keepers system.

1. **User Classes Characteristics:**
Description of the different types of users and their characteristics.

1. **System Requirements:**
High-level requirements for creating the Night Keepers system.

#### **Title III: Detailed Requirements**

1. **User Interface Requirements:**
Details about the system's interactions with external elements.

1. **Functional Requirements:**
A comprehensive list of functions and features required for Night Keepers.

1. **Performance Requirements:**
Specifications related to system performance and responsiveness.

1. **Testing & Quality Assurance Requirements:**
Testing etc.

1. **Software System Attributes:**
Attributes like reliability, maintainability, and security.

1. **Safety Requirements:**
Any specific safety considerations for the system.

# Overall Description

In this section, we will go through the main features and requirements of Night Keepers game project.

## Product Perspective

Night Keepers is positioned as a standalone Real-Time Strategy (RTS) game, offering a fun gaming experience. Developed for PCs, the game is designed to captivate an audience of strategy game fans. Night Keepers is a self-contained gaming product and does not require integration with external systems or dependencies. It operates independently on the PC platform, providing easy to access gaming experience for players. Night Keepers is optimized to run on a range of hardware configurations, ensuring accessibility for a large audience of users. Minimum and recommended hardware requirements are specified to guide players in achieving optimal performance based on their system capabilities.

## User Characteristic

### **User Profiles**

**End-Users (Gamers):**

* **Responsibilities:** Engage in real-time strategy gameplay, manage resources, build armies, and strategize defenses.

* **Tasks:** Resource gathering, unit production, construction, and participating in night battles.

### **User Goals and Objectives**

**End-Users (Gamers):**

* **Goals:** Successfully defend the base during night battles, accumulate resources, and progress through the game levels.

* **Objectives:** Efficiently manage resources, build a formidable army, and strategize against AI-controlled enemy forces.

### **Skills and Experience**

**End-Users (Gamers):**

* **Skills:** Basic proficiency in real-time strategy gameplay, familiarity with resource management mechanics.

* **Experience:** Varied, from novice to experienced RTS gamers.

### **Preferred User Environment**

* **Hardware:** Standard gaming PC devices.

* **Software:** Compatibility with a major operating system (Windows).

### **Frequency of Use**

* Frequent use, depending on individual gaming habits.

### **Cultural and Language Considerations**

* Support for only English language to cater to a diverse player base.

### **Training and Documentation Needs**

* User-friendly tutorials within the game.

# Requirements Specification

## User Interface Requirements

### General UI Principles

* The UI should prioritize simplicity and user-friendliness to be clear to understand for players. Clear and key design principles will be applied throughout all UI components.
* The UI elements across different in-game scenes, including the main menu, research tree, options menu, Heads-Up Display (HUD), and building interface, will maintain a consistent design language for a cohesive visual experience.
* The UI will be responsive to different screen sizes and resolutions, ensuring an optimal viewing and interaction experience across a range of devices.

### Resource Display Interface

* The HUD will be used prominently display essential resources, including but not limited to Wood, Stone, Iron, Research Points, Food, and Population.
* Resource indicators should be strategically placed for easy visibility without obstructing critical gameplay elements.
* Resource values will be used update in real-time, providing players with immediate feedback on their in-game assets.

### Day-and-Night Cycle Indicator Interface

* The HUD should include a sun element to visually represent the time of day, providing players in making strategic decisions based on the day-and-night cycle.
* The day-and-night cycle indicator should serve as a crucial element, informing players of the impending nightfall and the need for strategic planning to survive the night

### Research Tree Interface

* The UI should present technology nodes in a clear and organized manner, ensuring players can easily understand the tech tree structure.
* The UI should display the number of research points earned, providing players with real-time feedback on their progress.

### Building Construction Display Interface

* Icons representing different types of buildings will be clear and easily distinguishable, facilitating efficient selection by players.
* The UI will have different sections for all the different building types to make it easy to find the desired buildings for players. 

### Main Menu Interface

* The main menu UI should provide intuitive navigation, allowing players to access key features such as starting a new game, loading a saved game, accessing options, and exiting the game.

### Options Menu Interface

* The options menu will include settings for graphics and sound volume options for players to change depending on their priorities.

## Functional Requirements

### Game Initialization:

When the game starts a level, the system starts a game session initialization process. This involves creating a grid based terrain with required recourse nodes on that grid procedurally, loading the player's progress, acquired resources, ensuring a seamless continuation of their previous sessions if there is any. The system also sets up the day and night cycle from the start or the previous sessions time if there was a session. When a level starts for the first time the system will act accordingly and provide the necessary recourses to the player for their start of the level such as enough wood and population to start building a base. Initialization system may also consider to show tutorials or not depending on the progress the user has made.

### Daytime Resource Management:

Players are supposed to gather an array of resources during the daytime phase. These include wood, stone, iron, and research points, all crucial for the construction and upgrading of various in-game structures. Wood, stone and iron can be gathered by building the corresponding gathering buildings near or on top of the corresponding resource nodes on the map.  Research points can be acquired by building special research buildings. All these buildings can be upgraded to gather more resources and has to be protected from the invaders to keep gathering them.

### Building Construction:

In the expansive world of Night Keepers, players are tasked with the critical responsibility of resource gathering during the daylight phase. The five essential resources— food, wood, stone, iron, and research points—serve as the lifeblood for the construction and enhancement of various in-game structures, forming the backbone of the city's development. To harness these vital resources, players must strategically position and construct specialized gathering buildings adjacent to or directly atop corresponding resource nodes scattered across the map. Each resource type has its dedicated gathering facility.

### Unit Production:

In the game, unit production revolves around three distinct unit types: Villagers, Workers, and Soldiers. Each of these unit types serves a unique and integral role contributing to various facets of the player's strategic objectives. Villagers are the foundation of the in-game society and ensuring the growth and development of the Population. Workers, on the other hand, are specialized in construction research and efficient resource extraction, ensuring a steady supply of crucial materials. Soldiers, the third unit type, play a crucial role in defending the community from external threats. Each type of unique soldier units possesses its own set of distinct attributes, strengths, and weaknesses, adding depth to the strategic choices players make.

### Population Management:

In the game, players wield absolute authority over their population. The core of this control lies in the Population Management system, a pivotal element of gameplay. This system offers players the dynamic flexibility to strategically assign the population to diverse tasks and structures directly impacting the efficiency. From resource collection to construction and research, these decisions play a critical role in ensuring optimal resource utilization.

### Day and Night Cycle:

The game introduces a dynamic day and night cycle, significantly impacting gameplay dynamics. Daytime primarily focuses on resource management and strategic planning, while night-time transitions into intense battles against enemy forces.


### Night Time Battle Mechanics:

Just before night time begins in the game the player will be alerted by the next wave of enemies and where they will come from on the map. During night time battles, the player has the responsibility to position their units on the map. This includes deploying archers, war machines, and foot soldiers etc. strategically to fend off enemy attacks and defend their base. Nigh time battles start after the player is done deploying their troops and defences. The battles will play out like a simulation and the player will have no control over their units once the battle starts.

### Unit AI Control:

This system effectively guides unit forces using A* algorithm to locate and engage opponents during night time battles. Additionally, depending on the unit type they can prioritize different targets based on their location and type. Some  unit types might prioritize attacking buildings or directly at other units. Unit AI will decide what each unit on the battlefield will do according to their stats, position and preferences.

### Victory Conditions:

Players strive for victory by successfully defending their base throughout the challenging night-time battles. The primary objective is to prevent the base from being besieged, achieving triumph in the face of formidable enemy assaults.

### Technology Tree:

To enhance strategic depth, the game incorporates a comprehensive technology tree. This feature empowers players to unlock new technologies and upgrades using accumulated research points, providing a sense of progression and diversifying gameplay possibilities.

## UML

### Use Case Diagrams

![Blank_diagram_4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/83227273/5f62c75c-3c0f-44fd-a59c-cb048b7c27a9)
![Blank board](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/83227273/ef7a0533-be0d-4bc8-a906-8983ced58005)


### Use Case Descriptions

* #### Place Building Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-01, Place Building |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to construct various types of buildings within their base during the daytime. The action is crucial for resource gathering, unit production, defence, and overall strategic planning. |
| Main Flow | • The player accesses the building menu or interface.<br />• The player selects a specific building type they want to construct.<br />• The game interface switches to building placement mode.<br />• The player can freely navigate the camera to choose the desired location.<br />• The player clicks or taps on the chosen location to initiate the building placement.<br />• The resources needed for the building reduced from the players over all recourses. |
| Alternative Flow | If the selected location for building placement is invalid, the system notifies the player. If the player doesn't have the needed resource, the system notifies the player.  |
| Special Requirements | The player must have sufficient resources for the selected building. The player must be in the daytime phase of the game for specific buildings. |
| Related Use Cases | UC-09, UC-08, UC-17|

* #### Remove Building Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-02, Remove Building |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to remove or dismantle a previously constructed building within their base. Removing a building is a strategic decision that allows the player to adjust their base layout or repurpose resources. |
| Main Flow | • The player accesses the building management menu or interface.<br />• The player selects a specific building they want to remove.<br />• The game system presents a confirmation prompt to ensure the player's intent to remove the selected building.<br />• The system refunds a portion of the resources invested in the construction of the selected building.<br />• Once the dismantling time elapses, the building is successfully removed from the base. |
| Alternative Flow | If the selected building is currently under construction or upgrade, the system notifies the player that removal is not possible at the moment. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-08, UC-17 |

* #### Upgrade Building Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-03, Upgrade Building |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to upgrade an existing building within their base. Upgrading a building enhances its capabilities, providing the player with advanced features, increased efficiency, or additional benefits. |
| Main Flow | • The player accesses the building management menu or interface.<br />• The player selects a specific building they want to upgrade.<br />• The resources needed for the building reduced from the players over all recourses.<br />• Once the upgrade time elapses, the building is successfully upgraded to the next level. |
| Alternative Flow | If the selected building is currently under construction or upgrade, the system notifies the player that removal is not possible at the moment. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-09, UC-17 |

* #### Destroy Building Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-04, Destroy Building |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This use case represents the automated process triggered by the Enemy AI when launching an attack on a building. The attack results in the destruction of the targeted building, impacting the player's strategic resources and overall defence. |
| Main Flow | • The Enemy AI selects a target building for attack.<br />• The attack is initiated.<br />• Once the enough dame taken by the building, the targeted building is destroyed. |
| Alternative Flow | If the player successfully defends the building, the attack is repelled. The targeted building remains intact, and the player retains its benefits. |
| Special Requirements | The player must be in the night-time phase of the game. |
| Related Use Cases | UC-14, UC-17 |

* #### Produce Unit Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-05, Produce Unit |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to produce soldiers, vehicles, or other types of troops as well as workers units in their own base. Producing units is crucial to developing the base, strengthening the player's army, and preparing for potential night enemy attacks. |
| Main Flow | • The player accesses the unit production menu or interface.<br />• The player chooses the specific type of unit they want to produce.<br />• The game system checks whether the player has sufficient resources to initiate unit production.<br />• If resources are available, the system drops the required resources from the player's inventory.<br />• The system starts the unit production process by displaying a progress indicator or timer.<br />• Once the production process is completed, the new unit becomes available to the player. |
| Alternative Flow | If the player does not have enough resources, the system notifies the player and prevents the production process from starting. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-09, UC-17 |

* #### Upgrade Unit Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-06, Upgrade Unit |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to upgrade existing units in their base. Upgrading units increases their efficiency and is essential to maintaining a powerful and effective experience. |
| Main Flow | • The player accesses the unit upgrade menu or interface.<br />• The player chooses the specific type of unit they want to upgrade.<br />• The game system checks whether the selected unit is eligible for upgrade and whether the player has sufficient  resources.<br />• If the unit is suitable and the resources are available, the system deducts the necessary upgrade resources from the player's inventory.<br />• The system initiates the unit upgrade process by displaying a progress indicator or timer.<br />• Once the upgrade process is complete, the selected unit gains enhanced attributes or abilities. |
| Alternative Flow | If the selected unit is not eligible for an upgrade or the player lacks the necessary resources. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-09, UC-17 |

* #### Destroy Unit Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-07, Destroy Unit |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This use case represents the scenario when the enemy AI destroys military units or buildings within the player's base. Units can be destroyed by the enemy during night attacks and the player must adapt his defensive strategy against such threats. |
| Main Flow | • The game system triggers night attacks launched by enemy AI.<br />• The enemy AI selects specific military units or buildings in the player's base as targets for destruction and selected units are fighting enemy forces.<br />• If the player's units are overwhelmed the targeted units are destroyed. |
| Alternative Flow | If the player's units successfully repel the enemy attack, no destruction occurs. |
| Special Requirements | This use case is specific to night-time attacks initiated by the enemy. |
| Related Use Cases | UC-14, UC-15, UC-17 |

* #### Gain Resource Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-08, Gain Resource |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This use case represents the player's action of gathering resources from various nodes on the game map. Resources are essential for building structures, producing units, and upgrading existing buildings. |
| Main Flow | • The gathered resources are added to the player's over all resources. |
| Alternative Flow | If any of the resource capacity is full, Player can't gather any further recourses. |
| Special Requirements | The player must be in the daytime phase of the game.  |
| Related Use Cases | UC-01, UC-02, UC-17 |

* #### Spend Resource Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-09, Spend Resource |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This use case represents the system's spend resources on various in-game activities, such as constructing buildings, recruiting units, or researching technologies. Spending resources is essential for the development. |
| Main Flow | • The spend resources are decreased from the player's over all resources. |
| Alternative Flow | If there are not enough resources, the resource can not be used. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-01, UC-03, UC-05, UC-06, UC-17 |

* #### Assign to Building Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-10, Assign to Building |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's action of assigning worker to work on specific buildings. Assigning workers to different buildings serves the purpose of managing resources on that building. |
| Main Flow | • The player accesses the Unit assigning menu or interface by clicking the building.<br />• The game system displays the number of available villagers suitable for work. The player can see the current population of available workers.<br />• The player decides how many villagers they want to assign on to building.<br />• Once the number is selected, the new villagers added to selected building. |
| Alternative Flow | If the player attempts to allocate more workers than available, the system notifies the player. |
| Special Requirements | The player must be in the daytime phase of the game. The player must have a sufficient population of available workers for assignments. Buildings may have maximum capacity limits for workers based on their type and level. |
| Related Use Cases | UC-17 |

* #### Increase Population Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-11, Increase Population |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to increase the population. Increasing population is necessary for economic growth, resource management, and the ability to field larger armies. The basic condition for population growth is to employ at least two workers in a building. |
| Main Flow | • The player selects a specific building that can accommodate population growth (e.g., housing).<br />• The player assigns at least two workers to the selected building.<br />• The game system checks if the player has sufficient resources and available space to accommodate the population increase.<br />• If resources and space are available and at least two workers are assigned, the system deducts the required resources, and the population begins to grow.<br />• A progress indicator or timer displays the time required for the population increase to take effect.<br />• Once the process is complete, the population of the base is increased, providing additional villagers or potential military recruits. |
| Alternative Flow | If the player assigns fewer than two workers to the selected building, the system notifies the player that a minimum of two workers is required for population growth. If the player lacks the necessary resources or available space, the system notifies the player that population increase is not possible at the moment. |
| Special Requirements | The player must be in the daytime phase of the game. At least two workers must be assigned to the selected building for population increase. |
| Related Use Cases | UC-09, UC-17 |

* #### Decrease Population Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-12, Decrease Population |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This use case represents the scenario where the population of the player decreases due to enemy attacks, resulting in the loss of units. |
| Main Flow | • The game system triggers night attacks launched by enemy AI.<br />• The enemy AI selects specific units and buildings in the player's base as targets for destruction.<br />• If the player's units or buildings are destroyed or the enemy successfully breaches the base defences, the targeted units are killed and the population is reduced. |
| Alternative Flow | If the player's units successfully repel the enemy attack, no population decrease occurs. |
| Special Requirements | The player must be in the night-time phase of the game. Population decrease is solely a result of enemy attacks. |
| Related Use Cases | UC-17 |

* #### Place Defences Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-13, Place Defences |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's action of strategically placing both defensive structures and units. The goal is to create a unified and cohesive defence against night-time attacks. |
| Main Flow | • The game system displays the available defence structures and units that the player can place.<br />• The player enters the defence placement mode, where the environment grid is displayed.<br />• The player chooses specific locations on the grid, the player strategically places defence structures and units.<br />• The game system validates the placement of the defences and units. |
| Alternative Flow | If there is a defence or unity that are already placed in the location user wants to place it user cant place the building. |
| Special Requirements | The player must be in the night-time phase of the game. |
| Related Use Cases | UC-09, UC-17 |

* #### Start Battle Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-14, Start Battle |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to begin the night phase of the game. |
| Main Flow | • The player accesses the the button in the HUD that ends the day cycle.<br />• The system changes the day cycle to the night cycle. |
| Alternative Flow | There is no alternative flow. |
| Special Requirements | The player must be at the end of the daytime phase of the game. |
| Related Use Cases | UC-13, UC-17 |

* ####  Unit AI Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-15, Unit AI |
| Primary Actor | System |
| Secondary Actor | None |
| Description | This usage scenario outlines the behaviour of military units, villagers and enemies controlled by the game's artificial intelligence at different stages of the game, including both day and night. |
| Main Flow | • At daytime workers focus on the task of gathering resources.<br />• At night-time units assigned to defensive roles actively engage enemies attempting to breach the base and enemies attack the base.<br />• Workers retreat to safe places  during night attacks. |
| Alternative Flow | There is no alternative flow. |
| Special Requirements | The AI behaviour is responsive to changes in player's base environment, adapting to external threats. |
| Related Use Cases | UC-14, UC-17 |

* ####  Gain New Technology Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-16, Gain New Technology |
| Primary Actor | User |
| Secondary Actor | System |
| Description | This use case represents the player's interaction with the game interface to acquire and apply new technological advancements. Gaining new technology provides the player with access to new features or improved capabilities. |
| Main Flow | • The player accesses the technology research menu or interface.<br />• The player selects a specific technology tree or category they want to explore.<br />• The system displays available technologies within the selected category, indicating their resource requirements.<br />• The player chooses a particular technology to research and invests the required resources.<br />• Once the research is complete, the new technology becomes available for application. |
| Alternative Flow | If the player lacks the required resources for a chosen technology, the system notifies them and prompts resource acquisition before allowing research initiation. |
| Special Requirements | The player must be in the daytime phase of the game. |
| Related Use Cases | UC-09, UC-17 |


* ####  Day and Night Cycle Use Case Description

| Elements | Details |
| --- | --- |
| ID and Name | UC-17, Day and Night Cycle |
| Primary Actor | System |
| Secondary Actor | User |
| Description | This use case describes the dynamic transition between day and night within the game. The day and night cycle is a fundamental aspect that influences gameplay, resource management, and enemy behaviour. |
| Main Flow | • The game starts in the daytime phase, providing a bright and clear environment for players to manage resources, construct buildings, and strategize.<br />• Resources are collectible during this phase.<br />• Players can place and upgrade buildings, assign workers to buildings, and prepare defences for the upcoming night-time attacks.<br />• Night-time brings darkness and a sense of urgency. The player receives alerts about the directions from which enemy forces will attack.<br />• The player loses the ability to collect resources during the night-time phase.<br />• Unit AI for enemy units becomes active, launching attacks on the player's base.<br />• Defensive structures and units are automatically engaged in battles based on the player's placements. |
| Alternative Flow | If the player's base is breached, there are consequences, including resource losses and potential damage to buildings. |
| Special Requirements | The day and night cycle follows a predefined time ratio, providing a balanced gameplay experience. Certain in-game actions, such as placing defences and assigning workers, are restricted to the daytime phase. Unit AI behaviour for enemy units is on in the the night-time. |
| Related Use Cases | All use cases |

## Software System Attributes
| Attributes | Description |
| --- | --- |
| Performance | The game should run smoothly with acceptable response times, even during resource-intensive tasks. |
| Usability | The game will be user-friendly and provide an intuitive interface for players of varying skill levels. |
| Adaptability | The game should adapt to varying user tactics and preferences, providing a personalized experience. |
| Consistency | Game elements and rules must remain consistent and provide players with a predictable experience. |
| Security | Because there is no personal information collected or kept of the user, there are no security constraints. |
| Portability | Because the system will be developed on computer environment, it can work only on computer environment. |
| Scalability | The architecture should be built in such a way that it is easy to update the game. |

## Safety Requirement

### Visual Health:

* Recommend adequate lighting in the gaming environment to reduce eye strain.
* Suggest adjusting screen brightness and contrast for optimal viewing conditions.

# References

We used IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.



