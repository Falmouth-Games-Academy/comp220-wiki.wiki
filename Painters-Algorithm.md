# Painters Algorithm
## Usage
Painters Algorithm is used when rendering objects to the screen. Painters Algorithm is a sorting algorithm based on object depth in back to front order. Painters will sort a list before objects are rendered to stop objects in the rear of a scene from being rendered over the objects in the front.

## Issues
Painters algorithm is only good at deciding if an object is in front of or behind another object, it cannot handle objects that are the same depth or intersect with one another. Painters Algorithm often requires re-ordering due to issues with the sort.

## References
https://www.siggraph.org/education/materials/HyperGraph/scanline/visibility/painter.htm
http://www.cs.umd.edu/~djacobs/CMSC427/VisibilityNonDiscrete.pdf
https://www.cs.helsinki.fi/group/goa/render/piilopinnat/painters.html
https://www.youtube.com/watch?v=Fd5T8mF9zsc&feature=youtu.be