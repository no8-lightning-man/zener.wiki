# Zener Engine Install

## Build on your own

Download source code from github, then import maven project to **Eclipse** or **Intellij Idea**. These software will resolve the dependencies for Zener Engine.

Or you can use maven command lines in the source code directory:

    maven install

Then maven will install Zener Engine in your local repository.

But the demo still miss library. You need to download corresponding LWJGL(light weight Java Game Library) binary libs on web and add the running argument of the demo `-Djava.library.path="path to lwjgl"`.

Then it should works. Also your video card needs to support OpenGL 3.3 and Above.

## Modelling

The full name of iqe is Inter-Quake Exchange Format. It is a human-readable version of IQE (Inter-Quake Model). You can download export toolset for this model from [here][Inter-Quake]

  > Note: Now only support [Blender](http://www.blender.org/ "Blender").

  [Inter-Quake]: http://sauerbraten.org/iqm/ "Inter-Quake Model"