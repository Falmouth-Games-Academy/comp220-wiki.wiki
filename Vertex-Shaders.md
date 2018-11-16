## Introduction
[The OpenGL wiki definition for vertex shaders:](https://www.khronos.org/opengl/wiki/Vertex_Shader) 
> The Vertex Shader is the programmable Shader stage in the rendering pipeline that handles the processing of individual vertices. Vertex shaders are fed Vertex Attribute data, as specified from a vertex array object by a drawing command. A vertex shader receives a single vertex from the vertex stream and generates a single vertex to the output vertex stream. There must be a 1:1 mapping from input vertices to output vertices.

> Vertex shaders typically perform transformations to post-projection space, for consumption by the Vertex Post-Processing stage. They can also be used to do per-vertex lighting, or to perform setup work for later shader stages.

In simpler terms: The vertex shader can apply transformations to the vertices of a mesh/model. With it you could create simple animations, or do interesting mesh deformations such as cloth physics, snow/sand trails and other cool effects.

Look at: [Skeletal animation or deformation](https://github.com/Falmouth-Games-Academy/comp220-wiki/wiki/Skeletal-animation-or-deformation) on the wiki for more info about mesh deformation for animation with bones

## The different uses for vertex shaders
Animating simple foliage (such as grass, leaves, bushes...ect)

[Image from lindenreid.wordpress.com](https://lindenreid.wordpress.com/2018/01/07/waving-grass-shader-in-unity/)

![Animated grass](https://lindenreid.files.wordpress.com/2018/01/grass2.gif?w=525&h=348&crop=1&zoom=2)

Simple liquid animations (such as water, lava, bottled liquids...ect)

[Image from lindenreid.wordpress.com](https://lindenreid.wordpress.com/2017/12/15/simple-water-shader-in-unity/)

![Animated Water](https://lindenreid.files.wordpress.com/2017/12/rotate.gif?w=577&h=323&crop=1&zoom=2)

Animating simple creatures (like fish, butterflies, insects, birds...ect)

[Image from https://www.artstation.com/artwork/4QdZL](https://www.artstation.com/artwork/4QdZL)

![Animated Fish](https://cdnb.artstation.com/p/assets/images/images/008/071/999/original/alex-sanchez-oceanenvironment-fishshader.gif?1510273519)