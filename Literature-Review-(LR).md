# Night Keepers Literature Review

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

## Abstract

This research delves into the core components of the real-time strategy (RTS) gaming genre, with a specific focus on the innovative Night Keepers game project. The analysis places emphasis on the game's intricate mechanics, with a particular spotlight on resource management, construction of buildings, unit production, and combat dynamics. Night Keepers distinguishes itself with a distinctive concept revolving around a day and night cycle, where the critical significance of resource accumulation and robust daytime defense mechanisms becomes apparent. This unique concept not only differentiates Night Keepers from other RTS games but also introduces a novel perspective to the genre.

## Introduction

In recent years, the Game Industry has grown dramatically, estimated market size reaching 159.3 billion dollars even vastly overtaking Hollywood which is estimated at 41.7 billion dollars [[1]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references). With exponential growth in market size leading to technological advancements, Video Games managed to capture audiences of all ages and backgrounds. Among the diverse genres that have contributed to this expansion, strategy games hold a special place. Strategy games are characterized by their focus on critical thinking, resource management, and long-term planning. These games are not only entertaining but also challenging for players to strategize, make decisions, and adapt in ever-changing dynamic virtual worlds.

Game genres are a tool used to describe the characteristics and functions of games and the expectations of players. Game genres can be defined according to different theories and approaches. In the popular sense, game genres are usually categorized according to gameplay mechanics. In this classification, there are many game genres such as FPS (First Person Shooter), RTS (Real Time Strategy), Simulation, RPG (Role Playing Game), Platform and Open World. We emphasize that the concept of game genres is an important tool for game design, development, research and understanding the concept of games.

RTS (Real Time Strategy) games is a type of video game genre that combines strategic thinking, resource management, and real-time action gameplay. Players take the role of a ruler/commander and can build a variety of structures and collect resources. They can create and control their own units and engage in real time strategic combat. Game play consists of fast and multiple actions requiring resource collection and control, base building, technology development, and military unit control [[2][3]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

The core elements of any RTS (Real Time Strategy) game are:

* **Real-Time Gameplay:** Unlike turn-based gameplay in real-time gameplay players have to make decisions quickly.
* **Base Building:** Building a base to collect resources, produce units, defend a structure, research and upgrade is a core part of any RTS game.
* **Resource Management:** Players need to collect and manage resources such as minerals, currency and/or even units. 
* **Unit Control:** Units can be military troops and/or workers/civilians. Effective unit management is key to success in RTS games.

Popular examples of RTS games include classics like “Age of Empires”, “StarCraft”, “Warcraft”. Even though it is not the most popular video game genre right now RTS games continues to hold a passionate player base to this day. This shows that the core elements of RTS genre is deep and engaging for the players

Night Keepers is a real-time strategy game where we manage resources and build armies during the day, and at night, we engage in battles with enemy forces attempting to siege our fortress. The enemies we face are controlled by AI. The primary objective of the game is to defend our fortress successfully by managing resources effectively and preventing it from being besieged.

## What is a Game Engine 

![gameEngines](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/e3e29890-54b5-4ca1-92d8-00b0d687d21c)

A game engine is a software framework or platform designed to facilitate the creation and development of video games. It provides a set of tools, libraries, and systems that game developers can use to build, design, and manage various aspects of a video game, such as graphics, physics, sound, input, and more. Game engines are a crucial part of the game development process as they allow developers to focus on creating game content and gameplay mechanics without having to reinvent the wheel for every new game [[4]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

Game engines typically include these components :

* **Graphics Rendering:** Game engines handle rendering 2D and 3D graphics, including the creation of 3D models, textures, lighting, and special effects. They often support different graphics APIs such as DirectX, OpenGL, Vulkan to run games on various platforms.

* **Physics Simulation:** Many game engines incorporate physics engines to simulate realistic physical interactions within the game world, such as gravity, collision detection, and object behaviour.

* **Audio System:** Game engines manage sound effects, music, and other audio elements within a game. This includes handling 3D audio positioning and spatial audio for an immersive experience.

* **Input Handling:** Game engines provide mechanisms for handling user input, whether it's from a keyboard, mouse, gamepad, touchscreen, or other input devices.

* **Scripting and Programming Tools:** Game engines offer scripting languages or programming interfaces that allow developers to write code to define game logic, character behaviour, and game rules.

* **Artificial Intelligence:** Game engines may include AI tools to create non-player character (NPC) behaviour, pathfinding, and decision-making systems.

* **Networking:** Many modern game engines have networking capabilities to enable multiplayer functionality, either through built-in features or integration with external networking libraries.

* **Asset Management:** Game engines help manage game assets like textures, models, sound files, and other resources.

* **Cross-Platform Support:** Some game engines are designed to target multiple platforms, such as PC, consoles, mobile devices, and the web, making it easier for developers to create games for a wide audience.

* **Editor Tools:** Game engines often come with integrated development environments (IDEs) or editors that streamline the game creation process, allowing developers to design levels, characters, and gameplay elements visually [[5]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Game Engine samples

* [Unity](https://unity.com)
* [Unreal](https://www.unrealengine.com/en-US)
* [CryEngine](https://www.cryengine.com)
* [Godot](https://godotengine.org)

### Unity 

Unity, developed by Unity Technologies, is a cross-platform game engine widely employed for the creation of video games on diverse platforms, including PCs, consoles, mobile devices, and websites. It encompasses critical built-in functionalities such as physics, 3D rendering, and collision detection, sparing developers the need to develop these components from scratch. Unity serves as a comprehensive game development solution, enabling users to construct both 2D and 3D games and various interactive content. The engine facilitates script development using C# and incorporates a visual scripting system. Unity extends support to desktop and mobile platforms, offering the advantage of developing games once and deploying them across a spectrum of platforms, including Windows, macOS, Linux, iOS, and Android, among others. Unity is a feature-rich engine encompassing 3D rendering, physics, animation, lighting, particle systems, audio, input, and an array of other functionalities as part of its core package. In summation, Unity stands as one of the foremost and comprehensive cross-platform game engines extensively embraced by game developers, ranging from large-scale enterprises to smaller entities, thereby facilitating a unified development process across a multitude of platforms.

## What Is Real-Time Strategy (RTS)

Real-time strategy (RTS) games are a subgenre of strategy games. In RTS games, events and actions unfold continuously, allowing players to make constant decisions in a dynamically changing game world. The key elements of RTS games include resource management, base construction, technology research, and unit production.

Players must carefully allocate their resources, strategically expand their bases, research new technologies to gain an edge, and produce units to build and maintain their armies. The genre is renowned for its emphasis on real-time decision-making, requiring players to adapt to changing circumstances and respond swiftly to their opponents' moves. RTS games offer a unique blend of strategic planning and rapid execution, making them a compelling and engaging gaming experience for enthusiasts of the genre [[6]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Real-Time Strategy History

Real-time strategy (RTS) games have a rich history of evolution and development:

#### Origins of RTS

* The RTS genre emerged from a period of evolution and refinement.
* Early games that influenced the genre were not initially designed as such.
* The genre's roots are traced back to separate developments in the UK, Japan, and North America.

#### Early Influences

* _Utopia_ (1981) is considered an early ancestor with both turn-based and real-time elements.
* _Herzog Zwei_ (1989) is often cited as the first true RTS game.

#### Key Developments in the 1990s

* _Dune II_ (1992) introduced core elements like mouse-based unit control and resource gathering.
* Games like _Warcraft_ and _Command & Conquer_ gained popularity.
* _Total Annihilation_ (1997) brought 3D units and focused on macromanagement.
* _StarCraft_ (1998) became a benchmark for the genre.

#### Transition to 3D

* In the late 1990s and early 2000s, 3D RTS games like Homeworld emerged.
* Some games experimented with multi-layered maps and diversified map design.
* _Age of Mythology_ and _Warcraft III_ set the standard for 3D RTS.

#### Specialization and Evolution

* RTS games continued to refine existing concepts with larger unit caps and more unit types.
* Some games introduced strategic control-point systems.
* Others incorporated elements from different genres.

#### MOBA(Multiplayer Online Battle Arena) Subgenre

* MOBA games originated as a subgenre of RTS but evolved to focus more on individual hero control and less on base management and unit production.
* The RTS genre has evolved over time to cater to changing gaming preferences and technology, resulting in a diverse range of games within the genre [[7]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Real-Time Strategy Examples

#### The top 10 best-selling RTS games

| # | Game | Sales | Franchaise | Release Date | Genre | Developer/Publisher|
| --- | --- | --- | --- | --- | --- | --- |
| 1 | StarCraft  | 11 million | StarCraft   | March 31, 1998 | Real-Time Strategy | Blizzard Entertainment |
| 2 | StarCraft II: Wings of Liberty | 6 million | StarCraft | July 27, 2010 | Real-Time Strategy | Blizzard Entertainment |
| 3 | Warhammer 40,000: Dawn of War | 4 million | Warhammer  | September 20, 2014 | Real-Time Strategy | Relic Entertainment / THQ |
| 4 | Command & Conquer | 3 million | Command & Conquer | August 31, 1995 | Real-Time Strategy | Westwood Studios / Virgin Interactive / Electronic Arts |
| 5 | Command & Conquer: Red Alert | 3 million | N/A | October 31, 1996 | Real-Time Strategy | Westwood Studios / Virgin Interactive |
| 6 | Age of Empires | 3 million | Age of Empires | October 15, 1997 | Real-Time Strategy | Ensemble Studios / Microsoft |
| 7 | Warcraft III: Reign of Chaos | 3 million | Warcraft | July 3, 2002 | Real-Time Strategy | Blizzard Entertainment / Sierra Entertainment / Capcom |
| 8 | Warcraft II: Tides of Darkness | 2 million | Warcraft | December 9, 1995 | Real-Time Strategy | Blizzard Entertainment |
| 9 | Age of Empires II: The Age of Kings | 2 million | Age of Empires | September 30, 1999 | Real-Time Strategy | Ensemble Studios / Microsoft |
| 10 | Stronghold: Cursader | 2 million | Stronghold | July 31, 2002 | Real-Time Strategy | FireFly Studios / Take-Two Interactive / Gathering of Developers |

[[8]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references)

#### Most Famous RTS games

* **StarCraft:** StarCraft games are focused on fast-paced competitive battles and are the frontiers of e-sports. The series has faded away recently but it is one of the most popular RTS titles of all time.

* **Command & Conquer:** Command & Conquer is a popular RTS game series with large scale battles and cinematic storytelling.

* **Age of Empires:** One of the most famous RTS games of all time if not the most famous. It allows players to build and progress civilizations throughout various historical periods.

* **Company of Heroes:** This series focuses on tactical combat during World War II. It is knows for its realistic and immersive depiction of war.

* **Warcraft:** One of the most influential RTS games of all time. Known for its fantasy setting, epic battles, and compelling storytelling.

* **The Lord of the Rings: The Battle for Middle-earth:** This series are set in J.R.R. Tolkien's Middle-earth. It allows players to command armies from the world of The Lord of the Rings, engaging in large scale battles and campaigns inspired by the famous fantasy series.

* **Homeworld:** The series is known for its space-based gameplay. It immerses players in commanding fleets of spacecraft across a 3D universe.
[[9]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references)
![famousRTSGames](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/3478d22c-33b9-419f-94cf-76dab1ecfb50)

#### RTS and other games that inspired us for this project

* **Diplomacy is Not an Option:** This is a relatively new title and is loved by the fans of RTS genre. The simplistic yet appealing art direction inspired our own art direction and the resource gathering systems in this game inspired us to create our own unique system for our game.

* **Age of Empires:** Being able to freely manage your population inspired us to make a population managing system that takes inspiration from the likes of Age of Empires.

* **Kingdom Rush:** Although not a RTS game Kingdom Rush is a super popular Tower Defence game and it inspired us to design the wave defence system for our game.

### Common Properties in RTS Games:

![commonRTS](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/57ec706d-ba3e-4b63-a8d3-ae4a7e59a891)

There are multiple common key properties found in almost every RTS game such as

* **Resource Gathering:** Resource gathering is a fundamental aspect of RTS games. Players typically need to collect resources like minerals, energy, or currency from the game world to finance their operations, construct buildings, and produce units.

* **Base Building:** Base building involves constructing various buildings within your in-game base. These structures serve different purposes, such as resource collection, unit production, research, and defence.

* **Unit Production:** Players have the ability to produce units, such as soldiers, vehicles, or other types of troops as well as workers. These units can be used for offense, defence, exploration, and achieving objectives.

* **Technology Tree:** Many RTS games feature a technology tree, which represents the progression of research and development. As players advance through the technology tree, they gain access to more advanced units, upgrades, and abilities.

* **Objective-Based Gameplay:** In most RTS games, players have specific objectives to complete, such as defeating an enemy faction, achieving a particular goal, or securing key locations.

* **Tactical And Real-Time Combat:** Players must control their units in battle, making quick and efficient decisions about positioning, movement, and target selection all in real-time.

### Why Are We Making an RTS Game?

RTS games are by nature deep and hardcore games that appeal to a very passionate fanbase. We are also in that fanbase and we would like to put our own spin on this genre and create a unique experience that will appeal to old and new fans of the genre. The depth and freedom of strategy in RTS games is unmatched and the genres premise of ruling and developing your own base of operations is one that does not get old by time. We have played many RTS games over the years and loved many of them.

On top of that RTS games have a very loyal and solid player base which makes it a great game genre for us to develop for our term project because we can further expand this project in the future and make it a commercial product for RTS fans to enjoy.

## AI in Gaming

![ai-inworld-cover](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/c385cdcc-27c2-4d49-872d-e763e448de23)

Artificial Intelligence (AI) in games refers to responsive and adaptive video game experiences. In the game development process, AI helps to make games richer, more dynamic and enjoyable. These AI-powered interactive experiences are often created through non-player characters, or NPCs (Non-Player Characters), who act intelligently or creatively as if they were being controlled by a human game player. Artificial Intelligence is the engine that determines an NPC's behaviour in the game world [[10]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references). AI offers game developers the ability to make games more engaging, more challenging and more fun.

Artificial Intelligence (AI) plays many important roles in the game world. By using AI in games, we can create smarter and more interactive games. Here are some ways to do this:

* **Enemies and Characters:** In games, enemies and game characters can be controlled by AI. This allows enemies to be more intelligent and strategic.

* **Game Balancing:** AI can adjust the difficulty level of the game so that players play without getting bored and are challenged at the same time.

* **Advice:** AI can be used to offer in-game tips or help to players.

* **Sound and Vision:** Sound and visual effects in games, features such as characters' mouth movements, can be synchronized by AI.

These help make our games more vibrant, more complex and more immersive. Game developers continue to use AI technologies as part of their games to provide better experiences for players.

### AI in RTS Games

Artificial Intelligence (AI) techniques have been successfully applied to several computer games. However, in the majority of computer games, traditional AI methods struggle to perform at a human-like level due to the unique characteristics of these games. This makes traditional search-based techniques impractical. As a result, game developers are required to invest substantial efforts in manually coding specific strategies to ensure that the AI can play the game reasonably well each time a new game is developed [[11]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

In real-time strategy (RTS) games, AI strategies are approached using a variety of techniques, including hard-coded methods, planning, machine learning, case-based reasoning, scouting, tactics, reactive control, pathfinding, and holistic approaches. We will explain each of them shortly in this section.

#### Hard-Coded Approaches

Most commonly employed in commercial RTS games, hard-coded strategies use finite state machines (FSMs) to predefine AI behaviour. However, these approaches struggle to adapt to dynamic situations and are easy to exploit.

#### Planning

Planning techniques, such as real-time case-based planning and Hierarchical Task-Network (HTN) planning, offer more adaptability in AI strategies. But, they are limited by real-time constraints and often overlook timing and scheduling problems.

#### Machine Learning

AI in RTS games leverages machine learning methods, including data mining, Hidden Markov Models (HMM), Bayesian models, and evolutionary approaches. These techniques learn from historical game replays to predict strategies and openings. Real-time constraints and large state spaces can pose challenges. This approach is not very commonly used.

#### Case-Based Reasoning

Part of machine learning, case-based reasoning relies on past cases to make strategic decisions. It is used for dynamic plan retrieval, opponent modelling, goal selection, and army composition based on opponent actions.

#### Scouting

Scouting is crucial in RTS games due to partial observability caused by the "fog of war." While most RTS games assume perfect information for AI, some research has addressed the challenges of operating under partial information.

#### Tactics

Tactical reasoning includes spatial analysis and decision-making. Spatial reasoning involves terrain analysis and walling techniques for unit movement control. Decision-making can be based on machine learning or game tree search algorithms, depending on the level of abstraction.

#### Reactive Control

Reactive control methods encompass potential fields, influence maps, reinforcement learning, and game tree search to control units, avoid obstacles, and make real-time tactical decisions.

#### Pathfinding

Pathfinding is essential for unit movement in RTS games. Commonly used algorithms like A* and map simplification help units find optimal routes in dynamic game environments.

![pathfinding](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/f5eb5c4a-302f-49a1-b0ac-c11f01da8075)

#### Holistic Approaches

Holistic approaches aim to address the entire RTS AI challenge using a unified method. However, due to the complexity of RTS games, decompositional approaches are more practical. Some efforts have been made to integrate reasoning at multiple levels of abstraction.

AI techniques in RTS games consists of a wide range of methods, each with its own strengths and weaknesses. Developers continue to explore and develop approaches to enhance AI performance and adaptability in these intricate and fast-paced game scenarios to increase the challenge and enjoyment of the games [[12]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

## Game Mechanics of Night Keepers

The game loop of Night Keepers involves collecting resources during the day and managing these resources to produce various units, construct buildings, or upgrade existing ones. At night, it consists of placing the units we've produced to engage in battles with invading enemies. The core mechanics of the game are battle mechanics, building construction, unit production, strategic positioning, and resource management.

### Battle Mechanics

Battles take place at in game night time in Night Keepers. When night comes players will be alerted of which directions the enemy armies will attack. They have to place their troops that they trained during the day in any positions on the map they desire. 

They can put archers on the walls and/or towers, put their war machines on the walls and/or inside the walls, they can choose to put their foot soldiers directly in front the enemies or behind the doors etc. They will have complete freedom to execute any strategy they want within the limitations of the game.

After they place their troops on the battlefield the enemies will start attacking from the previously designated directions. After battle starts players will not have any control over the troops. Every type of unit will have its own unique set of characteristics and priorities. Units will act according to those characteristics and the battle will play out like a simulation with players being able to fully observe the battlefield.

When all the enemies or the player is defeated the battle stage will be over and the game will continue accordingly.

### Building Construction

There are three types of buildings in the game. These are:

* **Resource Buildings:** We gather specific in-game resources from these structures. Some of these buildings can be situated atop particular resource nodes. They are upgradeable constructions. Constructing these buildings requires an expenditure of a specific amount of resources.

* **Civillian Buildings:** These buildings provide one of the primary components of human management. They enable us to increase manpower and facilitate the management of our manpower. Constructing these buildings requires a specific amount of resources.

* **Defense Buildings:** These buildings are essential for the defense of our stronghold. They serve as both military strength and defensive structures like walls, trap towers, and more. These buildings are also upgradeable structures. Constructing these buildings requires a specific amount of resources.

### Unit Production

There are three types of unit in the game. These are:

* **Villager:** Villagers are the basic type of units. You get more villagers by building more and better houses. Villagers can be transformed into other unit types.

* **Worker:** Workers are the resource gathering villagers. You can have more workers by assigning villagers to their respectful resource gathering buildings.

* **Soldier:** Soldiers are the defense units. You can have more of them by assigning villagers in the various buildings.

### Resource Management

There are six types of resources in the game. These are:

* **Population:** Population is the resource of man power. Which you can use either on workers or soldiers. It can be increased by building and uprgrading houses and it can be lost by the result of night attacks.

* **Wood:** Wood is one of the main resources of the game. Which can be used to do various buildings or upgrades. You can get wood from the forests.

* **Stone:** Stone is one of the main resources of the game. Which can be used to do various buildings or upgrades. You can get stone from rock formations on the map.

* **Iron:** Iron is one of the main resources of the game. Which can be used to do various buildings or upgrades. You can get iron from iron formations on the map.

* **Research Point:** Can be used to unlock new technologies and new upgrades. It is gathered using the respectfull resource gathering buildings.

* **Food:** Food is one of the main resources of the game. Which can be aquired from food resources on the map. It can be used for increasing population etc.

## Physics

![maxresdefault](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/assets/86933017/0f795700-cc3a-4567-ab48-763e2fff7684)

Computer animation physics or game physics refer to the principles of physics applied within a simulation or video game, as well as the programming logic used to execute these principles. Game physics can vary in how closely they resemble real-world physics. In some cases, game physics aim to replicate real-world physics as accurately as possible to create a realistic experience for players or observers.

Simulation physics consists of several components, including the physics engine, which is responsible for simulating Newtonian physics in the game's environment. Additionally, collision detection is employed to solve the challenge of determining when two or more physical objects in the game's environment intersect with one another [[13]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Ragdoll Physics

This is a technique used for procedural animation and simulation to depict a character's movement when they are killed. It involves representing the character's body as a set of rigid bones connected by joints. The simulation mimics how the body collapses when the character dies. To achieve more advanced and realistic physics in creature movement and collision interactions, it demands higher computational resources and a more precise simulation of solids, liquids, and hydrodynamics. The articulated systems that are modeled can then replicate the effects of a skeleton, muscles, tendons, and other physiological components [[14]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Collision Detection

Collision detection is the process of identifying when two or more objects intersect with each other. It is a fundamental problem in computational geometry and finds practical applications in various computing domains, particularly in computer graphics, computer games, computer simulations, robotics, and computational physics [[15]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

### Projectile Motion

Projectile motion is the type of motion observed when an object or particle, known as a projectile, is launched in a gravitational field, such as from the Earth's surface. It follows a curved trajectory influenced solely by gravity [[16]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references). 

### Particle systems

A particle system is a method in game physics, motion graphics, and computer graphics where numerous small sprites, 3D models, or graphic objects are employed to replicate complex and difficult-to-render phenomena. These phenomena often involve chaos, natural occurrences, or processes resulting from chemical reactions [[17]](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Night-Keepers/wiki/Literature-Review-(LR)#references).

## GUI

The GUI (Graphical User Interface) is a critical aspect of our game, and it should prioritize simplicity and user-friendliness. We want to ensure that even someone who is playing the game for the first time can easily and intuitively navigate through it.

To achieve this, we plan to implement various UI styles tailored to different in-game scenes. For instance, we will have distinct UI designs for the main menu, research tree, options menu, HUD, and the building interface.

In the HUD (Heads-Up Display), we will prominently feature essential elements such as resources, allowing players to quickly assess their in-game assets. Additionally, we will include a sun element to indicate the time of day. This time indicator will provide players with valuable information about the in-game time and help them make strategic decisions.

In summary, our goal is to create a GUI that not only complements the gameplay but also enhances the overall gaming experience by making it accessible and user-friendly for both new and experienced players.

## Differences from other RTS games

One key differentiator that sets our game apart from others is the emphasis on time management and resource gathering, which plays a crucial role in ensuring the player's survival. In our game, time is not just a concept but a tangible resource that players must use as efficiently as possible. The day-and-night cycle is not just for aesthetics; it is a fundamental element of gameplay. The core challenge in our game lies in the necessity to gather essential resources during the daylight hours to prepare for the inevitable nightfall. As the sun sets, a formidable and relentless enemy emerges, and being unprepared when darkness descends can be fatal. This unique dynamic forces players to strategize, plan, and make the most of their time during the day to secure the resources they need for a successful defense at night. Another key differentiator that sets our game apart from others is the emphasis on population management. It makes our game stand out from other games because the player has to protect every citizen of the city that the player built so that they won't lose them forever. The player also needs to decide how to distribute the current population to various jobs to get the most efficient outcome. 

## Conclusion

In conclusion, Night Keepers makes a distinctive contribution to the real-time strategy (RTS) game genre. The day and night cycle serves as a pivotal element, requiring players to strategically manage daytime resources and safeguard their fortresses during the night. Population management adds depth to gameplay as players must protect and efficiently allocate their citizens to various tasks.

Night Keepers stands out with its features that distinguish it from traditional RTS games. Emphasizing time and population management, the game aims to provide an engaging and challenging gaming experience for both new and experienced players. With these attributes, Night Keepers reflects that strategic planning, adaptation, and base management remain timeless and enduring components of the genre, capturing the essence of RTS games.

## References

[1] https://gamerhub.co.uk/gaming-industry-dominates-as-the-highest-grossing-entertainment-industry/#:~:text=To%20put%20that%20in%20perspective,much%20as%20the%20movie%20industry

[2] https://waywardstrategy.com/2015/09/25/what-is-an-rts-game/

[3] https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4634237

[4] https://www.arm.com/glossary/gaming-engines

[5] https://en.wikipedia.org/wiki/Game_engine

[6] https://en.wikipedia.org/wiki/Real-time_strategy

[7] https://en.wikipedia.org/wiki/Strategy_video_game

[8] https://en.wikipedia.org/wiki/List_of_best-selling_PC_games

[9] https://ftw.usatoday.com/lists/best-rts-games

[10] https://www.arm.com/glossary/ai-in-gaming

[11] https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=03958c182d1203356726fc60c6804be27ea7ed3d

[12] https://www.cs.mun.ca/~dchurchill/pdf/ecgg15_chapter-rts_ai.pdf

[13] https://en.wikipedia.org/wiki/Game_physics

[14] https://en.wikipedia.org/wiki/Ragdoll_physics

[15] https://en.wikipedia.org/wiki/Collision_detection

[16] https://en.wikipedia.org/wiki/Projectile_motion

[17] https://en.wikipedia.org/wiki/Particle_system