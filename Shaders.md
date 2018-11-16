## Introduction
[The OpenGL wiki definition for shaders:](https://www.khronos.org/opengl/wiki/Shader) 
> A Shader is a user-defined program designed to run on some stage of a graphics processor. Its purpose is to execute one of the programmable stages of the rendering pipeline.

Shaders are at the core of creating graphic visuals in for 3D graphics applications (such as games).
They allow the user to program the rendering process that will be run by the GPU of a computer, Shaders are commonly written either in GLSL for OpenGL or HLSL for DirectX.

In order for shaders to work they need a set of defined inputs (such as: model vertices info, camera position, light positions, Texture info... etc) from the main application to perform calculations on. The outputs are then returned straight to the view buffer, or another GPU-bound resource, until it is presented or otherwise requested by the application.  

### Resources
[https://thebookofshaders.com/](https://thebookofshaders.com/)

### See also
- [[Fragment Shader|Fragment Shaders]]
- [[Vertex Shader|Vertex Shaders]]