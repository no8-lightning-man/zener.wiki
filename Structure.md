# Zener Engine Overall Structure

The main structure of Zener Game Engine is totally based on [Entity System Framework](http://entity-systems.wikidot.com/) which is made for efficient development.

The Core Concepts of ECS are

* Entity: A unique ID that tags each game-object as a separate item.
* Component: All the data for one aspect of the object.
* System: All the code for the one aspect of the gameobjects.

The entites in their game is highly customized. Users can create entities by combining different components. Also Zener game engine allows users to define new systems and implement the provied systems in their own game.

It is really important to mention that **components in Entity Component System is different from those in most well-known Engine in the world such as Unity, Unreal.** These engines do not implement ECS in their framework.

![ZenerStructure](images/zener-structure.png "Zener Structure")

the main architecture of the Zener Engine is showed on this graph.

## First Layer (Orange)

The most **low level** graphics and audio API, system window containers, inputs, and so on which are related to the most basic part of a game are not **directly included** in the Entity System Framework for the effeciency and cleaness of the framework. They are the base of the game engine and at the bottom of the hierarchy.

## Second Layer (Blue)

Then the second layer is **resource and data** layer. Engine resource manager will use some basic low level API to load many resource for games and users also can define special resource and their own database for their games.

## Third Layer (Green)

The third layer of Zener game engine is the **component layer**. There are many pre-defined components in engine. They store the data for specific aspect for the game and will be used by System. For example, Geometry Component store the geometry of a entity and Material Component store the material data of a entity. And ViewRenderSystem utilizes both of them in a entity to render the entity in screen. Users can also define their own components.

## Forth Layer (Yellow)

The top layer is **system layer**. A system utilizes some component of a entity to achieve some function for specific aspect. There are many basic default systems such as ViewRenderSystem, NiftyGUISystem, IntentSystem, AnimationSystem and ScriptSystem. We will introduce them later. Also users can define their own systems for the high level operation in their games.

Obviously, the biggest advantages of Zener compared to other engines is that it can be highly customized and it is decomposable which means user can choose the needed components and systems for their games. In addition, the depth of zener engine hierarchy is low, so users can access many relatively low level graphics and other components in their high level system, which gives the users more chances to create amazing stuff in their games.

### Systems

* `ViewRenderSystem` renders every pipelines and its `SubRenderSystem` renders every entity in a opengl context.
* `AttachSystem` organizes the transform relations between entites.
* `CollisionSystem` does ray-casts and collision tests.
* `ExpirationSystem` process the expired entites
* `NiftyGUISystem` deals with the rendering, sound and inputs of the nifty GUI.
* `ParticleProcessingSystem` simulates particles in every particle system component.
* `IntentSystem` handles the intents of every entity. The intents are generated from the user inputs, AI or networks.
* `AnimationSystem` make the entity which has a animation component animated. There are some basic animations such as translation and bone animation. Users can also define custom animations by themselves
* `ScriptSystem` runs the scripts of specific entities.
