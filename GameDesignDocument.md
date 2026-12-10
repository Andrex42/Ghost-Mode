# GHOST MODE — Game Design Document

**Version:** 0.19
**Repository:** https://github.com/AlbertoRot/Ghost-Mode

## Contents
1. [Overview](#1-overview)
2. [Vision Statement](#2-vision-statement)
3. [Gameplay](#3-gameplay)
4. [Characters](#4-characters)
5. [Story and Background](#5-story-and-background)
6. [Level Design](#6-level-design)
7. [Technical Specification](#7-technical-specification)
8. [Media List](#8-media-list)
9. [Design Decisions — Questions from the Team Call](#9-design-decisions--questions-from-the-team-call)
10. [Team](#10-team)
11. [Deadlines and Tasks](#11-deadlines-and-tasks)
12. [Changelog](#12-changelog)

---

## 1. Overview
*Owner: andrea.sicignano*

GHOST MODE is a first-person 3D puzzle-adventure game with light platforming elements, set in a mysterious city during the night, in a futuristic period between 2040 and 2100. The player takes the role of a young photographer searching for a missing childhood friend. During the investigation, the protagonist discovers a mysterious camera capable of revealing different versions of the same environment through three overlapping realities: Street, Memory, and Glitch.

Street represents the default reality, resembling a contemporary urban environment. Memory reveals how locations appeared in the past, while Glitch presents a technologically altered version of the city, characterized by futuristic structures and digital distortions.

By switching between these realities and using the camera's unique abilities, the player must explore different locations, solve environmental puzzles, and uncover clues connected to the disappearance.

The game is designed as a short, single-player experience focused on exploration, observation, logical reasoning, and environmental storytelling, without combat.

## 2. Vision Statement
*Owner: andrea.sicignano*

The vision of GHOST MODE is to create an atmospheric puzzle experience in which changing the way players perceive the environment allows them to change the environment itself.

The central idea is to transform photography into an interactive tool rather than a simple means of observation. Through the camera, players can reveal hidden elements, manipulate objects, and temporarily combine structures belonging to different realities to overcome environmental obstacles.

The game encourages curiosity, experimentation, and logical thinking. Instead of providing explicit solutions, environmental clues guide players toward understanding the relationships between the three realities and discovering new ways to interact with them.

The different visual identities of Street, Memory, and Glitch contribute to a mysterious atmosphere, while the progressive introduction of new mechanics creates increasingly complex puzzle-solving opportunities.

The intended experience combines the satisfaction of discovering creative solutions with the curiosity of uncovering a mystery, connecting gameplay and narrative through exploration and photography.

## 3. Gameplay
*Owner: andrea.sicignano*

GHOST MODE is played from a first-person perspective and combines environmental puzzle-solving, exploration, and light platforming.

The player moves through a series of urban environments, interacting with objects, investigating clues, and using a camera to access different versions of reality. Progression is based on understanding the properties of each reality and combining the available mechanics to overcome obstacles.

### 3.1 Movement and Exploration
The player can move freely through the environment, look around, jump over small obstacles, and interact with objects.

Platforming is intentionally limited and serves mainly to complement environmental puzzles. Certain sections require the player to reach elevated areas, cross gaps, or navigate temporary structures created through the camera's abilities.

Exploration plays an important role in the gameplay. Players are encouraged to carefully observe their surroundings, identify unusual elements, and recognize environmental clues that suggest when a different reality might be useful.

### 3.2 Camera and Reality Switching
The camera is the main gameplay tool and allows the player to interact with three different realities.

Street is the default perspective, representing the environment as it normally appears. The player can raise the camera to access the alternative filters, Memory and Glitch.

Memory reveals a past version of the environment, showing objects, structures, and information that may no longer exist in Street. It is particularly useful for discovering hidden clues and recovering elements that have been damaged or removed over time.

Glitch reveals a technologically altered version of the environment, containing futuristic structures, digital distortions, and objects that can be manipulated through the camera.

The player can explore the environment while using the alternative filters, allowing reality switching to become an integral part of navigation and puzzle-solving rather than a purely visual effect.

### 3.3 Snapshot Mechanic
The Snapshot mechanic is the central interaction system of GHOST MODE.

While using Memory or Glitch, the player can take photographs to temporarily materialize objects from the selected reality in Street. These objects become physical and can interact with the surrounding environment, allowing the player to create alternative paths or overcome obstacles.

Objects that can be captured are visually distinguished through highlights around their outlines, helping the player recognize which elements can be affected by the mechanic.

An object does not need to be completely visible within the camera frame to be captured. Even if only part of it is visible, taking a Snapshot can materialize the entire object in other realities.

The materialized objects remain physical for a limited amount of time before disappearing. This introduces a timing component, requiring players to plan their actions and use temporary structures before they vanish.

Multiple objects can be captured in a single Snapshot, and objects originating from different realities can coexist through the combination of multiple Snapshots.

This allows players to experiment with interactions between elements that would normally exist in separate versions of the environment.

### 3.4 Zoom and Object Manipulation
The camera includes a zoom system with predefined levels, allowing the player to inspect distant elements and modify the framing of the environment.

In the Glitch reality, zoom also functions as an object manipulation mechanic. By changing the apparent size of certain objects through the camera, the player can influence their physical dimensions when they are materialized through a Snapshot.

This allows objects to be enlarged or reduced in size and creates additional possibilities for solving environmental puzzles.

The mechanic encourages players to experiment with perspective, framing, and object dimensions, adding another layer of complexity to the interactions between different realities.

### 3.5 Environmental Puzzles
Puzzle-solving represents the main gameplay activity and relies on understanding the relationships between Street, Memory, and Glitch.

Each environment presents obstacles that require the player to observe the surroundings, identify useful elements, and determine how the available mechanics can be combined.

Some puzzles are based on discovering information hidden in alternative realities, while others require materializing temporary structures, manipulating object dimensions, or combining elements from different filters.

The environment provides visual and contextual clues that suggest possible interactions without explicitly revealing the solution.

As the game progresses, puzzles gradually introduce more complex combinations of previously learned mechanics. Players must move from using individual filters and simple Snapshots to planning sequences of actions involving multiple realities, temporary structures, and object manipulation.

The objective is to create puzzles that feel consistent with the game's rules, rewarding observation, experimentation, and logical reasoning.

### 3.6 Interaction and Inventory
During exploration, the player can interact with environmental objects and collect items that may be useful for solving puzzles or understanding the story.

Collected objects are stored in an inventory represented as a backpack, allowing the player to access them when necessary.

Photographs and discovered clues can also be reviewed through a dedicated section of the game menu, helping the player connect information found in different environments.

The inventory complements the camera mechanics by introducing interactions that require combining collected items with environmental elements.

### 3.7 Game Progression
The game is structured around four levels, each introducing new gameplay situations and progressively developing the player's understanding of the camera mechanics.

The initial sections focus on basic movement, environmental interaction, and the introduction of Memory. As the player advances, Glitch and its object manipulation abilities are introduced, expanding the possibilities for solving puzzles.

Later sections require players to combine mechanics learned in previous areas, making use of multiple filters, Snapshots, and environmental interactions within the same challenge.

Progression is also connected to the investigation. Throughout the game, the player collects fragments of a photograph that provide information about the mystery and clues pointing toward the next destination. These clues must be interpreted through the camera's filters, connecting narrative progression directly to the main gameplay mechanics.

Each level introduces new challenges while building on previously established rules, allowing the difficulty to increase gradually without overwhelming the player.

Progress is saved automatically at the end of each level, allowing players to resume the game from the most recently completed section.

### 3.8 Core Gameplay Loop
The core gameplay loop revolves around exploration, observation, and experimentation with the different realities.

The player explores an environment until encountering an obstacle or identifying a point of interest. By observing the surroundings and switching between camera filters, they can discover hidden information, objects, or alternative paths.

Once the necessary elements have been identified, the player uses the available mechanics to interact with them. This may involve collecting an item, taking a Snapshot, manipulating an object's size, or combining structures from different realities.

Successfully solving a puzzle allows the player to access new areas, discover additional clues, and continue progressing through the game.

As the game advances, the same fundamental loop becomes increasingly complex, requiring players to combine multiple mechanics and apply previously acquired knowledge in new situations.

## 4. Characters
*Owner: lihao.shu*

### 4.1 Luca Ferri — The Photographer
Luca Ferri is the 28-year-old protagonist of GHOST MODE, a freelance night photographer specializing in urban architecture and abandoned locations. He has developed a strong passion for capturing the hidden details of the city, particularly during nighttime.

Luca is a reserved and rational person, characterized by a strong sense of observation and attention to detail. He prefers to carefully analyze situations rather than act impulsively and tends to avoid direct confrontation. His experience in urban photography, photographic composition, and traditional film development makes him particularly skilled at noticing unusual elements and interpreting visual clues.

He usually carries a backpack containing his camera, spare batteries, a flashlight, old photographs, and a few basic tools that support his work and exploration.

His close childhood friendship with Dani plays an important role in the story. Although their lives have gradually taken different directions, they still share a strong connection through photography and memories of their past.

To preserve immersion in the first-person experience, Luca's name is rarely mentioned directly. Instead, his personality, background, and relationship with Dani are gradually revealed through environmental details, audio recordings, and notes left throughout the game.

### 4.2 Daniela "Dani" Moretti — The Missing Friend
Daniela "Dani" Moretti is a 27-year-old audio documentarian and producer of the radio program Urban Archives at Radio Faro 98.4. Her work focuses on preserving the history of the city through audio recordings, interviews, and archival photographs, with particular attention to buildings and neighborhoods that are gradually disappearing.

Dani is an observant, cautious, and determined person, with a strong interest in urban history, digital archiving, and image restoration. She prefers physical photographs, audio tapes, and handwritten notes over digital storage, believing that tangible records are a more reliable way to preserve memories and information.

Alongside her professional work, Dani has been privately investigating unusual and recurring anomalies found in the city's photographic archives. Her curiosity and determination lead her to explore the connections between these mysterious images and the history of the city.

Luca and Dani grew up together, living just a few houses apart in the same neighborhood. As children, they loved taking photographs of all kinds of things. While Luca was more interested in nature and the details of the landscape, Dani focused on people and the stories behind them. Their favorite place to take pictures was the Arcade, where the lights, colors, and crowds of people made their photographs feel almost alive.

They learned to develop film in a makeshift darkroom at Dani's house, where they spent most of their days when they weren't at the Arcade.

They spent so much time together that people often mistook them for siblings. As children, they shared everything, even creating a secret language that allowed them to communicate without anyone else understanding what they were saying.

As they grew older, Luca became a freelance night photographer specializing in urban environments, while Dani began working at a radio station. Both continued documenting the city, each from a different perspective. Although life and professional responsibilities gradually led them down separate paths, the bond between them remained unbreakable.

## 5. Story and Background
*Owner: lihao.shu*

### 5.1 The Beginning of the Investigation
While working on the historical archives of Radio Faro 98.4, Dani Moretti discovered something unusual in several photographs of the city. Some images contained objects and structures that should not have existed at the time they were taken.

An old photograph of a metro station, for example, showed an electronic display that had not yet been built, while a more recent picture revealed a staircase that had been demolished years earlier. Similar anomalies appeared in photographs of the Arcade district, where digital distortions resembled those found in the city's modern network. The same interference could even be detected in audio recordings from different periods.

At first, Dani believed these inconsistencies were caused by scanning errors or corrupted archival files. However, as she continued her research, she noticed that the anomalies appeared only in specific locations. More importantly, timestamps found in photographs, radio broadcasts, and digital systems seemed to correspond with one another, despite belonging to different periods.

These discoveries led Dani to suspect that the anomalies were not isolated incidents, but rather evidence of different temporal states somehow overlapping within the city.

To investigate further, she obtained an experimental camera originally designed for urban archive reconstruction. Unlike a conventional camera, this device could reveal residual visual information associated with different states of the same environment.

Through the Memory filter, the camera could reveal how a location appeared in the past, while Glitch exposed altered or hidden states generated by the city's digital systems. The Snapshot function made it possible to temporarily materialize elements from these alternative realities, allowing them to coexist with the surrounding environment.

As Dani continued experimenting with the device, she began to suspect that the anomalies were connected to an old transmission system associated with Radio Faro, which appeared to synchronize information belonging to different periods of the city's history.

### 5.2 Events Before Dani's Disappearance
As her investigation progressed, Dani became increasingly concerned about the security of the information she had collected. She discovered that the city's archival network could potentially delete or corrupt files containing evidence of the anomalies, making it impossible to safely preserve or distribute her findings through conventional digital systems.

To protect her research, she decided to continue her investigation away from the city's network. She returned to her childhood home, where she established a small offline laboratory to examine photographs, recordings, and other evidence without risking interference or data corruption.

During her investigation, she also revisited the Arcade, a place she and Luca had frequently visited as children. There, she confirmed that the location was one of the first areas where Memory and Glitch appeared to overlap.

As Dani uncovered more connections between the anomalies and the city's digital infrastructure, she became increasingly cautious about whom she could trust. Eventually, she decided to leave her findings in the hands of Luca, knowing that their shared history and understanding of photography would allow him to interpret the clues she had prepared.

On the night of her disappearance, Dani hid the experimental camera inside a locker at the Via dei Fari metro station before heading toward the Radio Faro studios, where she intended to preserve or reveal the evidence she had gathered.

Before leaving, she scheduled an automatic message to be sent to Luca at 3:12 AM:

> "If you're reading this, it means I haven't come back. Go to the Via dei Fari metro station and look for locker 312. The combination is the date we developed our first photograph together."

This message marks the beginning of Luca's investigation, leading him to the metro station in search of the camera and the clues left behind by his childhood friend.

### 5.3 Why Dani Chose Luca
Dani knew that the information she had discovered could not be safely shared through ordinary digital channels. The anomalies appeared to interfere with photographs and audio recordings transmitted over the city's network, and she was uncertain which of her colleagues could be trusted.

For this reason, she decided to leave her research in the hands of someone who could understand it without relying on digital communication: Luca.

Their shared childhood and passion for photography made Luca particularly suited to interpreting the clues she had prepared. Having spent years taking and developing photographs together, the two had developed a secret visual language based on composition, framing, exposure, and personal references that only they could recognize.

Dani believed that Luca would be able to interpret these hidden messages and follow the trail without drawing unnecessary attention to her discoveries.

To guide him, she prepared a photo, which she divided into four separate fragments. Each fragment contains visual information connected to her investigation and acts as a clue pointing toward the next location.

By examining these fragments through the camera's different filters, Luca can gradually uncover the information Dani left behind and continue following her investigation.

The photographs therefore serve both as narrative elements and as a connection between the different locations explored throughout the game, leading Luca closer to understanding the mysterious anomalies and the truth behind Dani's disappearance.

## 6. Level Design
*Owner: Chiara Tomasello*

### 6.1 Game Structure and Flow
GHOST MODE follows a linear level structure with free exploration within each area. The game world is divided into four major geographical areas, each representing a different location within the city.

These areas are unlocked in a strictly sequential order. The player cannot access a new area until the narrative objectives of the current one have been completed. Similarly, once an area has been completed and the player has moved forward, it is no longer possible to return to previously visited locations.

However, within each area, the player is free to explore the environment and approach certain points of interest in different orders. They can choose which paths to follow, search for hidden clues, and investigate their surroundings at their own pace.

This freedom is limited by natural and artificial obstacles that prevent access to certain parts of the environment. To overcome these barriers and unlock new paths, the player must discover and solve environmental puzzles distributed throughout the area.

This structure combines a linear narrative progression with a degree of freedom in exploration, encouraging players to investigate each location while maintaining a clear overall direction.

### 6.2 Level Roadmap
The game is divided into four main levels, each introducing new gameplay mechanics and contributing to the progression of the story.

| Level | Location | Main Gameplay Focus |
| --- | --- | --- |
| 1 | Metro Station | Introduction to movement, camera interactions, and the Memory filter |
| 2 | Childhood House | Further use of Memory and introduction to the Glitch filter |
| 3 | Arcade | Introduction to puzzles requiring the combination of Memory and Glitch |
| 4 | Radio Station | Advanced puzzles involving the intensive use and combination of all previously introduced mechanics |

The locations of the final two levels may be slightly adjusted during development to ensure consistency with the narrative.

### 6.3 Pacing and Learning Curve
The game follows an incremental learning structure based on the sequence Introduction → Practice → Validation → Combination.

Each level is designed to give players enough time to understand and become familiar with newly introduced mechanics before requiring them to use those abilities in more complex situations.

The first level introduces the Memory filter and its basic interactions, allowing players to understand how the camera can reveal and materialize elements from the past.

The second level expands on these mechanics while introducing Glitch, giving players the opportunity to experiment with a new way of interacting with the environment.

In the third level, players begin combining the two filters, solving puzzles that require a deeper understanding of how different realities interact.

Finally, the fourth level brings together all the previously introduced mechanics, challenging players with more complex puzzles that require observation, planning, and the coordinated use of different camera abilities.

This progression aims to gradually increase the difficulty while ensuring that players always have the necessary knowledge to approach new challenges.

### 6.4 Detailed Level Structure

#### 6.4.1 Level 1 — Metro Station
The first level takes place in a metro station and focuses on introducing the basic movement mechanics, environmental interaction, and the Memory filter.

The level is divided into three main phases.

**Phase 1 — The Locker**

The game begins with the protagonist inside a metro train. Through a short voice-over, the player is introduced to the beginning of the story: Luca has received a mysterious message from his childhood friend Dani, containing instructions to find a specific locker inside the station.

The player must navigate through the metro station and reach the locker room. This initial section serves as a movement tutorial, allowing the player to become familiar with exploration and basic environmental interactions.

Once the correct locker has been located and opened, Luca discovers an unusual camera. Shortly afterward, he loses consciousness.

**Phase 2 — The Camera**

Luca wakes up near the lockers, only to discover that he is now trapped.

After examining the camera and reading a message left by Dani, the player begins to understand the device's unusual capabilities.

To escape the room, the player must learn how to use the camera and its Memory filter, introducing the first environmental puzzles based on reality switching and the Snapshot mechanic.

This section acts as the main tutorial for the camera, gradually teaching the player how to identify objects belonging to alternative realities and use them to overcome obstacles.

**Phase 3 — Leaving the Metro**

After escaping the locker room, the player must find a way out of the metro station.

The environment presents additional obstacles that require the use of the camera and the mechanics introduced in the previous phase.

The level concludes when the player successfully uses the camera to overcome the final obstacle and open the station's exit gate, allowing progression to the next location.

#### 6.4.2 Level 2 — Childhood House
The second level takes place inside Dani's childhood home. Its main purpose is to expand the player's understanding of the Memory filter while introducing Glitch.

The level is divided into two main phases.

**Phase 1 — Memories**

Luca explores Dani's childhood home, searching for clues that might help him understand where she has gone.

The environment contains several puzzles that can be solved using Memory. By switching between realities, the player can reveal objects, recover information, and access areas that would otherwise remain inaccessible.

This section reinforces the mechanics learned during the first level while encouraging players to observe the environment more carefully.

**Phase 2 — The Secret Room**

As the exploration continues, Luca discovers a hidden room that appears noticeably different from the rest of the house.

Inside, the player finds evidence of Dani's secret activities and begins to uncover information about her investigation.

The player also discovers a fragment of a photograph containing a hidden clue. By using the newly introduced Glitch filter, the player can reveal information concealed within the image.

This discovery provides the information necessary to continue the investigation and reach the next location.

#### 6.4.3 Level 3 — Arcade
The third level takes place in an abandoned arcade and focuses on the use of Glitch and the combination of the two alternative reality filters.

Unlike the earlier levels, where the mechanics are introduced and practiced individually, this area encourages players to experiment with interactions between Memory and Glitch.
The puzzles gradually become more complex, requiring the player to combine Snapshots, manipulate objects, and identify relationships between the different versions of the environment.

**Phase 1 — The Arcade**
Luca enters the abandoned arcade and finds several broken or inaccessible arcade cabinets. To progress, the player must use the camera's filters to restore and play these cabinets across different realities, earning prize tickets upon completion. This section introduces the initial interactions between the Memory and Glitch filters.The player must apply the mechanics learned in the previous levels to solve environmental puzzles involving objects and structures belonging to different realities.

**Phase 2 — The Prize Counter**
Once enough tickets have been collected, the player can unlock the prize display case. Inside, Luca discovers a clue left by Dani regarding the next step of her investigation, along with a key that grants access to the arcade's storage room.

**Phase 3 — The Storage Room**
Using the key, Luca enters the storage room to search for Dani's final clue. This area significantly expands the Glitch mechanic and requires the player to actively combine Memory, Glitch, and Snapshots to manipulate objects and solve multi-step environmental puzzles. Finding the final clue reveals the next destination, allowing progression to the final level.

#### 6.4.4 Level 4 — Radio Station
The final level takes place inside a radio station and represents the culmination of the game's mechanical progression.

At this stage, the player is expected to have a complete understanding of the camera's abilities and the interactions between the three realities.

The puzzles require the combined and intensive use of Memory, Glitch, Snapshots, and object manipulation, challenging players to apply everything they have learned throughout the game.

The environment is designed to test the player's ability to observe, plan sequences of actions, and combine multiple mechanics to overcome increasingly complex obstacles.

The detailed structure of the final puzzles and their connection to the narrative conclusion will be developed in a later stage.

## 7. Technical Specification
*Owners: alberto.rotolo and matteo4.negro (Developers) — First version: 2026-10-30*

### 7.1 Engine and Platforms
GHOST MODE is developed using Unity 6000.6.2f1, with all team members required to use the same version to ensure project compatibility. The game uses the Universal Render Pipeline (URP) for rendering and Unity's Input System for handling player controls.

The primary target platform is WebGL, with the game published on itch.io. A Windows build is also provided. Both versions target a resolution of 1920×1080.

The game is primarily designed for keyboard and mouse controls, with additional support for gamepads.

### 7.2 Architecture
The project follows a modular architecture designed to support independent level development and simplify collaboration between team members.

Each level is implemented as a separate Unity scene. A persistent systems prefab, containing the player, camera, user interface, audio, and post-processing systems, is instantiated at startup. This allows each level to be opened, tested, and played independently.

To reduce dependencies between systems, communication is handled through event channels rather than direct references. Events such as reality switching, Snapshot activation, item collection, and level completion allow different components to communicate without being tightly coupled.

Game data, including level configurations, Snapshot rules, narrative texts, items, and clues, is stored using ScriptableObject assets. This allows designers to modify gameplay parameters directly through the Unity Inspector without changing the underlying code.

The overall game flow, including menus, gameplay, and level completion, is managed through a state machine. Player progress is saved in JSON format at the end of each level.

The architecture incorporates the design patterns required by the course: Observer / Publisher–Subscriber for event communication, ScriptableObjects for data management and shared variables, Object Pooling for the photo strip, Coroutines for timed operations such as Snapshot duration, transitions, and narration, and a State Machine for managing the game flow.

The code follows Unity's C# coding conventions to maintain consistency, readability, and maintainability throughout development.

### 7.3 Key Technical Systems
The main technical systems are designed to support the core gameplay mechanics and narrative progression.

Reality and Snapshot System: Manages the three reality filters (Street, Memory, and Glitch), object highlighting, Snapshot interactions, camera zoom, and the resizing of objects within Glitch.

Player Controller: Handles first-person movement, camera orientation, jumping, and interactions with environmental objects.

Inventory and Journal: Manages collected items, narrative clues, and photograph fragments, allowing players to access and review information throughout the game.

Narration System: Handles narrator dialogue, Dani's recorded messages, and their presentation through subtitles.

Save System: Stores player progress automatically at the end of each level, allowing the game to resume from the most recently completed section.

Testing System: Includes automated tests designed to verify that each level can be loaded and played correctly.

### 7.4 Production
The project follows a structured production workflow to ensure consistency between design, implementation, and testing.

Assets use standard formats such as FBX for 3D models, PNG for textures and images, and WAV/OGG for audio. The project follows a consistent scale of 1 Unity unit = 1 metre.

All external assets are documented in the References/ directory, including their sources and licences.

Level development begins with paper-based layouts, followed by greyboxing to establish the environment's structure and test the gameplay. Each level is then playtested before visual assets and environmental details are added.

Changes are validated through automated tests before being merged into the main project.

The performance target is 60 FPS in a web browser on a mid-range laptop, with a total download size below 100 MB.

### 7.5 Main Technical Risks
The development process presents several technical challenges that must be considered throughout production.

Integration of 3D Models: The reality-switching and Snapshot systems must be tested and adapted to work correctly with actual 3D models before final visual assets are imported.

Browser Performance: Since WebGL is the primary target platform, performance must be monitored at every development milestone to ensure that rendering, post-processing, and gameplay systems remain within the established performance budget.

Scene Conflicts: To prevent conflicts when multiple team members work on the same project, only one developer should modify a specific scene at a time. Parallel development should be handled through prefabs and independent components whenever possible.

### 7.6 What Is Built (as of 2026-11-29)
*Owner: alberto.rotolo*

This section records what the game does now, so that the design above and the build stay in step. The commits are listed in section 12.

**How levels are made.** A level is the team's hand-made map scene plus a gameplay scene (start point, doors, zones, scripted sequences). A Persistent scene holds the game systems and loads both. The team's map files are never changed: the game works on copies or adds objects on top of them. Level 1 uses Andrea's Subway map, level 3 uses the team's destroyed arcade map. Levels 2 and 4 are still the drafts made to test the mechanics.

**Controls.**

| Key | Action |
| --- | --- |
| WASD / arrows, mouse | Move and look; Shift runs; Space jumps (small jumps, with a short grace time at edges) |
| Right mouse / Q | Raise the camera to the eye |
| 1 / 2 / 3 | Filter Street, Memory, Glitch |
| Left mouse / F | Snapshot |
| Mouse wheel / Z, X | Zoom in fixed steps |
| + / - | In Glitch, make the framed object bigger or smaller |
| E | Use, take, read |
| I / B | Backpack |
| J / Tab | Notes (the journal, as a window over the game) |
| R | Back to the last checkpoint; leaves an arcade game |
| N | Next text: the line or hint already read goes away at once |
| Enter | Skip a whole scene |
| M | Mute |
| Esc | Pause |

**Interface.** The first goal of a level appears large in the middle of the screen, then moves to the top left. Later goals pulse in the corner. Story lines and hints share one column, so they never overlap. Short tutorial cards appear when a key is needed for the first time, and the key pulses on screen. A level can start with some keys locked; each one unlocks when its moment comes, and locked keys are greyed out.

**Level 1 — Metro Station.**
- Luca starts sitting in the train and gets up. Only moving works at first.
- Dani's message unlocks the backpack. It holds only the first photograph: the team picture, with "14.06" written in pencil on the back. The train doors stay shut until the back has been read; then the other keys unlock.
- Locker 312 has a steel number plate, Dani's sticker and a combination padlock (1406). Inside, Dani's note must be taken before the camera.
- Luca faints after taking the camera, with an animation, and wakes up on the same spot. The double door is now shut. In Memory it is open, and a snapshot makes it real for 7 seconds.
- The turnstiles disappear with a Memory snapshot.
- Escalators carry the player. The train and its passengers are gone after the faint.

**Level 3 — Arcade.**
- Goals, in order: open the prize case, win 500 tickets at the arcade machines, redeem them, open Dani's box in the storage room, leave through the back door.
- The prize case is locked. Behind the glass is a box marked "RESERVED: LUCA — 500".
- A Memory snapshot powers a dead machine for 7 seconds. Through Glitch, a snapshot of the screen takes the player inside its game. There are two games, 250 tickets each:
  - Pixel Cavern: a platform game with an 8-bit Luca, where the camera cannot be used.
  - Ghost Maze: the ghosts are frozen with a Glitch snapshot.
- A ticket counter next to the prize case wakes up with a Memory snapshot. E feeds the tickets, the glass opens and Dani's box is opened in the hands: toy camera, tape and the storage room key.
- Storage room:
  - The racks and the wall of boxes block the aisles.
  - Three Glitch steps must be resized (+, -, -) to climb.
  - In Memory one bay of boxes is empty, but a board is nailed across it. A snapshot makes real everything in the frame, so from anywhere it removes the boxes and puts the board there. Only from the middle of the rack is the board out of sight, and the snapshot clears the bay (a perspective trick).
  - The marked box shows nothing until it has been seen in Glitch. Its page is read through Memory; the paper is worn and burnt.
- The back door is opened by hand after a Memory snapshot. The scene zooms on the EXIT sign.
- The ending shows the city at evening and the Radio Faro tower, then tells what comes next inside the tower. Rooms of Memory and Glitch light up behind its windows.
- Bathroom doors read MEN and WOMEN and open away from the player. A photo booth newspaper is readable in Memory and Glitch, with photo piece 3 inside.

**Art.**
- Dani's camera is a new mirrorless model: in the hands, in the level 1 locker and as the backpack icon.
- Luca has a rigged model: his arm pushes the exit door.
- Ghost outlines show what a snapshot can affect.
- The loading screen shows the three realities. While it is on, the level is looked at in every filter, so play does not stutter.

**Removed or changed from earlier versions.**
- The four draft levels are replaced by the team maps for levels 1 and 3, and the draft level 3 is removed.
- The game Light Snake is replaced by Pixel Cavern.
- E no longer enters an arcade game: a Glitch snapshot does.
- In level 1 the gate no longer opens by itself: the turnstiles go away with a Memory snapshot.
- The vintage camcorder is replaced by the mirrorless camera.
- Removed: the "Watch the demo" button and the clock in the HUD.
- The journal is shown as "Notes".
- Choosing a level in the menu no longer loads it at once.
- Reading times are shorter, and N goes on at once.
- The Windows build does not keep local paths of the developer's computer, and Unity analytics is off.

## 8. Media List
*Owner: lihao.shu*

The visual direction of GHOST MODE combines semi-realistic urban environments with futuristic elements to create a mysterious and atmospheric nighttime experience.

The game features believable architecture, realistic materials, and advanced technology integrated into familiar urban environments. Its visual identity focuses on creating a convincing futuristic city while maintaining a grounded and immersive atmosphere.

The three realities, Street, Memory, and Glitch, share the same environmental foundation but present different visual interpretations of the world through lighting, materials, environmental details, and visual effects.

The following sections present visual references and inspirations that guide the artistic direction of the game.

### 8.1 Environments
The environments combine contemporary and futuristic urban architecture with abandoned and deteriorated locations. Each area maintains a recognizable identity while presenting different visual characteristics depending on the active reality.

<table>
<tr><td width="50%"><img src="../Images/GDD/env-1-metro-station.jpg" alt="Level 1 – Metro Station – AI generated image"><br><em>Level 1 – Metro Station – AI generated image</em></td><td width="50%"><img src="../Images/GDD/env-2-childhood-house.jpg" alt="Level 2 – Childhood House – AI generated image"><br><em>Level 2 – Childhood House – AI generated image</em></td></tr>
<tr><td width="50%"><img src="../Images/GDD/env-3-arcade.jpg" alt="Level 3 – Arcade – AI generated image"><br><em>Level 3 – Arcade – AI generated image</em></td><td width="50%"><img src="../Images/GDD/env-4-radio-station.jpg" alt="Level 4 – Radio Station – AI generated image"><br><em>Level 4 – Radio Station – AI generated image</em></td></tr>
</table>

**Style references**

<table>
<tr><td width="50%"><img src="../Images/GDD/ref-cyberpunk-2077-metro-1.jpg" alt="Style reference – Cyberpunk 2077 – Metrostation / Michał Lisowski"><br><em>Style reference – Cyberpunk 2077 – Metrostation / Michał Lisowski</em></td><td width="50%"><img src="../Images/GDD/ref-cyberpunk-2077-metro-2.jpg" alt="Style reference – Cyberpunk 2077 – Metrostation / Michał Lisowski"><br><em>Style reference – Cyberpunk 2077 – Metrostation / Michał Lisowski</em></td></tr>
<tr><td width="50%"><img src="../Images/GDD/ref-tokyo-metro-ue4.jpg" alt="Style reference – Tokyo Metro – UE4 Cyberpunk Environment / Konrad Białowąs"><br><em>Style reference – Tokyo Metro – UE4 Cyberpunk Environment / Konrad Białowąs</em></td><td width="50%"><img src="../Images/GDD/ref-life-is-strange-radio-booth.jpg" alt="Style reference – Life Is Strange: True Colors – Radio Booth"><br><em>Style reference – Life Is Strange: True Colors – Radio Booth</em></td></tr>
</table>

### 8.2 Characters
Character design follows a semi-realistic approach, emphasizing believable human proportions and visual consistency with the game world. Since the game is experienced from a first-person perspective, the protagonist is primarily represented through the camera and interactions with the environment.

<table>
<tr><td width="50%"><img src="../Images/GDD/character-luca.jpg" alt="Protagonist (Luca) – AI generated image"><br><em>Protagonist (Luca) – AI generated image</em></td><td width="50%"><img src="../Images/GDD/character-luca-t-pose.jpg" alt="Protagonist (Luca), T-pose – AI generated image"><br><em>Protagonist (Luca), T-pose – AI generated image</em></td></tr>
</table>

### 8.3 Materials and Textures
Materials are inspired by realistic urban surfaces, including concrete, metal, glass, and asphalt. Variations in material conditions, colors, and surface details help communicate the differences between the three realities.

![Materials and textures – AI generated image](../Images/GDD/materials-sheet.jpg)
*Materials and textures – AI generated image*

### 8.4 Visual Effects and Lighting
Lighting and visual effects are essential for distinguishing the three realities.

Street features realistic nighttime lighting and a contemporary urban atmosphere. Memory recreates the appearance of the past through warmer tones, softer lighting, and subtle photographic effects. Glitch introduces a futuristic interpretation of the environment through digital distortions, technological elements, and altered lighting.

<table>
<tr><td width="50%"><img src="../Images/GDD/env-1-metro-station.jpg" alt="Filter – Street"><br><em>Filter – Street</em></td><td width="50%"><img src="../Images/GDD/filter-memory.jpg" alt="Filter – Memory"><br><em>Filter – Memory</em></td></tr>
<tr><td width="50%"><img src="../Images/GDD/filter-glitch.jpg" alt="Filter – Glitch"><br><em>Filter – Glitch</em></td></tr>
</table>

### 8.5 User Interface
The user interface is inspired by professional camera viewfinders and futuristic digital equipment. Its design combines minimal technical elements with clear visual indicators for camera functions, reality filters, and player interactions.

<table>
<tr><td width="50%"><img src="../Images/GDD/ui-hud.jpg" alt="Camera HUD and reality filters – AI generated image"><br><em>Camera HUD and reality filters – AI generated image</em></td><td width="50%"><img src="../Images/GDD/ui-main-menu.jpg" alt="Main menu and level select – AI generated image"><br><em>Main menu and level select – AI generated image</em></td></tr>
</table>

![Reference for first-person exploration](../Images/GDD/ref-first-person-exploration.jpg)
*Reference for first-person exploration* – [steamdb.info/app/251110/screenshots](https://steamdb.info/app/251110/screenshots/)

## 9. Design Decisions — Questions from the Team Call
*Questions raised during the team call of 27 October 2026, with the answers we wrote together.*

1. It is a puzzle game, with some small platforming parts.
2. **Setting, depending on the view:** Street is a reality based on our century; Memory is a reality based on the last century; Glitch is a cyber reality, in the style of Cyberpunk 2077.
3. Street view is the basic view through which our character sees the world.
4. The Memory and Glitch filters allow the player to take snapshots. These snapshots make some objects tangible in the Street view for a limited time, so that they coexist with the objects of the Street view.
5. The mechanics above can be used both to solve the mystery and to move through the environments.
6. The environment contains clues that suggest when to change mode. For example, a ruined sheet of paper is not ruined in the past, and in it we can read a password.
7. **Q:** How do we pass from one level to the next? **A:** To be defined.
8. **Q:** Do we find pieces of a single photograph, or many different photographs that tell a story? **A:** To be defined.
9. A narrator tells the story, together with other narrative devices.
10. **Q:** Can snapshots from different views be used together to solve a puzzle? Can one be useful with the other filter, or only in Street view? **A:** Yes.
11. **Q:** What kind of save system? Checkpoints, automatic, or managed by the player? **A:** At the end of each level, if the levels are short.
12. **Q:** Where can the player see the photographs and clues collected? **A:** In the menu.
13. **Q:** Why do we have these levels, and how do we make the player understand it? **A:** Following the story, we leave clues that explain the setting of the next level.
14. **Q:** How do we make the puzzles complex? **A:** Open.
15. **Q:** What kind of feedback do we give when a level is solved? **A:** Story feedback.
16. **Q:** How long is each level, approximately? **A:** It depends.
17. **Q:** Jumping and interaction mechanics? In the metro part? **A:** Small, realistic jumps, explained at the beginning of the tutorial.
18. **Q:** Do we separate the use of Memory and Glitch, giving them two different mechanics? For example, Memory remembers what happened with the friend (and also tells the story), while Glitch does something else. **A:** We use the puzzles to do it.
19. **Q:** What can the player do in the Memory and Glitch modes? Can they still progress in the story? **A:** Yes.
20. **Q:** How do we let the player understand what to do? **A:** Logical environmental clues.
21. **Q:** How do we explain the filters? **A:** In Street mode the player has no camera; then the camera is added (with a camera pick-up animation), and it brings the filters.
22. The 2040–2100 setting explains the glitches.
23. **Q:** Does the player have tools? **A:** Objects in the environment, to be collected and used to solve the puzzles; this needs an inventory (a backpack).
24. Zoom in the camera. The player can snapshot several objects to make the puzzles harder: all the objects in the frame appear. The zoom works in fixed steps.
25. With the Glitch filter, the zoom changes the size of objects.
26. Highlights around the objects that can be snapshotted.
27. Snapshots can be mixed.
28. Partially visible objects can also be snapshotted: the whole object appears in the other modes (reference: Viewfinder).
29. **Q:** Which technique do we use to identify the objects that can be snapshotted? For example proximity, a predefined area, or a raycast. **A:** Open.
30. **Beginning:** the photographer remembers when he received a message from Dani asking him to open a locker in the metro. The message contains the combination. Inside the locker there are the camera and a note that explains it. The locker is easy to recognise.
31. In every level the player finds a piece of a photograph that gives a clue to the next location. The clue can only be read through the camera. When the photograph is complete, the filters are used to discover parts of the plot.
32. The levels also contain clues about the plot.
33. **Q:** Who is in the final photograph? (reference: Omori) **A:** Open.
34. The game takes place at night.
35. First-person game
36. Pay attention to mirror
37. The camera is outside the backpack 

## 10. Team
| Member | GitHub | Role |
| --- | --- | --- |
| Denny Li Hao Shu (lihao.shu) | dennyshu6-cyber | Team leader, game designer (author of the concept, characters and story) |
| Andrea Sicignano (andrea.sicignano) | Andrex42 | Game designer (overview, vision statement, gameplay) |
| Chiara Tomasello (chiara.tomasello) | ChiaraTomasello | Level Designer |
| Alberto Rotolo (alberto.rotolo) | AlbertoRot | Developer |
| Matteo Negro (matteo4.negro) | Matteo4Negro | Developer |

## 11. Deadlines and Tasks

### 11.1 Deadlines
**Course deadlines:**
- GDD and repository: 2 November 2026;
- prototype on itch.io: 7 December 2026;
- beta on itch.io: 11 January 2027;
- final submission: 24 February 2027.

#### Week of 26 October (deadline 2 November: GDD version zero)
- Overview, vision statement and gameplay (Andrea Sicignano)
- Technical specification (Alberto Rotolo, Matteo Negro)
- Characters and story, media list (Denny Li Hao Shu)
- Level design (Chiara Tomasello)
- Repository ready, professor invited, link sent with the course form (Alberto Rotolo)

#### Team meeting (27 October)
- Level design call. We agreed on the four levels (metro, Dani's childhood home, arcade shop, radio studio) and on the answers listed in section 9.
- Each member writes a part of the GDD; the developers write the technical specification.
- Still open: the passage between levels, the final photo, the details of levels 3 and 4.

#### Team meeting (6 November)
- Settled on what to do this week to get started on the game development

### 11.2 Task list
Who does what, and by when. Update the status at every commit that closes a task.

| Task | Owner | Deadline | Status |
| --- | --- | --- | --- |
| GDD: overview and vision statement | andrea.sicignano | 2026-11-02 | done (first version) |
| GDD: gameplay | andrea.sicignano | 2026-11-02 | done (first version) |
| GDD: characters and story | lihao.shu | 2026-11-02 | done (first version) |
| GDD: level design | chiara.tomasello | 2026-11-02 | done (first version) |
| GDD: media list | lihao.shu | 2026-11-02 | done (first version) |
| GDD: technical specification | alberto.rotolo, matteo4.negro | 2026-11-02 | done (first version) |
| Tutorial level design | chiara.tomasello, andrea.sicignano | 2026-11-13 | to do |
| Character modeling | lihao.shu | 2026-11-13 | to do |
| Tutorial programming | alberto.rotolo, matteo4.negro | 2026-11-13 | done (2026-11-17, level 1 on the Subway map; polished up to 2026-11-29) |
| Draft of the four levels and fluid movement | alberto.rotolo | 2026-11-11 | done |
| Code architecture (game states, control locks, HUD views) | alberto.rotolo, matteo4.negro | 2026-11-13 | done |
| Level 3 modeling | chiara.tomasello, andrea.sicignano | 2026-11-19 | done |
| Testing levels | chiara.tomasello, andrea.sicignano | 2026-11-27 | done |
| Level 3 programming on the team's arcade map | alberto.rotolo | 2026-11-29 | done |
| Testing levels | chiara.tomasello | 2026-11-30 | done |
| Testing levels | chiara.tomasello | 2026-12-04 | done |
| Prototype published on itch.io | to be assigned | 2026-12-07 | to do |
| Beta published on itch.io | to be assigned | 2027-01-11 | to do |
| Final submission | everyone | 2027-02-24 | to do |

## 12. Changelog

### GDD versions
| Version | Date | Change | Author |
| --- | --- | --- | --- |
| 0.0 | 2026-10-27 | Structure of the version zero: sections, task list and changelog. Replaces the draft written with the first prototype, whose story and levels are no longer valid | alberto.rotolo, matteo4.negro |
| 0.1 | 2026-10-27 | Developers named in the task list and in the changelog | alberto.rotolo, matteo4.negro |
| 0.2 | 2026-10-28 | Gameplay, world and levels, and design decisions D-01 to D-11, from the team's level notes | alberto.rotolo, matteo4.negro |
| 0.3 | 2026-10-30 | Overview, vision statement and gameplay written by the team; the draft gameplay notes are replaced | andrea.sicignano |
| 0.4 | 2026-10-30 | Short technical specification added to section 7 | alberto.rotolo, matteo4.negro |
| 0.5 | 2026-10-30 | Team, weekly deadlines and meeting notes added to section 10, as in the course example | alberto.rotolo |
| 0.6 | 2026-10-30 | Characters and story from the team's story document; story summary of levels 3 and 4 in section 5 | lihao.shu |
| 0.7 | 2026-10-30 | Characters rewritten by the team; story rewritten in the same style, with a part for each level | lihao.shu, alberto.rotolo |
| 0.8 | 2026-10-30 | Story background written by the story team (4.1); the story through the levels becomes 4.2 | lihao.shu and the story team |
| 0.9 | 2026-10-30 | Story background split into 4.1 to 4.3 as written by the story team, with the revised 4.2 (events before the disappearance) | lihao.shu and the story team |
| 0.10 | 2026-10-30 | Section 7.3 lists the key technical systems of the game instead of the state of the prototype | alberto.rotolo, matteo4.negro |
| 0.11 | 2026-10-30 | The GDD no longer links to separate technical documents; the development decisions T-01 to T-24 are listed in section 9 | alberto.rotolo, matteo4.negro |
| 0.12 | 2026-10-30 | Sections 1 to 8 replaced with the team's full draft, unchanged; course sections kept after it (design and development decisions, team, deadlines and tasks, changelog); diagrams added for the core loop, the level roadmap and the architecture | the team; assembled by alberto.rotolo |
| 0.13 | 2026-10-30 | Section 7 exactly as written by the developers (architecture diagram removed) | alberto.rotolo, matteo4.negro |
| 0.14 | 2026-10-30 | Diagrams removed from sections 3.8 and 6.2 | alberto.rotolo |
| 0.15 | 2026-10-30 | Design and development decision tables replaced by the questions and answers of the team call (section 9) | the team; edited by alberto.rotolo |
| 0.16 | 2026-10-30 | Level design owner and team roles updated | chiara.tomasello |
| 0.17 | 2026-11-01 | Media list images added to section 8 (environments, style references, protagonist, materials, filters, user interface) | lihao.shu; added by alberto.rotolo |
| 0.18 | 2026-11-06 | Additions to the section Design Decision | the team; edit by chiara.tomasello |
| 0.19 | 2026-11-29 | Section 7.6: what is built (controls, interface, levels 1 and 3, what was removed); task list and repository commits up to 2026-11-29 | alberto.rotolo |
| 0.20 | 2026-12-03 | Section 6.4: description of level 3; task list | chiara.tomasello |
| 0.20 | 2026-12-04 | Task list | chiara.tomasello |

### Repository commits
| Date | Commit | Change | Author |
| --- | --- | --- | --- |
| 2026-10-13 | `9288c5a` | Set up the Unity 6 project with URP and the Input System | alberto.rotolo with matteo4.negro |
| 2026-10-13 | `a65a47e` … `f47be61` | Prototype of the mechanics: realities, Snapshot, event channels, player, game states, UI, audio, editor tools, four placeholder levels, tests | alberto.rotolo with matteo4.negro |
| 2026-10-13 | `6350dd4` | Documentation and the course submission layout | alberto.rotolo with matteo4.negro |
| 2026-10-13 | `010acda` … `69fab0d` | Fixes, English texts and level names | alberto.rotolo with matteo4.negro |
| 2026-10-13 | `8ab0059` … `dce325f` | English documentation, start-here guide, branch workflow and pull request template | alberto.rotolo with matteo4.negro |
| 2026-10-13 | `6be42d0` | Ignore files written by the Performance Testing package | alberto.rotolo with matteo4.negro |
| 2026-10-27 | `691f9a0` | Replace the example GDD with the version zero structure | alberto.rotolo with matteo4.negro |
| 2026-10-27 | `c47843a` | Merge pull request #1: GDD version zero structure | alberto.rotolo |
| 2026-10-30 | `fcb15a6` | Team GDD version zero; separate technical documents removed (team work, co-authored by all members) | alberto.rotolo with the team |
| 2026-10-30 | `204e4a0` | Section 7 with the developers' text only | alberto.rotolo with matteo4.negro |
| 2026-10-30 | `f638aa6` | Diagrams removed from sections 3.8 and 6.2 | alberto.rotolo |
| 2026-10-30 | `7aaafb8` | Questions and answers of the team call in section 9 (team work) | alberto.rotolo with the team |
| 2026-10-30 | `5ff8327` … `fba8552` | Level design owner and team roles (pull request #2) | chiara.tomasello |
| 2026-11-06 | ... | Questions and answers of the team call in section 9 (team work), Task list, Deadlines | chiara.tomasello with the team |
| 2026-11-11 | `6d69ac1` | Draft of the four GDD levels: camera, backpack, clues, notes, real art; level validator; tests that complete every level | alberto.rotolo |
| 2026-11-11 | `ea88e86` | Fluid first-person movement: speeding up and slowing down, jump grace time and buffer, landing dip | alberto.rotolo |
| 2026-11-11 | `2a18e17`, `9d8055f`, `cb7f2b2` | Merge of main into the branch, documents kept as on main, pull request #3 | alberto.rotolo |
| 2026-11-13 | `c65ab13`, `138b048` | Code architecture: one class per game state, control locks, shared GameSession, HUD split into views, texts in an asset; HUD clock removed (pull request #4) | alberto.rotolo, co-author matteo4.negro |
| 2026-11-17 | `ae08df0` | Hand-made levels: Persistent scene, map scene + gameplay scene, level kit; fixes the game after the level 1 map commit | alberto.rotolo |
| 2026-11-17 | `0e3f5d8` | Level 1 tutorial on the Subway map: train start, camera in the locker, faint, door opened by a snapshot | alberto.rotolo |
| 2026-11-17 | `ec78494` | Level 3 on the team's arcade map with arcade games inside the machines; escalators and train in level 1; notes as a window over the game; draft level 3 removed | alberto.rotolo |
| 2026-11-26 | `c833e5e` | Lighter lighting for the team maps (shadows only near the player) and a check for missing Git LFS files | alberto.rotolo |
| 2026-11-27 | `20e73e2`, `6fbdc6c` | Level 3 story on the destroyed arcade map: prize case, Dani's box, storage room, newspaper with photo piece 3, back door and radio tower scene | alberto.rotolo |
| 2026-11-28 | `f4feb80` | Storage room with racks and boxes, real city in the final view, Pixel Cavern replaces Light Snake, turnstiles removed by a Memory snapshot, loading screen, "Watch the demo" removed | alberto.rotolo |
| 2026-11-28 | `5925632` | No camera in Pixel Cavern, MEN/WOMEN signs, worn page in Memory, windows of the radio tower | alberto.rotolo |
| 2026-11-28 | `2f3e5fc` | Filter parkour in the storage room (resize and viewpoint snapshot), Luca's model, longer ending, smoother level start | alberto.rotolo |
| 2026-11-29 | `cd1f757` | Dani's new mirrorless camera in levels 1 and 3; private build without local paths | alberto.rotolo |
| 2026-11-29 | `86d7a3e` | Goal banner, texts and tutorials on screen; level 1 photograph and locker 312; level 3 ticket counter | alberto.rotolo |
| 2026-11-29 | `76cf8df` | N key for the next text, keys locked at the start of level 1, locked prize case, EXIT sign scene | alberto.rotolo |
| 2026-12-03 | ... | Level description from section 6.4 | chiara.tomasello |
| 2026-12-04 | ... | Task list | chiara.tomasello |
