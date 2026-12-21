# AngelHernandezPortfolio

This is a collection of various projects and topics that I find interesting and have experience with.

Due to the online nature of GitHub, projects posted here are never private and are used to train LLMs. Since my game engine is built off projects for school, my professor has requested that students not post their engine on GitHub to avoid lecture material being leaked online. As a result, the code for my engine is not available on GitHub, and I only have minor documentation, images, and videos of my game engine projects. 

First are my shipped projects, then my personal engine at the end.
All projects built using this engine are described in their own separate category at the end.

# Published Projects

## The Radiance Mod (Terraria)
I worked on a mod for the game Terraria that aims to replace the Hallow biome with the Radiance biome.
I focused on the enemies and AI behavior.
The project is currently on a long hiatus, and I do not know when it will continue. 

Link to Steam page: https://steamcommunity.com/sharedfiles/filedetails/?id=3368420633

Demonstration of improved boss fight in development:

[![Video Title](https://img.youtube.com/vi/b9hlbK95qNc/0.jpg)](https://youtu.be/b9hlbK95qNc)

## My Mechanical Friends
An unreal story-driven turn-based RPG game. I worked with 2 other people to create this over the course of a year.
There are a few features that are still missing, but it tells a complete story. Updates may arrive if I find time to work on them.

Link to Itch.io page: https://jumpymcshot.itch.io/mmf

My Mechanical Friends Trailer:

[![My Mechanical Friends Trailer](https://img.youtube.com/vi/nFQg_4xPP7g/0.jpg)](https://www.youtube.com/watch?v=nFQg_4xPP7g)
<img width="500" height="350" alt="Screenshot 2025-06-10 135013" src="https://github.com/user-attachments/assets/bf305587-e403-44da-a69c-415f401f9aec" />

## All Imagining
An art installation game that I worked on for the summer. Me and 3 others made this project to show the cost of using AI. 
It runs on either Windows or Android.

Link to project: https://ryanfina.itch.io/all-imagining

Oracle demonstration video:

[![Oracle demonstration video](https://img.youtube.com/vi/QRyblsQQs7w/0.jpg)](https://youtu.be/QRyblsQQs7w)

# AngelsGalaxy

My engine is a fusion between my graduate and undergraduate game engines. 
Current systems include skinning, lighting, particles, 3d audio, 2D sprites, and serialized assets.

about 40% complete and has reached ~153804 lines of real code across 1998 files(.c .cpp .h .hlsl).

![](https://github.com/StarArkAngel/StarArkAngel/blob/main/CityMini.gif)

[![Particles](https://img.youtube.com/vi/w8hPSIbEbSI/0.jpg)](https://youtu.be/w8hPSIbEbSI)

<img width="500" height="600" alt="Screenshot 2026-08-28 120807" src="https://github.com/user-attachments/assets/fd6639bf-2e2a-43f8-87db-f83ede2a524e" />
<img width="500" height="400" alt="Screenshot 2026-08-25 212026" src="https://github.com/user-attachments/assets/6936380a-d0fb-44b4-bce1-314349b2d469" />

## All of these projects are constructed within my engine using C++ or C # in one Visual Studio solution as multiple projects.
They are individually listed as each project has its own story and was developed independently.
The engine was created after most of these projects, but was refined to support them.

## AngelsGift DirectX11 undergrad Engine
An engine that focuses on basic game engine systems, such as an update manager, a draw manager, time events, collision processing, and a particle system. 
Worked on this during my 3rd year as an undergrad at DePaul University.
Created a simple tank shooter to demonstrate the rendering, collisions, and particles. 

<img width="500" height="350" alt="Screenshot 2026-04-16 220158" src="https://github.com/user-attachments/assets/725c4f67-9015-4769-98f1-c73f036f4c66" />
<img width="500" height="350" alt="Screenshot 2026-04-16 215901" src="https://github.com/user-attachments/assets/a3020a84-e2d3-48ab-ae7a-4dd018b350f1" />

[Link to Project Wiki](https://github.com/StarArkAngel/StarArkAngel/wiki/AngelsGfit-Engine)

## Azul dx11 Grad Engine
An engine that focuses on graphics and rendering systems. The systems included are: custom DLL Math library, custom DLL data structures library, various shaders, graphics objects for each shader, skinned animation, and real-time dynamic lighting.
This Engine also has a converter that converts various files into Google Protocol Buffer files for the engine. These files include PNG and TGA for textures, and GLB for meshes, skeletons, and animations. The converter serializes them into Google Protocol Buffer files, which the engine deserializes.
I worked on this for a year during my grad year at DePaul University. 

<img width="500" height="350" alt="Screenshot 2026-04-16 225108" src="https://github.com/user-attachments/assets/58b3de5e-3b05-4aae-adf1-52e1c59a21df" />
<img width="500" height="350" alt="streets2" src="https://github.com/user-attachments/assets/31ce8fa6-bd83-477c-a32a-953e63d7e647" />

[![Skinning](https://img.youtube.com/vi/P7DyIC4LS5k/0.jpg)](https://youtu.be/P7DyIC4LS5k)

[Link To Project Wiki](https://github.com/StarArkAngel/StarArkAngel/wiki/AngelsGrace-DirectX-11-Engine)


## Centipede
A recreation of the game Centipede by Atari, made in 3 months using a school-provided DX11 engine and C++.
I am in the process of moving this game to my AngelsGalaxy engine.
The game is fully functional with endless waves, two-player support, and high score recording.

<img width="500" height="560" alt="Screenshot 2026-04-16 223737" src="https://github.com/user-attachments/assets/d9bb3baf-0a1a-42f6-8ca3-16bc02b1c89d" />

## Space Invaders
A recreation of the arcade game Space Invaders by Taito in 1978. Made in 3 months using a school-provided graphics engine and C#.
I am in the process of moving this game to my AngelsGalaxy engine.
This game is fully functional with all the enemies and high score recording.

<img width="500" height="700" alt="Screenshot 2026-04-16 221853" src="https://github.com/user-attachments/assets/2984ca5e-c4d3-4848-8b1e-9bc710dfd249" />

## Angry Birds
A recreation of the game Angry Birds. Made in 3 months using a school-provided graphics package and Box2D physics library.
I am also in the process of implementing this game within the AngelsGalaxy engine.
This game includes the core 6 birds(all but Giant Red). Developed in C++ using the same physics API used to make the original Angry Birds.
Currently only a demo of two real levels and various development levels.

[![Video Title](https://img.youtube.com/vi/Cx89gs149HE/0.jpg)](https://youtu.be/Cx89gs149HE)

## Tyrant's Tomb
An Unreal game where I played with scripting and level design. 
A second version with more features and a more cohesive story is in development.
Also planning on migrating this game to my game engine.

[![Video Title](https://img.youtube.com/vi/igwlRsOxr34/0.jpg)](https://youtu.be/igwlRsOxr34)

## Shepherds Ranch
A ranch simulation game where I worked on pathfinding and navigation grids.
In progress on moving this game from Unreal to the Angels Galaxy engine.



## networking
For a class, I worked on a small project where I made the game Omega Race networked. 
It used a network library to make a 2-player game work online through data-driven gameplay.



