# Overview
Modern realistic games demand shadowing effects. Rendered shadows have been around since the PS2 era, and with the streamlining of the shading pipeline, have advanced significantly in accuracy and speed. Today shadows are a regular and relatively inexpensive feature of game graphics.

## Shadow volumes
Some games in the PS2 era, such as *Doom 3* [2], used **shadow volumes** for shadow rendering.

Shadow volumes are invisible, closed entities which reflect the projection of a light-occluding object into infinity. For example, a point light next to a 3D box would cast a long frustum-shaped box within which everything is shaded from that specific light. This is created during a separate render pass, generating a depth stencil. When the real objects are finally rendered, this depth stencil is compared with each fragment's rendered depth to determine whether it is being shaded or not [3]

Shadow volume rendering is still be used today for point lights, as point lights have a 360-degree range making them suboptimal for shadow mapping.

## Shadow mapping
Shadow mapping is currently one of the main ways of creating shadows [4]. It is used primarily for directional lights, such as the sun.

Shadow mapping is performed by rendering a scene from the perspective of the light, but only into its depth buffer. Then, during the final rendering pass, the physical position of each pixel (x, y, and depth), from the camera's perspective, can be *transformed* into the equivalent position on the light's perspective. If the light's depth buffer has a closer pixel in that position, compared to the transformed pixel from the camera's view, then the pixel is shadowed [4].

Psuedocode:
```cpp
// first pass, CPU
switchToLightDepthBuffer();
switchPerspective(lightPerspective);
renderScene(depthOnly);

// second pass, CPU
switchToViewBuffer();
switchPerspective(cameraPerspective);
setShaderMatrix("convertCamPixelToLightPixel", cameraPerspective.invert() * lightPerspective());
setShaderTexture(texture0, lightDepthBuffer);
renderScene(all);

// Second pass, pixel shader, GPU
uniform mat4 convertCamPixelToLightPixel; // matrix for converting viewed pixel to light pixel

void main(in vec3 pixelLocation, in vec3 pixelColour) {
    vec3 shadowMapPosition = convertCamPixelToLightPixel * pixelLocation;

    if (getTexturePixel(texture0, shadowMapPosition).depth < pixelLocation.depth) {
        return shadowColour;
    } else {
        return pixelColour;
    }
}
```

### Examples
![Advanced Shadow rendering](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/shadow.png)  
_Sonic Forces, Sonic Team (SEGA), 2017 (Source: [1])_  
An example of Shadow rendering, used to render Shadow and his shadow. This effect is most likely achieved through **Shadow mapping**, which, on top of having a good sense of direction, should help Shadow find the goal ring.  

![Shadow rendering](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/shadow_2.jpg)  
_Sonic Adventure 2, Sonic Team (SEGA), 2001, (Source: [5])_  
An older example of Shadow rendering. This effect was most likely achieved with **shadow volumes**, which could be why he's such a quiet hedgehog. Note the detached primitives in his shadow, likely the result of the projection of a highly simplified mesh attached to his limbs to reduce performance costs.  

### Resources
[1] https://www.gamewatcher.com/news/2017-19-09-shadow-the-hedgehog-is-the-fourth-playable-character-in-sonic-forces, accessed 16/11/2018  
[2] https://developer.nvidia.com/sites/all/modules/custom/gpugems/books/GPUGems/gpugems_ch09.html  
[3] http://ogldev.atspace.co.uk/www/tutorial40/tutorial40.html  
[4] http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/  
[5] http://selan.jbcomptech.com:81/ev0206/nexus.php?x=videogames&s=sonicadv2  

* OpenGL - [Shadow casting tutorial](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)  
* OpenGL - [Alternative shadow mapping tutorial](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/)  