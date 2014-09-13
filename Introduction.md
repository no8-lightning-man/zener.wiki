# Zener Engine Introduction

## Purpose

Well. There are many great 3d engines in the world. Some of them are even open source. Why to develop a 3d engine starting from scratch? It is a long reason. First, there are many engines in the world but most of them focus on the implements of specific techniques and framework. some of them do not give users a overall control of their games. And some of them are not flexible enough and can not be highly customized by the users. For example, The Unity is a well-known 3d engine. It has a full featured SDK and many great tutorials. It is like a huge tank with every thing prepared such as Physics, graphics, particle, input system. But the problem is that if users feel the tank is too heavy, they can not easily replace the parts of the tank.
Different games have various demands. A flexible and scalable game engine can provide a better and easier development progress than a completely Heavy-weight game engine. Sometimes, it can even stimulate developers' imagination. Therefore, I started this project.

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

### Expected Feature

* Graphics
  * Camera Space Culling
  * Deferred Rendering
  * Post Processing
  * BillBoard Rendering
  * Level Of Detail
  * Depth Of Field
* Physics Engine
* More Collision
* Resource
  * ZBM Format(Zener Binary Model)
  * IQM Loading
  * Uniform Buffer
* Animation
  * Skeleton Animation Blending
* Networking
  * Complete Serialization
  * Networking Server and Client
