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
The general sequence for a particle emitter is as follows:  

* Create a list of particles.
* Each frame, create new particles and update already existing ones.
* This will include moving particles, changing their colour and killing ones that have reached the end of their life.
* Repeat this for the duration of the effect.

```C++
GLuint num_new_particles = 2; //Number of new particles to make each update

// Add new particles
for (GLuint i = 0; i < num_new_particles; ++i)
{
    CreateNewParticle(); //Create a new particle
}

// Update all particles
for (GLuint i = 0; i < num_particles; ++i)
{
    Particle p = particles[i];
    p.Life -= deltaTime; // reduce life

    //If particle is alive, then update it
    if (p.Life > 0.0f)
    {	
        p.Position -= p.Velocity * deltaTime; //Update Position
        p.Color.a -= deltaTime * 2.5; //Update colour (in this example, the transparency)
    }
}  
```

[Source](https://learnopengl.com/In-Practice/2D-Game/Particles)

## Considerations
If new particles are continually created, there will be thousands of instantiations over the duration of the particle system, which is a highly inefficient method. To fix this, particles that die can be deactivated, rather than destroyed, and then re-enabled when a new particle is needed. This means that there are only ever a (relatively) small number of particles which are constantly reused.

```C++
GLuint nr_new_particles = 2;

// Add new particles
for (GLuint i = 0; i < nr_new_particles; ++i)
{
    int unusedParticle = FirstUnusedParticle(); //This time, when we need to make a new particle, we find the first dead 
                                                //particle.

    RespawnParticle(particles[unusedParticle]); //We then respawn the first dead particle.
}

GLuint lastUsedParticle = 0; //The last particle that was re-used.

//Get the first particle that is not in use.
GLuint FirstUnusedParticle() 
{
    // Search from last used particle, this will usually return almost instantly
    for (GLuint i = lastUsedParticle; i < nr_particles; ++i)
    {
        //If the particle is dead it can be reused.
        if (particles[i].Life <= 0.0f)
        {
            lastUsedParticle = i;
            return i;
        }
    }

    return 0; //If we reach this point, no particle has been found. A linear search could be added to double check after 
              //checking from the last used particle   
}

//Take a particle and respawn it with new values for it's attributes.
void RespawnParticle(Particle particle)
{
    particle.Position = newPosition;
    particle.Color = newColour;
    particle.Life = newLife;
    particle.Velocity = newVelocity;
}  

```

[Source](https://learnopengl.com/In-Practice/2D-Game/Particles)  
Note: The Update function does not need to change.

## Code Examples
https://learnopengl.com/In-Practice/2D-Game/Particles
The following website has many code examples some are below

### Particle Attributes

```C++
struct Particle 
{
    glm::vec2 Position, Velocity;
    glm::vec4 Color;
    GLfloat Life;
  
    Particle() 
      : Position(0.0f), Velocity(0.0f), Color(1.0f), Life(0.0f) { }
};    
```

### Rendering shaders

```C++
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

### Fragment Shader

```C++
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