# Overview
Lighting is simulated in many different ways in 3D graphics. Due to the complexity of actually tracking every possible light ray (a technique called _raytracing_), most games use a combination of techniques which, while technically not accurate, can achieve realistic aesthetics.  

# Traditional types of light in rendering
## Ambient
An ambient light is the default state of lighting in the scene. In essence, it is the 'minimal brightness' of the surfaces in the scene which defines the dark shades of objects.

To light objects with an ambient light, a [[vertex shader|Vertex Shaders]] simply multiplies its colour components by the light colour.

## Directional
A directional light is a light with a direction and often no position. In addition to the ambient light which defines the darkest shade, the directional light is often the main light by which the objects in the scene are lit. In daylight, it can be thought of as a sun.  

To light objects with a directional light, a vertex shader compares the normal of the object's surface with the direction of the light (traditionally using the _dot product_ of these vectors). The surface is brightened depending on how much the vectors oppose each other.

## Point
Point lights are usually defined by a point, radius and colour. A shader can test the distance of the vertex from this light, lighting it using the inverse square law d = I/(d*d), where _I_ is the intensity of the light and _d_ is the distance of the vertex or fragment from the light.

# Example
## Shader with ambient and directional lighting
```cpp
layout(location = 0) in vec3 vertexPos;
layout(location = 1) in vec3 vertexNormal;

out vec3 fragColour;

uniform mat4 matWorld;    // the global transformation matrix
uniform mat4 matViewProj; // the global view matrix

uniform vec3 ambientLightColour;
uniform vec3 directionalLightDirection;
uniform vec3 directionalLightColour;

void main()
{
	// Pass the projected position to the fragment shader
	gl_Position =  matViewProj * matWorld * vec4(vertexPos, 1); // matrix needs to be multiplied from the left?

	// Use directional light + ambient light
	float lightFactor = clamp(1.0f - dot(matWorld * vec4(vertexNormal, 0.0f), vec4(directionalLightDirection, 0.0f)), 0.0f, 1.0f);

	// Pass the lit colour to the fragment shdaer
	fragColour = vertexColour * ambientLightColour + (directionalLightColour * lightFactor);
}
```