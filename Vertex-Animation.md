# Overview
Vertex animation is a type of animation that involves changes in vertex positions to achieve movement and transformations. It is distinctive from [[skeletal animation|Skeletal animation or deformation]] in the way that it does not use bones to manipulate the vertex positions. It is usually achieved in a [[vertex shader|Vertex Shaders]].

## Pros
* Vertex animation can use pre-processed vertex positions from design applications, such as Maya, which can generate very accurate and realistic animation poses.
* Vertex animation can be used to morph one object into another, an effect that is harder to achieve with skeletal animation.

## Cons
* Vertex animation requires a lot of memory, as the positions of each vertex must be stored; contrast to skeletal animation, which only requires the poses of each bone. With high-poly characters, it is not practical to use vertex animation exclusively due to the memory footprint.
* Vertex animation usually uses linear interpolation between keyframes. This means, for example, that an arm being blended between a backward state and forward state will distort as it moves, as the vertices on the hand are being moved in a straight line instead of a spherical one.

# Example of vertex animation
Todo!

# History
Vertex animation was often used in PS1-era games, as it involved less processing than skeletal animation. Skeletal animation would be used by the developers to create the animation, and the keyframes would be baked down to highly compressed vertex position data.  

# Resources
Vertex animation used in the Crash games: https://all-things-andy-gavin.com/2011/02/04/making-crash-bandicoot-part-3/ accessed 14/11/2018