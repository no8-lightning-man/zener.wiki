# Graphics

## Components

In Zener Game Engine, the basic graphics related components are following components:

* TransformComponent
* GeometryComponent
* MaterialComponent
* ViewComponent
* LightComponent
* RenderEffectComponent

The class structure graph is like this.

![ZenerRendering](images/zener-rendering.png "Zener Rendering")

### TransformComponent

A `TransformComponent` specifies the transform of a entity. It stores a parent entity, a attachable bone of the parent entity, a local Transform and a world Transform. If the parent entity is not null, the original entity will be attached to the parent entity. If the attachable bone is also not null, the original entity will be attached to the bone of the parent entity.

In many other engines, there is a children property of entity which stores the reference of child entities. But here every entity just keeps the reference of its parent.`TreeAttachSystem` build a tree structure scene graph based on the `TransformComponent` of every entity, so the users can access children of an entity in the system.

A `Transform` contains the position, rotation and scale data.

### GeometryComponent

A `GeometryComponent` stores a reference of `Geometry`.

A Basic `Geometry` stores a set of [VertexBuffer Object](http://www.opengl.org/wiki/Vertex_Specification#Vertex_Buffer_Object). A VertexBuffer is used to store an aspect of render data such as textureCoord vertexbuffer, position vertexbuffer.

## MaterialComponent

A `MaterialComponent` stores a reference of a material `UniformGroup` which specifies the outside look of a entity.

`UniformGroup` is a set of [Uniforms](http://www.opengl.org/wiki/Uniform_%28GLSL%29) like variables which is used to communicate with graphics card in OpenGL. In Material Uniform, these variables are usually diffuse color, specular color, diffuse texture and so on.

### ViewComponent

A `ViewComponent` is like the properties of a camera. It stores a `Projection` and a `FrameBuffer`. A `Projection` specifies the vision of the camera. it can be `OrthographicProjection` or `PerspectiveProjection`. `FrameBuffer` is a place to store the rendered image and it is a wrapper class for OpenGL [FrameBuffer](https://www.opengl.org/wiki/Framebuffer).

### RenderEffectComponent

A `RenderEffectComponent` stores the render effect of a entity. It is based on a multiple layer render effect. in every layer, there is a multiple color and a add color. The final color of the entity will be
calculated by following method.

```
final-pixel-color = (((original-pixel-color * multipleColor(layer1)) + addColor(layer1)) * multipleColor(layer2)) + addColor(layer2)) ....
```

## Systems

In Zener Game Engine, the basic graphics-related system are following systems:

* TreeAttachSystem
* GLRenderSystem
* ViewRenderSystem