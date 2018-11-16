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

![Particle Gif](https://cdn.tutsplus.com/gamedev/authors/daniel-church/preview.gif)

## Method


## Considerations


# Resources
* [Particles/Instancing tutorial](http://www.opengl-tutorial.org/intermediate-tutorials/billboards-particles/particles-instancing/)
* [LearnOpenGL Particles  Tutorial](https://learnopengl.com/In-Practice/2D-Game/Particles)