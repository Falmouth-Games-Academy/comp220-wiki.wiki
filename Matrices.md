# Introduction
A matrix (plural: _matrices_) is a multi-dimensional grid. In rendering, these are often used to refer to two-dimensional grids of numbers that represent 3D or 2D transformations. This is called a _transformation matrix_.

# Usages
In 3D rendering, 4x4 matrices are often used to represent transformations, enabling translations, scales, shears, and more to be combined into a neat grid of numbers. The rows of numbers represent the X, Y and Z axes of the destination coordinate space.

# How they work
Matrices are organised in the following format [1]:

```
(x) (y) (z) (w)
m11 m12 m13 m14
m21 m22 m23 m24
m31 m32 m33 m34
m41 m42 m43 m44
```

The values of matrices are often referenced in the format [row][column]. To transform any vector by the matrix, this formula is used:

```
out.x = in.x * m11 + in.y * m21 + in.z * m31 + in.w * m41
out.y = in.x * m12 + in.y * m22 + in.z * m32 + in.w * m42
out.z = in.x * m13 + in.y * m23 + in.z * m33 + in.w * m43
out.w = in.x * m14 + in.y * m24 + in.z * m34 + in.w * m44
```

The layout of these multiplications means that each axis holds some combination. Except when performing projections, w is often simply defined as 1. This enables the fourth row of the matrix to be used for translations (a constant change in overall position).

# The identity matrix
The identity matrix is a matrix that holds no change in coordinates at all [2]. In other words, if a vector is transformed by an identity matrix, the X, Y and Z coordinates are set to themselves. Using the formula above, it is relatively easy to determine what this matrix will look like:

```
    mx1 mx2 mx3 mx4
m1x  1   0   0   0
m2x  0   1   0   0
m3x  0   0   1   0
m4x  0   0   0   1
```

When this transformation is applied to a vector, it results in every axis becoming itself * 1 (plus a lot of zeros, which have no effect). This is why the identity matrix has no transforming effects.

# References
[1] http://www.codinglabs.net/article_world_view_projection_matrix.aspx  
[2] http://www.sharetechnote.com/html/EngMath_Matrix_AffineMapping.html#Identity  