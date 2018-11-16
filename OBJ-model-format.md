### Description
An OBJ file is a geometry definition file that is used to represent a 3D model. Loading the file into your openGL application allows the data to then be read and used for the creation of models.

Other types of geometry definition files can be used in openGL but this page looks specifically at OBJ files. 

### Example OBJ file
Below is an example of what an OBJ file looks like if its opened in a text reader.
```cpp
# Blender3D v249 OBJ File: untitled.blend
# www.blender3d.org
mtllib cube.mtl
v 1.000000 -1.000000 -1.000000
v 1.000000 -1.000000 1.000000
v -1.000000 -1.000000 1.000000
v -1.000000 -1.000000 -1.000000
v 1.000000 1.000000 -1.000000
v 0.999999 1.000000 1.000001
v -1.000000 1.000000 1.000000
v -1.000000 1.000000 -1.000000
vt 0.748573 0.750412
vt 0.749279 0.501284
vt 0.999110 0.501077
vt 0.999455 0.750380
vt 0.250471 0.500702
vt 0.249682 0.749677
vt 0.001085 0.750380
vt 0.001517 0.499994
vt 0.499422 0.500239
vt 0.500149 0.750166
vt 0.748355 0.998230
vt 0.500193 0.998728
vt 0.498993 0.250415
vt 0.748953 0.250920
vn 0.000000 0.000000 -1.000000
vn -1.000000 -0.000000 -0.000000
vn -0.000000 -0.000000 1.000000
vn -0.000001 0.000000 1.000000
vn 1.000000 -0.000000 0.000000
vn 1.000000 0.000000 0.000001
vn 0.000000 1.000000 -0.000000
vn -0.000000 -1.000000 0.000000
usemtl Material_ray.png
s off
f 5/1/1 1/2/1 4/3/1
f 5/1/1 4/3/1 8/4/1
f 3/5/2 7/6/2 8/7/2
f 3/5/2 8/7/2 4/8/2
f 2/9/3 6/10/3 3/5/3
f 6/10/4 7/6/4 3/5/4
f 1/2/5 5/1/5 2/9/5
f 5/1/6 6/10/6 2/9/6
f 5/1/7 8/11/7 6/10/7
f 8/11/7 7/12/7 6/10/7
f 1/2/8 2/9/8 3/13/8
f 1/2/8 3/13/8 4/14/8
```
_Blender Object File (source: http://www.opengl-tutorial.org/beginners-tutorials/tutorial-7-model-loading/#example-obj-file Accessed: 16/11/2018)_   

Let's take a quick look at what the different lines represent.
* lines starting with # are comments
* usemtl and mtllib describe the look of the model
* o introduces a new object
* v introduces a vertex
* vt introduces a texture coordinate of one vertex
* vn introduces a normal
* f introduces a face, using vertex indices, starting at 1

To create a basic model without textures we will need to make multiple arrays to hold the vertices, the elements and the normals.

### Loading and Reading
Here you can see a very basic example of loading an OBJ file and storing the values into arrays.
```cpp
/* filename will be the destination of the file to load. vertices, normals and elements are all locations for the data
from the file to be stored, these use reference locations.*/
void load_obj(const char* filename, vector<glm::vec4> &vertices, vector<glm::vec3> &normals, vector<GLushort> &elements)
{
    // if the file can't be read output error and exit function
    ifstream in(filename, ios::in);
    if (!in)
    {
        cerr << "Cannot open " << filename << endl; exit(1);
    }

    string line; // create a variable to store the data as a string

    /* Extracts the data from stream into string until all lines complete. Checks the data type of the line set in 
the OBJ file then stores the data in that line to the relevant array. */
    while (getline(in, line))
    {
        if (line.substr(0,2) == "v ")
        {
            istringstream s(line.substr(2));
            glm::vec4 v; s >> v.x; s >> v.y; s >> v.z; v.w = 1.0f;
            vertices.push_back(v);
        }
        else if (line.substr(0,2) == "f ")
        {
            istringstream s(line.substr(2));
            GLushort a,b,c;
            s >> a; s >> b; s >> c;
            a--; b--; c--;
           elements.push_back(a); elements.push_back(b); elements.push_back(c);
        }
        else if (line[0] == '#')
        {
            // we ignore this line
        }
        else
        {
            // we ignore this line
        }
    }

    normals.resize(vertices.size(), glm::vec3(0.0, 0.0, 0.0)); // Resize the normals array to match the populated 
                                                               // vertices array size

    /* loop through the elements array with a jump of 3 each time. 3 is used to step over the 3 sections of data 
that are stored in the normals on each loop.  */
    for (int i = 0; i < elements.size(); i+=3) 
    {
        GLushort ia = elements[i];
        GLushort ib = elements[i+1];
        GLushort ic = elements[i+2];
        glm::vec3 normal = glm::normalize(glm::cross(
        glm::vec3(vertices[ib]) - glm::vec3(vertices[ia]),
        glm::vec3(vertices[ic]) - glm::vec3(vertices[ia])));
        normals[ia] = normals[ib] = normals[ic] = normal;
    }
}
```
_Loading OBJ Example (source: http://www.opengl-tutorial.org/beginners-tutorials/tutorial-7-model-loading/#example-obj-file Accessed: 16/11/2018) Comments added by this page's creator_  

With this function created we can now load in a model, this example assumes the model is called model.obj.

```cpp
  vector<glm::vec4> model_vertices;
  vector<glm::vec3> model_normals;
  vector<GLushort> model_elements;
  [...]
  load_obj("model.obj", model_vertices, model_normals, model_elements);
```
We now have our arrays populated with the model data.
These arrays can be sent to openGL using the GL_ARRAY_BUFFER and GL_ELEMENT_ARRAY_BUFFER.

This page has taken the information from the two resource pages below and worked them into a hopefully more fitting guide to loading an obj file.

### Resources
* [OpenGL Tutorial](http://www.opengl-tutorial.org/beginners-tutorials/tutorial-7-model-loading/)
* [WikiBooks Tutorial](https://en.wikibooks.org/wiki/OpenGL_Programming/Modern_OpenGL_Tutorial_Load_OBJ)