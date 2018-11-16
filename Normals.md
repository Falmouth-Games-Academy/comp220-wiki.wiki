# Overview
## Meshes
In 3D meshes, a _normal_ is a vector pointing directly away from a surface [1]. In other words, it is _perpendicular_ to the surface.  

Normals are often used to calculate [[lighting]]. For example, if the normal vector of a light is the opposite to the normal vector of a surface, the surface is being maximally lit [2].

## Normalisation
To _normalise_ (_normalize_ in American English) a vector means to make its length 1 [3]. When a vector's length is 1, it can be referred to as a _unit vector_ [3]. Unit vectors are especially useful for functions that involve dot products, as the dot of two unit vectors will range from -1 to 1.  

Normalisation can be achieved by dividing each component of the vector by the length of the vector.  

**C++ normalisation example (3D vectors)**
```
Vector::Normalize() {
    // Get the length of the vector
    float length = sqrt(x * x + y * y + z * z);

    // Divide each axis by the length
    x /= length;
    y /= length;
    z /= length;
}
```

It is easy to change the length of a unit vector. For example, to make its length 5, you can simply multiply every component by 5. This makes unit vectors useful for gameplay logic; for example, acceleration, as you can easily choose how much you want to accelerate by.

# Resources
1. http://mathworld.wolfram.com/NormalVector.html
2. https://learnopengl.com/Lighting/Basic-Lighting
3. https://www.khanacademy.org/computing/computer-programming/programming-natural-simulations/programming-vectors/a/vector-magnitude-normalization
Guide to vectors and normals: http://sites.math.washington.edu/~king/coursedir/m445w04/notes/vector/normals-planes.html accessed: 14/11/2018