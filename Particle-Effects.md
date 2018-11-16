# Description
A particle is a tiny 2D quad that is always faced at the camera (billboarding) and (usually) contains a texture with large parts of the sprite being transparent. 

There is usually an object called a particle emitter or particle generator that, from its location, continuously spawns new particles that decay over time.

# Particles
## Attributes
There are four important attributes for a particle: Position, velocity, colour and life.  

* Position describes where the particle is in the game.  
* Velocity sets the direction and speed the particle will move in, creating the basis for effects such as smoke or sparks.  
* Colour is the colour of the particle. This will often be changed over time to simulate different effects, such as embers cooling as they rise from a fire.  
* Life is the time it takes for single particle to decay and die.  


## Method


## Considerations


### Code Examples
https://learnopengl.com/In-Practice/2D-Game/Particles
The following website has many code examples some are below

Particle Attributes
``` struct Particle {
    glm::vec2 Position, Velocity;
    glm::vec4 Color;
    GLfloat Life;
  
    Particle() 
      : Position(0.0f), Velocity(0.0f), Color(1.0f), Life(0.0f) { }
};    
```

Rendering shaders
```
#version 330 core
layout (location = 0) in vec4 vertex; // <vec2 position, vec2 texCoords>

out vec2 TexCoords;
out vec4 ParticleColor;

uniform mat4 projection;
uniform vec2 offset;
uniform vec4 color;

void main()
{
    float scale = 10.0f;
    TexCoords = vertex.zw;
    ParticleColor = color;
    gl_Position = projection * vec4((vertex.xy * scale) + offset, 0.0, 1.0);
}
```
Fragment Shader
```
#version 330 core
in vec2 TexCoords;
in vec4 ParticleColor;
out vec4 color;

uniform sampler2D sprite;

void main()
{
    color = (texture(sprite, TexCoords) * ParticleColor);
}  
```
# Resources
* [Particles/Instancing tutorial](http://www.opengl-tutorial.org/intermediate-tutorials/billboards-particles/particles-instancing/)
* [LearnOpenGL Particles  Tutorial](https://learnopengl.com/In-Practice/2D-Game/Particles)