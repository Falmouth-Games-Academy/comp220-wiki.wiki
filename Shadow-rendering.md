**Louis** wants to do shadows!
# Shadow rendering techniques
[image?]
Modern realistic games demand shadowing effects. Rendered shadows have been around since the PS2 era [cite], and with the streamlining of the shading pipeline, have advanced significantly in accuracy and speed. Today shadows are a regular and relatively inexpensive feature of game graphics.

## Shadow volumes
(needs sources)
Some games in the PS2 era, such as *Doom 3* and the hit *Ratchet & Clank* titles, used **shadow volumes** for shadow rendering.

Shadow volumes are invisible, closed entities which reflect the projection of a light-occluding object into infinity. For example, a point light next to a 3D box would cast a long frustum-shaped box within which everything is shaded from that specific light. This is created during a separate render pass, generating a depth stencil. When the real objects are finally rendered, this depth stencil is compared with each fragment's rendered depth to determine whether it is being shaded or not.
[figure]

Shadow volume rendering is still be used today for point lights, as point lights have a 360-degree range making them suboptimal for shadow mapping.

## Shadow mapping
Shadow mapping is one of the most popular shadowing techniques in gaming. It is used primarily for directional lights, such as the sun.

Shadow mapping is performed by rendering a scene from the perspective of the light, but only into its depth buffer. Then, during the final rendering pass, the physical position of each pixel (x, y, and depth), from the camera's perspective, can be *transformed* into the equivalent position on the light's perspective. If the light's depth buffer has a closer pixel in that position, compared to the transformed pixel from the camera's view, then the pixel is shadowed.
[figure]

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

### Resources
* OpenGL - [Shadow casting tutorial](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)
* OpenGL - [Alternative shadow mapping tutorial](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/)
* Shadow volumes - [Doom 3](https://developer.nvidia.com/sites/all/modules/custom/gpugems/books/GPUGems/gpugems_ch09.html)
* [Shadow volume tutorial](http://ogldev.atspace.co.uk/www/tutorial40/tutorial40.html)