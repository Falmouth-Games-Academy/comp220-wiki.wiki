# Overview
In a 3D, a _mesh_ is a representation of a 3D object using several reference points each with X, Y and Z components [1]. These points define the corners of the model, between which the surfaces can be rendered. It is, in short, the structure of a 3D model.

# Components
## Vertices
A vertex is a point in space that defines a corner of the mesh [2]. The position of this piont can be represented by a [[vector|vectors]]. For purposes of [[shading|Shaders]], vertices may also contain additional information such as colour and UV coordinates.

## Edges
An edge is a line between two surfaces [2]. Since these are typically invisible, they are often more useful in 3D mesh editing rather than rendering.

## Faces
A face is a surface on the mesh which joins three or more of its vertices together [2]. To define which vertices to join together, indices are often used [3].

# References
[1] https://whatis.techtarget.com/definition/3D-mesh  
[2] https://revisionmaths.com/gcse-maths/geometry-and-measures/3d-shapes  
[3] http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-9-vbo-indexing/  