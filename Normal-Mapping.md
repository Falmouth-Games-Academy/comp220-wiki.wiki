# Normal Mapping

Normal Mapping is a technique used to 'fake' extra detail (such as bumps and cracks) displayed upon a 3D object. It is often used to enhance the appearance of low-polygon 3D models.

Normal maps work by effecting the way light is calculated in relation to the object with a Normal map applied, this is achieved by modifying the surface [[Normals]]. Each pixel in a Normal Map (referred to as a Texel) represents a deviation in surface normal direction away from the 'True' surface normal direction of the polygon.

![Joystick](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/BumpShadingDiagram.png)
(Source: https://docs.unity3d.com/Manual/StandardShaderMaterialParameterNormalMap.html)

