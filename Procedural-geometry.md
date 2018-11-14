
**# Procedural geometry**

![Example](http://paulbourke.net/papers/joc2013/figure1.png)

Procedural geometry generation is a method to automatically create a set of complex shape(s) using certain set of rules or algorithms. One of the most common example is Fractal generation.


**Sierpinski triangle** for example, is a triangle fractal. It is formed by a set of simple rules: you create a triangle, then draw a triangle hole inside it from the center points of each of its side, then repeat the same procedure for the resulting triangles. If you do this for infinite number of times, a beautiful-looking Sierpinski triangle will be formed.


You can make fractal in 3D space as well. Common example is the **Menger sponge**. The rules are: you create a cube, then divide every faces of the cube into 9 squares (this will sub-divide the cube into 27 smaller pieces), remove the small cube on the center each face, remove the cube at the very center of the sphere too, and repeat the same procedure for the remaining cubes.
  



Another famous example that has some physical resemblances to the nature is the Koch snowflake, as shown in figure below. I'll leave it to you to figure out the rules to achieve such shape.

![](https://en.wikipedia.org/wiki/Sierpinski_triangle#/media/File:Random_Sierpinski_Triangle_animation.gif)
              
**## Implementation of a sierpinski triangle**

[http://www.oftenpaper.net/sierpinski.htm](Tutorial for creating sierpinski triangles)



















Resource for morph targets 
https://www.youtube.com/watch?v=AXba8B739mg


http://horde3d.org/wiki/index.php5?title=Procedurally_generated_geometry_tutorial


research 
http://genekogan.com/code/p5js-perlin-noise/

glsl sandbox.com (please research)