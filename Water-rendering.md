# General
Water is hard to render, but there are some simple code examples for this. The example I give will be rendered with GLSL. It uses sine calculations - basically math. Here is the code example:
https://jayconrod.com/posts/34/water-simulation-in-glsl

Evan Wallace has a web OpenGL demo of water which covers buoyancy/physics interaction between a ball and the water, refracted light when viewing the submerged ball and light reflections off the surface of the water. The code is available on Github - https://github.com/evanw/webgl-water

# Reflections
There's a good thread on how you could go about creating reflections in OpenGL [here](https://www.opengl.org/archives/resources/code/samples/mjktips/TimHall_Reflections.txt) and [here](https://www.opengl.org/archives/resources/code/samples/mjktips/Reflect.html). A simple reflection would be one on the floor where the floor is 0 on the z-axis as then you would just negate all models which you want to be reflected. Also, you might have to reverse the order in which OpenGL reads polygons as back facing polygons won't be drawn and reflection could cause you to only want to see back facing and not front facing. It all gets a lot more complicated when the reflection can be drawn anywhere. However, this won't work with water as it has an uneven surface, but this can be circumvented by rendering it to a texture then working out which parts should be rendered where.

# Resources
### Web OpenGL demo
https://medium.com/@evanwallace/rendering-realtime-caustics-in-webgl-2a99a29a0b2c
### Water reflections in OpenGL
http://ivanleben.blogspot.com/2008/03/water-reflections-with-opengl.html
## GDC
### VR Water

https://www-gdcvault-com.ezproxy.falmouth.ac.uk/play/1025500/Water-Simulation-and-Rendering-in

### World of Warships water

https://www-gdcvault-com.ezproxy.falmouth.ac.uk/play/1025312/-World-of-Warships-Technical

### Far Cry 5 water rendering

https://www-gdcvault-com.ezproxy.falmouth.ac.uk/play/1025033/Advanced-Graphics-Techniques-Tutorial-Water

## ACM

### Large-scale water simulation based on spherical projected grid (SPG)

https://dl-acm-org.ezproxy.falmouth.ac.uk/citation.cfm?id=2669002

### Large-scale interactive water simulation with directional waves

https://dl-acm-org.ezproxy.falmouth.ac.uk/citation.cfm?id=3098916