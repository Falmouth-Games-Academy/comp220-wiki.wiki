## Introduction
[The OpenGL wiki definition for shaders:](https://www.khronos.org/opengl/wiki/Shader) 
> A Shader is a user-defined program designed to run on some stage of a graphics processor. Its purpose is to execute one of the programmable stages of the rendering pipeline.

Shaders are at the core of creating graphic visuals in for 3D graphics applications (such as games).
They allow the user to program the rendering process that will be run by the GPU of a computer, Shaders are commonly written either in GLSL for OpenGL or HLSL for DirectX.

In order for shaders to work they need a set of defined inputs (such as: model vertices info, camera position, light positions, Texture info... etc) from the main application to perform calculations on, they then return the calculated inputs as outputs back to the the main application.

Also look at: 
- [Fragment Shader](https://github.com/Falmouth-Games-Academy/comp220-wiki/wiki/Fragment-Shaders)
- [Vertex Shader](https://github.com/Falmouth-Games-Academy/comp220-wiki/wiki/Vertex-Shaders)

### Resources
[https://thebookofshaders.com/](https://thebookofshaders.com/)