### Parallax Displacement Mapping

## Introduction: 

Parallax Mapping (also known as offset mapping, Height mapping) is an evolution of the previous techniques of bump mapping and normal mapping.

Parallax mapping exploits the Parallax effect. 

The Parallax effect is a phenomenon caused by the displacement and difference of the apparent position of an object viewed in two different lines of sight.[2] 
To notice how the parallax effect Works, you can focus on an object, cover one of your eyes, and then slowly shift your hand from an eye to cover the other. You will notice that the object that you were following will that has moved slightly. The use of 2 fields of you allows any living being to triangulate the position of an object in view, archiving depth perception.

What Parallax mapping does is "_to displace at a point on the rendered polygon by a function of the view angle in tangent space (the angle relative to the surface normal) and the value of the height map at that point_".[1]

The steeper the angle that is created by the observer, the more the coordinates of the texture will be displaced, which gives the illusion of a change in depth as the view shifts.

## How it works in the game engine 
![](https://learnopengl.com/img/advanced-lighting/parallax_mapping_plane_height.png) [7]

The way we can recreate this effect in programming theory is to imagine a vertex that passes from our observer and  collides with the texture. The red line that passes on the flat surface is our height map. Point B represents the point in space where the view tangent passes on the eight map, while point A represents a point on our flat surface.
The way this effect is achieved is by transporting the texture coordinates from point A to point B.
## Programming Application 

In order to be able to recreate this effect, you should include in your project:
* a Diffuse Texture, which is the map that consolidates the texture of a map. [3]
* a Normal Map, which adds the points where the textures have indentation and bumps. [4]
* a Displacement Map, which will decide which part of the texture will rise up [5]

The illusion breaks if the lighting doesn't match the surface projected, and in order to avoid this, we use a combination of Height Maps and normal maps in order to maintain the light in position [6].

After you have implemented this kind of files, you can proceed with following this tutorial:  https://learnopengl.com/Advanced-Lighting/Parallax-Mapping

## References

* 1 ^ Wikipedia.Org, "_Parallax mapping_". [online resource] https://en.wikipedia.org/wiki/Parallax_mapping.
* 2 ^ Wikipedia.Org, "_Parallax_",[Online Resource] https://en.wikipedia.org/wiki/Parallax
* 3 ^ CryEngine.com, "_Diffuse maps_" by Andrew Stifter (2014). [Online Resource], https://docs.cryengine.com/display/SDKDOC2/Diffuse+Maps
* 4 ^ TeamTreeHouse, "_Understeanding Normal Maps_" by Nick Pettit (2015. [Online Resource], https://blog.teamtreehouse.com/understanding-normal-maps.
* 5 ^ Wikipedia.Org, "_Displacement Mapping_". [Online resource], https://en.wikipedia.org/wiki/Displacement_mapping
* 6 ^ LearnOpenGL.Com, "_Parallax Mapping_"]. [Online Resource], https://learnopengl.com/Advanced-Lighting/Parallax-Mapping
* 7 ^ "_Parallax calculation representation_". [Online Image], https://learnopengl.com/img/advanced-lighting/parallax_mapping_plane_height.png