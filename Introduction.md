# Zener Engine Introduction

## Purpose

There are many great 3d engines in the world. Some of them are even open source. Why to develop a 3d engine starting from scratch? First, most of 3d engines focus on the implements of specific techniques and framework. some of them do not give users a overall control of their games. And some of them are not flexible enough and can not be highly customized by the users. Different games have various demands. A flexible and scalable game engine can provide a better and easier development progress than a completely Heavy-weight game engine. Sometimes, it can even stimulate developers' imagination. Therefore, I started this project from scratch to overcome the drawbacks and problems of the traditional game engines.

### Flexibility and Modifiability

Flexibility and Modifiability is key to the future of game development. Due to rising production costs, the ability to mix and match re-usable software modules is critical to keeping costs down. The proposed architecture should be game genre and technology independent allowing developers to create a variety of games using various technologies. In order for this architecture to make an impact on the games industry, it must be flexible enough that any game project can use it. This feature means it must be possible to demonstrate that very different games can be written using the final architecture. 

### Expandability and Maintainability

Another critical architectural requirement, due to rising production costs, is expandability and maintainability. Successful games often have new incarnations with expanded game play and updated technology. For example, Blizzard’s™ successful game Diablo™ 2 is currently on its third iteration with Diablo™ 3. The new game features added game play elements like powerful heroes and beautiful 3D graphics, but the underlying game is still very similar. A successful architecture should easily allow for this type of game evolution. It means that the game engine must be possible to demonstrate the architecture can easily support new or updated technology as well as new functionality. 

### Free Software

Everyone can contribute to the source code.

It is not about authorship. It’s about collaboration. It expends itself.

### Supported Feature

* Entity System Framework
* OpenGL Shader Render System (Target for 3.3)
  * Multiple Lighting
  * Normal Mapping
  * Shadow Mapping
  * Shader-based Tiled Map
  * Multiple Pass Render
  * Transparent Render
  * GLSL Shader Code Analysis
  * Hardware Particle System
* Key Frame Animation Framework
  * Hardware Skeleton Animation
  * UV Transform Animation (Water, VFX)
* Hierarchy Transform System
* Intent and Event System
* Input
* Audio
  * OpenAL Audio System
* Nifty GUI integration
* Data and Resource Management System
  * Serialization (Game Saving and Communication)
  * OBJ IQE Model Loading
* Utility
  * Ray-cast
  * Collision
  * 3D Math

### Supported 3D Format
* iqe (Geometry, Skeleton, Animation)
* obj (Geometry)
* mtl (Material)

### Supported 2D Image Format
* png

### Supported Audio Format
* ogg
* wav
* flac
* mod
* xm

### Supported Video Format
*.mp4

### Expected Feature

* Graphics
  * 3D Video Playback
  * Camera Space Culling
  * Deferred Rendering
  * Post Processing
  * Billboard Rendering
  * Level Of Detail
  * Depth Of Field
* Physics Engine
  * More Collision
* Hierarchy Transform System
  * Tree Structure
* Audio
  * WaveInputStream
  * 3D Audio
* Resource
  * ZBM Format(Zener Binary Model)
  * IQM Loading
  * Uniform Buffer
* Animation
  * Skeleton Animation Blending
* Networking
  * Complete Serialization
  * Networking Server and Client
