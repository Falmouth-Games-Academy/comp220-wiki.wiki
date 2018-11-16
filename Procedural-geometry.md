<p float="left">
<img src="https://img00.deviantart.net/b94e/i/2010/211/a/f/dodecahedron___menger_sponge_by_krzysztofmarczak.png" width="400" height="400">

<img src="https://bp.io/fugu/old/gallery/fugu_plant.png" width="400" height="400">
</p>

# Procedural geometry
Procedural geometry generation is a method to automatically create a set of complex shape(s) using certain set of rules or algorithms. These rules are dependent on the plane of creation, if the plane exists only in 2 dimensions then the generation follows the rules of Euclidean Geometry made of 5 axioms and 5 postulates;

Axioms
<ol>
<li>Things which are equal to the same thing are also equal to one another.</li>
<li>If equals are added to equals, the whole are equal.</li>
<li>If equals be subtracted from equals, the remainders are equal.</li>
<li>Things which coincide with one another are equal to one another.</li>
<li>The whole is greater than the part.</li>
</ol>

Postulates
<ol>
<li>To draw a line from any point to any point.</li>
<li>To produce a finite straight line continuously in a straight line.</li>
<li>To describe a circle with any center and distance.</li>
<li>That all right angles are equal to one another.</li>
<li>That, if a straight line falling on two straight lines make the interior angles on the same side less than two right angles, the two straight lines, if produced indefinitely, meet on that side of which are the angles less than the two right angles.</li>
</ol>
Euclid's work is laid out in "The Elements" a book that works through each of his axioms and postulates. The issue with Euclidian geometry is that is cannot function in a curved plane, this is why Euclidian geometry cannot work in 3D procedural geometry. 

# One of the most common examples is Fractal generation of procedural geometry. This is the generation of things such as mandelbrot's.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR40Z0YVni3ZaIOE5RI3QntK8feRKF7c51J4E2z9Ueh9RSTU70uMA)
![](https://cp4space.files.wordpress.com/2013/05/tetrahedron.png)

**Sierpinski triangle** for example, is a triangle fractal. It is formed by a set of simple rules: you create a triangle, then draw a triangle hole inside it from the center points of each of its side, then repeat the same procedure for the resulting triangles. If you do this for infinite number of times, a beautiful-looking Sierpinski triangle will be formed.


You can make fractal in 3D space as well. Common example is the **Menger sponge**. The rules are: you create a cube, then divide every faces of the cube into 9 squares (this will sub-divide the cube into 27 smaller pieces), remove the small cube on the center each face, remove the cube at the very center of the sphere too, and repeat the same procedure for the remaining cubes.
  

# How this relates to my project
Procedural geometry is central to my project, as my 3D scene will contain morphing 3D shapes that the user can interact with. I am very interested in using pure geometric shapes that reflect forms and patterns found in the natural world, rather than artist interpretations. 

![](https://en.wikipedia.org/wiki/Sierpinski_triangle#/media/File:Random_Sierpinski_Triangle_animation.gif)

# Resources
[Implementation of a sierpinski triangle](http://www.oftenpaper.net/)  
[Procedural geometry tutorial](http://horde3d.org/wiki/index.php5?title=Procedurally_generated_geometry_tutorial)  




