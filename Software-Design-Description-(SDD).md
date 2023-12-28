# Software Design Description (SDD)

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

Welcome to Night Keepers, a groundbreaking Real-Time Strategy (RTS) game that elevates the gaming experience through a dynamic blend of resource management, strategic decision-making, and a captivating day-and-night cycle. In this single-player journey against a sophisticated AI adversary, players immerse themselves in the challenge of fortifying their village during the day and fending off night raids. Night Keepers introduces an innovative fusion of traditional RTS mechanics with population management intricacies, incorporating Unity's AI library for opponent behavior and procedural algorithms for map creation. Designed to be accessible yet challenging, Night Keepers caters to both RTS veterans and newcomers, offering a fresh and engaging gameplay adventure.

## Purpose of This Document

In this project, we serves as a comprehensive guide, detailing the intricate architecture, design principles, and strategic engineering choices employed in the game's development. Targeted at both developers and stakeholders, it aims to offer a nuanced understanding of the project's structure, cultivating collaboration and serving as a reliable reference for future modifications and expansions. Beyond its role in the development phase, this document establishes a foundation for ongoing maintenance and evolution, ensuring Night Keepers' consistency and scalability in the dynamic realm of real-time strategy gaming.    

## Scope of the Project

This document outlines the scope and parameters guiding the design of Night Keepers, a Real-Time Strategy (RTS) game. It delves into the architectural considerations, engineering methodologies, and strategic elements employed in the game's development. The scope encompasses the utilization of Unity's artificial intelligence library and procedural algorithms for opponent behavior, as well as procedural map generation for heightened replayability. Night Keepers is a single-player experience pitting users against an AI adversary, set within a 3D virtual plane with multiple resource regions and stronghold locations. The game revolves around survival during a dynamic day-and-night cycle, demanding strategic resource management and population protection. The document provides insights into the integration of various engineering disciplines to address these challenges.  

Furthermore, the scope extends to user-oriented design principles, ensuring an accessible yet challenging gameplay experience for both RTS enthusiasts and newcomers. It highlights the importance of Unity's AI library in crafting the opponent's behavior and emphasizes procedural algorithms for map creation. In essence, this document serves as a guide for developers and stakeholders, elucidating the design decisions and strategies essential for the creation of Night Keepers, a game that promises a distinctive and engaging RTS experience.   

## Glossary 

| Term | Definiton |
| --- | --- |
| Player | The person who plays the game. |
| Unity | A cross-platform game engine developed by Unity Technologies. |
| Singleplayer  | A game mode in which only one player plays the game. |
| Artificial Intelligence (AI) | The ability of a computer to perform tasks often associated with intelligent beings. |
|C# | It is a widely used programming language for website applications, desktop applications, and game creation in general. |
| Game Engine | Software framework designed for the development of video games. |

## Overview of the Document

#### **Title I: Document Information**

1. **Glossary:**
Definitions of key terms and concepts used throughout the document.

#### **Title II: Introduction to the System**

1. **Technologies Used:**
Key functions and properties of the Night Keepers system.

1. **Activity Diagram:**
Description of the different types of users and their characteristics.

1. **Class Diagram:**
High-level requirements for creating the Night Keepers system. 

1. **Sequence Diagram:**
High-level requirements for creating the Night Keepers system. 
  
1. **Home Page:**
High-level requirements for creating the Night Keepers system.

1. **Main Menu:**
High-level requirements for creating the Night Keepers system.   

1. **Load Game Page:**
High-level requirements for creating the Night Keepers system.   

1. **Settings Page:**
High-level requirements for creating the Night Keepers system.   
   
## Motivation

Night Keepers is fueled by our team seeking to redefine real-time strategy (RTS) gaming. Driven by a collective interest in strategic gameplay, our aim to break traditional boundaries and deliver a captivating experience. Motivated by the synergy of game design, artificial intelligence, and procedural algorithms, our team chose Unity for its familiarity. Night Keepers, driven by a commitment to excellence, stands out in the RTS genre, offering a fresh experience for both seasoned and new players.   

# System Design

## Architectural Design

### Technologies Used

### Activity Diagram

![Activity](https://cdn.discordapp.com/attachments/1189614821990207708/1189624352212271184/ActivityDiagram.png?ex=659ed703&is=658c6203&hm=70f258f45dda04a27f200c91cdfd20ffc02710f03b05c3f5065caf097b404f3b&)

### Class Diagram

![Class](https://cdn.discordapp.com/attachments/1189614821990207708/1189642304395423825/Blank_diagram_2.png?ex=659ee7bb&is=658c72bb&hm=21fa083e11e1873af12ddc5237dbcd0a631a1467ff2a2c652ec0e899e0627145&)

### Sequence Diagram

![Sequence](https://cdn.discordapp.com/attachments/1189614821990207708/1189634362233327677/Blank_diagram_1.png?ex=659ee056&is=658c6b56&hm=159b11f711868b982ab1976254e2103a84efd89045c3546bf8f25ed2424e7f12&)

## User Interface Design

### Home Page

### Main Menu

![MainMenu](https://cdn.discordapp.com/attachments/1189614821990207708/1189624455664783492/image.png?ex=659ed71c&is=658c621c&hm=a7b4b2d521c28dd135d14a6515de0ca591fe3955fc717bd7bef74c6ac458f2cf&)

### Load Game Page

![LoadGame](https://cdn.discordapp.com/attachments/1189614821990207708/1189635565679804506/image.png?ex=659ee175&is=658c6c75&hm=74bfdd54387bf51f50aca09ef35d4ec2cb0448f21b3f76bb5644e90c144a3973&)

### Settings Page

![Settings](https://cdn.discordapp.com/attachments/1189614821990207708/1189631857738919946/image.png?ex=659ede01&is=658c6901&hm=046983f6295ae3d2c18db1776d5adb73cdef72336f9eb395a973cdf2dc3cc28e&)
                    