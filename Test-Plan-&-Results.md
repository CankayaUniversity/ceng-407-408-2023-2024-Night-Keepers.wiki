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

# 1. Introduction

## 1.1. Overview

This test aims to measure the Night Keepers game's gameplay mechanics, in-game balance, optimization and the level of enjoyment that players will get from the game.

## 1.2. Scope

This testing document covers all major aspects of the "Night Keepers" game, including but not limited to:

* Game Mechanics: Resource management, unit production, building construction, and battle mechanics.
* User Interface (UI): Main menu, in-game HUD, research tree, options menu, and building interface.
* AI Behavior: Enemy AI strategies, unit AI during battles, and adaptive difficulty.
* Performance: Load times, frame rates, and responsiveness across different hardware configurations.
* Functionality: Ensuring all game features work as intended, including resource gathering, unit production, and day-night transitions.

## 1.3. Terminology

| Acronym | Definition            |
|---------|-----------------------|
| GP      | Game Performance      |
| AIB     | AI Behaviour          |
| SS      | Sound Settings        |
| NRT     | Night Resource Test   |
| MM      | Main Menu             |
| RG      | Resource Gathering    |
| ES      | Enemy Stats           |
| MG      | Map Generation        |
| GC      | Grid Control          |
| BUI     | Building UI           |
| UI      | User Interface        |
| US      | Unit Stats            |
| REC     | Research Control      |
| PF      | Path Finding          |
| SM      | State Machine         |
| DNC     | Day And Night Control |
| DNU     | Day And Night UI      |
| RC      | Resource Control      |
| GB      | Game Balance          |
| RET     | Research Test         |
| PM      | Pause Menu            |
| TT      | Town Hall Test        |
| DRT     | Day Resource Test     |
| DL      | Directional Light     |
| RP      | Research Point        |
| FB      | Farm Building         |
| SB      | Stone Building        |
| LB      | Lumberjack Building   |
| BC      | Barrack Control       |
| CC      | Camera Control        |
| FPS     | Frame Per Second      |
| SQ      | Shaders Quality       |
| UB      | Upgrade Building      |
| UNB     | Unlock Building       |
| RP      | Research Point        |

# 2. Features To Be Tested

This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1 Game Performance (GP)
Tests made to ensure that the game does not cause problems such as performance loss while playing it like FPS(Frame Per Second) drop.

## 2.2 AI Behaviour (AIB)
Ensuring correct and stable operation of artificial intelligence in the game.

## 2.3 User Interface (UI)
Examine the interfaces that will guide users through the game will be designed and tested to ensure they work correctly.

## 2.4 Research Control(REC)
The minimum system requirements of the game have been determined according to the results of the tests carried out on high-end systems and low-end systems.

## 2.5 Resource Gathering (RG) 
Testing the collectability of resources in the game.

## 2.6 Map Generation (MG)
Testing whether the map can be created randomly when the game is started and the correct and balanced distribution of resources.

## 2.7 Day And Night Control(DNC)
Testing the correct operation of day and night synchronization. 

# 3. Features Not To Be Tested

## 3.1 Difficulty Settings(DS)
A feature that affects enemy statistics in-game requires more than one section to test.

# 4. Item Pass/Fail Criteria 
Comparing the actual test result with the expected result specified in the test case is the standard procedure for determining if a test case succeeds or fails.

## 4.1 Exit Criteria 
The requirements that must be fulfilled for testing to be deemed successful and for the product to be prepared for release are outlined in exit criteria.

* 100% of the test cases are executed
* 95% of the test cases passed
* All High and Medium Priority test cases passed

# 5. References
[1] https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/files/14813009/408_Test_Plan_Document.docx.pdf, March 30, 2024

# 6. Test Design Specifications

## 6.1. Game Performance (GP)
### 6.1.1.Subfeatures to be tested
6.1.1.1. Frame Per Second (GR.FPS)

Measures how many individual frames are displayed by a game or video each second, influencing the fluidity and responsiveness of the visual experience.

6.1.1.2. Shaders Quality (GR.SQ)

Refers to the level of detail and realism in rendering effects such as lighting, shadows, and textures, enhancing the visual depth and atmosphere of the game.

### 6.1.2. Test Cases


| TC ID      | Requirements | Priority | Scenario Description                                                                                                   |
|------------|---------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| GP.FPS.01  | 3.1.1         | H        | Due to the polygon count of 3D assets and the large number of models, it led to an increase in the number of Batches in our Scene, resulting in a large fps loss. |
| GP.FPS.02  | 3.1.1         | H        | To apply subsurface scattering, we needed to calculate the thickness of these models in our vegetational, but calculating the thickness of all models at runtime had a negative impact on our fps. |
| GP.FPS.03  | 3.1.1         | M        | We created the grids we created using the Unity Default plane, but the unity default grid was increasing the number of batches due to the high polygon. |
| GP.FPS.04  | 3.1.1         | M        | The grid shaders we created were decreasing our fps due to shadow casting.                                             |


| TC ID      | Requirements | Priority | Scenario Description                                                                                                   |
|------------|---------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| GP.SQ.01   | 3.1.2         | H        | We saw that there is no wind simulation for vegetation in Unity Default shaders.                                       |
| GP.SQ.02   | 3.1.2         | H        | We saw that there is no subsurface scattering for vegetation in Unity Default shaders.                                 |
| GP.SQ.03   | 3.1.2         | H        | We saw that there is no rim lighting in Unity Default shaders.                                                         |
| GP.SQ.04   | 3.1.2         | L        | In the Unity Default shader, we saw that there is no shader for us to make the dissolve animation of our buildings.    |

## 6.2. AI Behaviour (AIB)
### 6.2.1. Subfeatures to be tested
6.2.1.1. Path Finding (AIB.PF)

Computational process of determining the shortest or most efficient route between two points in a given space.

6.2.1.2. State Machine (AIB.SM)

Computational model used to design systems by defining a set of states, transitions between those states, and actions, allowing the system to change its behavior based on its current state and inputs.

### 6.2.2. Test Cases


| TC ID       | Requirements | Priority | Scenario Description                                                    |
|-------------|--------------|----------|------------------------------------------------------------------------|
| AIB.PF.01   | 3.2.1        | H        | Units can find their way around the map.                                |
| AIB.PF.02   | 3.2.1        | H        | Units can find their way around the map without crashing into buildings.|


| TC ID       | Requirements | Priority | Scenario Description                                                    |
|-------------|--------------|----------|------------------------------------------------------------------------|
| AIB.SM.01   | 3.2.2        | H        | Units are successfully shifting from chase behavior to attack behavior. |
| AIB.SM.02   | 3.2.2        | H        | Units can identify enemy units.                                         |

## 6.3. User Interface (UI)
### 6.3.1. Subfeatures to be tested
6.3.1.1. Main Menu (UI.MM)

Primary navigational interface of a system or application, providing users with access to its various features and functions through organized options and quit.

6.3.1.2. Building UI (UI.BUI)

Designing and implementing the building elements and interactive components of a software application to ensure a seamless and intuitive user experience.

6.3.1.3. Day and Night UI (UI.DNU)

Visual element showing the concept of day and night in the game.

6.3.1.4. Pause Menu (UI.PM)

Interface that temporarily halts gameplay, providing players with options such as resuming the game, adjusting settings, or exiting to the main menu.

### 6.3.2. Test Cases

| TC ID      | Requirements | Priority | Scenario Description                                                   |
|------------|--------------|----------|-----------------------------------------------------------------------|
| UI.MM.01   | 3.3.1        | H        | Tested the launch button to start the game.                            |
| UI.MM.02   | 3.3.1        | H        | Tested options button to change and adjust the game's settings.        |
| UI.MM.03   | 3.3.1        | H        | The quit button to exit the game was tested.                           |


| TC ID      | Requirements | Priority | Scenario Description                                                   |
|------------|--------------|----------|-----------------------------------------------------------------------|
| UI.BUI.01  | 3.3.2        | H        | Buildings are selected by pressing on their respective buttons.        |
| UI.BUI.02  | 3.3.2        | M        | Navigate the menu by pressing the menu and back buttons.               |


| TC ID      | Requirements | Priority | Scenario Description                                                   |
|------------|--------------|----------|-----------------------------------------------------------------------|
| UI.DNU.01  | 3.3.3        | H        | The interface shows whether it is day or night.                        |

| TC ID      | Requirements | Priority | Scenario Description                                                   |
|------------|--------------|----------|-----------------------------------------------------------------------|
| UI.PM.01   | 3.3.4        | H        | Tested pause button to stop the game.                                  |
| UI.PM.02   | 3.3.4        | H        | Tested pause button to open the menu.                                  |

## 6.4. Research Control (REC)
### 6.4.1. Subfeatures to be tested
6.4.1.1. Research Point (REC.RP)

Research points are used to unlock new buildings and upgrades.

6.4.1.2. Unlock Building (REC.UNB)

Unlocks new building types.

6.4.1.3. Upgrade Building (REC.UB)

Upgrades existing buildings.

### 6.4.2. Test Cases

| TC ID     | Requirements | Priority | Scenario Description                                  |
|-----------|--------------|----------|------------------------------------------------------|
| REC.RP.01 | 3.4.1        | H        | Research points acquired after building the research building. |


| TC ID       | Requirements | Priority | Scenario Description                       |
|-------------|--------------|----------|-------------------------------------------|
| REC.UNB.01  | 3.4.3        | H        | Buildings can be unlocked via research tree. |


| TC ID     | Requirements | Priority | Scenario Description                       |
|-----------|--------------|----------|-------------------------------------------|
| REC.UB.01 | 3.4.2        | H        | Buildings can be upgraded via research tree. |


## 6.5. Resource Gathering (RG)
### 6.5.1. Subfeatures to be tested
6.5.1.1. Resource Control (RG.RC)

Balanced spending and earning of resources in the game.

### 6.5.2. Test Cases

| TC ID   | Requirements | Priority | Scenario Description                                                                                               |
|---------|--------------|----------|-------------------------------------------------------------------------------------------------------------------|
| RG.RC.01| 3.5.1        | H        | The number of resources gained in the building should be sufficient for the player to continue the game, but not more than necessary.|
| RG.RC.02| 3.5.1        | H        | Buildings, e.g. Farm Building, Stone Building, Lumberjack Building, etc., do not have too much or too little construction material.|
| RG.RC.03| 3.5.1        | M        | Having visual models specific to a resource so that players can understand where that resource is located.         |

## 6.6. Map Generation (MG)
### 6.6.1. Subfeatures to be tested
6.6.1.1. Grid Control (MG.GC)

Even and smooth distribution of the type of each of the tillers.

### 6.6.2. Test Cases

| TC ID   | Requirements | Priority | Scenario Description                                                            |
|---------|--------------|----------|---------------------------------------------------------------------------------|
| MG.GC.01| 3.6.1        | H        | Propagation algorithm should be made to make resource allocations smoother      |
| MG.GC.02| 3.6.1        | H        | Seed algorithm must be made so that the generated map can be generated again    |

## 6.7. Day And Night Control (DNC)
### 6.7.1. Subfeatures to be tested
6.7.1.1. Resource Control (DNC.RC)

Balanced spending and earning of resources in the game.

6.7.1.2. Directional Light (DNC.DL)

Light source which falls from a direction on all objects in the game scene.

### 6.7.2. Test Cases

| TC ID      | Requirements | Priority | Scenario Description                                                       |
|------------|--------------|----------|----------------------------------------------------------------------------|
| DNC.RC.01  | 3.7.1        | H        | Restrict player resource spending and earning to daytime.                  |

| TC ID      | Requirements | Priority | Scenario Description                                                                                             |
|------------|--------------|----------|------------------------------------------------------------------------------------------------------------------|
| DNC.DL.01  | 3.7.2        | H        | Directional Light needs to be rotated to match the morning and evening duration of the game to ensure a day-night cycle. |
| DNC.DL.02  | 3.7.2        | M        | In the day and night cycle, the base color of Directional Light should be suitable for this cycle.                |

# 7. Detailed Test Cases

### 7.1 GP.FPS.01

| TC_ID       | GP.FPS.01                                                                                                                                   |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **Purpose** | Due to the polygon count of 3D assets and the large number of models, it led to an increase in the number of Batches in our Scene, resulting in a large fps loss. |
| **Requirements** | 3.1.1                                                                                                                                   |
| **Priority**  | High                                                                                                                                       |
| **Dependency** | None                                                                                                                                    |
| **Procedure**  | To optimize the models, we reduced the number of polygons of 3D Assets away from the camera using the Level of Detail method, and by combining multiple similar models, we reduced the number of Batches and increased our game from 30 fps avg. before optimization to 300 fps after optimization. |

### 7.2 GP.FPS.02

| TC_ID    | GP.FPS.02  |
|----------|-------------|
| **Purpose** | To apply subsurface scattering, we needed to calculate the thickness of these models in our vegetation, but calculating the thickness of all models at runtime had a negative impact on our fps. |
| **Requirements** | 3.1.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | We calculated the sun angle in our scene and applied subsurface in a way that is opposite to this angle. |

### 7.3 GP.FPS.03

| TC_ID    | GP.FPS.03  |
|----------|-------------|
| **Purpose** | We created the grids we created using the Unity Default plane, but the Unity default grid was increasing the number of batches due to the high polygon. |
| **Requirements** | 3.1.1 |
| **Priority** | Medium |
| **Dependency** | None |
| **Procedure** | We solved this problem using a plane model with 2 triangles. |

### 7.4 GP.FPS.04

| TC_ID    | GP.FPS.04  |
|----------|-------------|
| **Purpose** | The grid shaders we created were decreasing our fps due to shadow casting. |
| **Requirements** | 3.1.1 |
| **Priority** | Medium |
| **Dependency** | None |
| **Procedure** | We turned off the shader casting of the models of the grids. |

### 7.5 GP.SQ.01

| TC_ID    | GP.SQ.01  |
|----------|-------------|
| **Purpose** | We saw that there is no wind simulation for vegetation in Unity Default shaders. |
| **Requirements** | 3.1.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | We created a smooth alpha map using trigonometric functions in the custom shader and used this alpha map as a vertex displacement in our model. |

### 7.6 GP.SQ.02

| TC_ID    | GP.SQ.02  |
|----------|-------------|
| **Purpose** | We saw that there is no subsurface scattering for vegetation in Unity Default shaders. |
| **Requirements** | 3.1.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | We calculated the sun angle in our scene and applied subsurface in a way that is opposite to this angle. |

### 7.7 GP.SQ.03

| TC_ID    | GP.SQ.03  |
|----------|-------------|
| **Purpose** | We saw that there is no rim lighting in Unity Default shaders. |
| **Requirements** | 3.1.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | By calculating the sun angle in our scene, we made our models more prominent by using an emissive map correctly for this angle. |

### 7.8 GP.SQ.04

| TC_ID    | GP.SQ.04  |
|----------|-------------|
| **Purpose** | In the Unity Default shader, we saw that there is no shader for us to make the dissolve animation of our buildings. |
| **Requirements** | 3.1.2 |
| **Priority** | Low |
| **Dependency** | None |
| **Procedure** | Using a noise alpha map and position, we animated the model to dissolve from top to bottom. |

### 7.9 AIB.PF.01

| TC_ID    | AIB.PF.01  |
|----------|-------------|
| **Purpose** | Units can find their way around the map. |
| **Requirements** | 3.2.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Unity Navmesh agent uses A* to find a path. |

### 7.10 AIB.PF.02

| TC_ID    | AIB.PF.02  |
|----------|-------------|
| **Purpose** | Units can find their way around the map without crashing into buildings. |
| **Requirements** | 3.2.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Unity Navmesh agent uses A* to find a path without hitting buildings. |

### 7.11 AIB.SM.01

| TC_ID    | AIB.SM.01  |
|----------|-------------|
| **Purpose** | Units are successfully shifting from chase behavior to attack behavior. |
| **Requirements** | 3.2.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Units are using state machine to switch between different behaviours. |

### 7.12 AIB.SM.02

| TC_ID    | AIB.SM.02  |
|----------|-------------|
| **Purpose** | Units can identify enemy units. |
| **Requirements** | 3.2.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Units use physics cast to identify enemy unit. |

### 7.13 UI.MM.01

| TC_ID    | UI.MM.01  |
|----------|-------------|
| **Purpose** | Tested the launch button to start the game. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Main Menu script has been created to start the game. |

### 7.14 UI.MM.02

| TC_ID    | UI.MM.02  |
|----------|-------------|
| **Purpose** | Tested options button to change and adjust the game's settings. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Options Menu script has been created to set the settings of the game. |

### 7.15 UI.MM.03

| TC_ID    | UI.MM.03  |
|----------|-------------|
| **Purpose** | The quit button to exit the game was tested. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Quit function has been used to exit the game. |

### 7.16 UI.BUI.01

| TC_ID    | UI.BUI.01  |
|----------|-------------|
| **Purpose** | Buildings are selected by pressing on their respective buttons. |
| **Requirements** | 3.3.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Buttons were created for buildings and assigned to these buttons. |

### 7.17 UI.BUI.02

| TC_ID    | UI.BUI.02  |
|----------|-------------|
| **Purpose** | Navigate the menu by pressing the menu and back buttons. |
| **Requirements** | 3.3.2 |
| **Priority** | Medium |
| **Dependency** | None |
| **Procedure** | A return button has been created. |

### 7.18 UI.DNU.01

| TC_ID    | UI.DNU.01  |
|----------|-------------|
| **Purpose** | The interface shows whether it is day or night. |
| **Requirements** | 3.3.3 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | An asset showing the day and night cycle was created. |

### 7.19 UI.PM.01

| TC_ID    | UI.PM.01  |
|----------|-------------|
| **Purpose** | Tested pause button to stop the game. |
| **Requirements** | 3.3.4 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Stop button has been created. |

### 7.20 UI.PM.02

| TC_ID    | UI.PM.02  |
|----------|-------------|
| **Purpose** | Tested pause button to open the menu. |
| **Requirements** | 3.3.4 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Stop button has been created. |

### 7.21 REC.RP.01

| TC_ID    | REC.RP.01  |
|----------|-------------|
| **Purpose** | Research points acquired after building the research building. |
| **Requirements** | 3.4.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Research buildings gather research points with time. |

### 7.22 REC.UB.01

| TC_ID    | REC.UB.01  |
|----------|-------------|
| **Purpose** | Buildings can be upgraded via research tree. |
| **Requirements** | 3.4.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | By spending research points, you can acquire new upgrades. |

### 7.23 REC.UNB.01

| TC_ID    | REC.UNB.01  |
|----------|-------------|
| **Purpose** | Buildings can be unlocked via research tree. |
| **Requirements** | 3.4.3 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | By spending research points, you can unlock new buildings. |

### 7.24 RG.RC.01

| TC_ID    | RG.RC.01  |
|----------|-------------|
| **Purpose** | The number of resources gained in the building should be sufficient for the player to continue the game, but not more than necessary. |
| **Requirements** | 3.5.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Limiting the max number of resources keeps the balance. |

### 7.25 RG.RC.02

| TC_ID    | RG.RC.02  |
|----------|-------------|
| **Purpose** | Buildings, e.g. Farm Building, Stone Building, Lumberjack Building, etc., do not have too much or too little construction material. |
| **Requirements** | 3.5.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Construct costs are set in a way that is balanced. |

### 7.26 RG.RC.03

| TC_ID    | RG.RC.03  |
|----------|-------------|
| **Purpose** | Having visual models specific to a resource so that players can understand where that resource is located. |
| **Requirements** | 3.5.1 |
| **Priority** | Medium |
| **Dependency** | None |
| **Procedure** | Every resource building has its own visual model. |

### 7.27 MG.GC.01

| TC_ID    | MG.GC.01  |
|----------|-------------|
| **Purpose** | Propagation algorithm should be made to make resource allocations smoother. |
| **Requirements** | 3.6.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Resources are allocated by probability. |

### 7.28 MG.GC.02

| TC_ID    | MG.GC.02  |
|----------|-------------|
| **Purpose** | Seed algorithm must be made so that the generated map can be generated again. |
| **Requirements** | 3.6.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Unity random function is used with a seed. |

### 7.29 DNC.RC.01

| TC_ID    | DNC.RC.01  |
|----------|-------------|
| **Purpose** | Restrict player resource spending and earning to daytime. |
| **Requirements** | 3.7.1 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Player cannot earn at night. |

### 7.30 DNC.DL.01

| TC_ID    | DNC.DL.01  |
|----------|-------------|
| **Purpose** | Directional Light needs to be rotated to match the morning and evening duration of the game to ensure a day-night cycle. |
| **Requirements** | 3.7.2 |
| **Priority** | High |
| **Dependency** | None |
| **Procedure** | Directional Light rotates to mimic sun movement. |

### 7.31 DNC.DL.02

| TC_ID    | DNC.DL.02  |
|----------|-------------|
| **Purpose** | In the day and night cycle, the base color of Directional Light should be suitable for this cycle. |
| **Requirements** | 3.2.4 |
| **Priority** | Medium |
| **Dependency** | None |
| **Procedure** | The color of light changes according to time. |




















 














