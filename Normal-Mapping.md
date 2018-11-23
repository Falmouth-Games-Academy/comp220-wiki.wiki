Normal Mapping is a technique used to 'fake' extra detail (such as bumps and cracks) displayed upon a 3D object. It is often used to enhance the appearance of low-polygon 3D models.

Normal maps work by effecting the way light is calculated in relation to the object with a Normal map applied, this is achieved by modifying the surface [[Normals]]. Each pixel in a Normal Map (referred to as a Texel) represents a deviation in surface normal direction away from the 'True' surface normal direction of the polygon.

![Joystick](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/BumpShadingDiagram.png)
(Source: https://docs.unity3d.com/Manual/StandardShaderMaterialParameterNormalMap.html)

In the diagram above, the black lines represent the faces of a Low-Poly 3D model. The green line represents how the 3D model is perceived once an example normal map is applied, each orange arrow protruding from the green line represents a single texel slice of the example normal map.

The coloured boxes below show each texel slice of the normal map, with the protruding orange lines showing how each colour deviates a normal on the original 3D object.