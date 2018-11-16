### Description
Cel shading (also known as toon shading) is a style of non-photorealistic rendering suggesting the hand-drawn appearance of a comic or cartoon.

Conventional (smooth) lighting values are calculated for each pixel and then quantized to a small number of discrete shades to create the characteristic flat look – where the shadows and highlights appear as blocks of color rather than being mixed smoothly.

The first video game to make use of cel-shading, was SEGA’s Jet Set Radio, released for the Dreamcast in June of 2000.
Since then over 250 video games rendered in cel-shading style have been released including several notable modern games like those in the Borderlands series, the Ōkami series, as well as The Legend of Zelda: The Wind Waker.

### Shader samples
Vertex Shader:
```cpp
varying vec3 normal;

void main()
{
	normal = gl_Normal;
	gl_Position = ftransform();

}
```
Fragment Shader:
```cpp
uniform vec3 lightDir;
varying vec3 normal;

void main()
{
	float intensity;
	vec4 color;
	intensity = dot(lightDir,normalize(normal));

	if (intensity > 0.95)
		color = vec4(1.0,0.5,0.5,1.0);
	else if (intensity > 0.5)
		color = vec4(0.6,0.3,0.3,1.0);
	else if (intensity > 0.25)
		color = vec4(0.4,0.2,0.2,1.0);
	else
		color = vec4(0.2,0.1,0.1,1.0);
	gl_FragColor = color;

}
```

### Silhouette Rendering
To easily create a silhouette render you need to create an enlarged mesh. To do this we can use a shader to thats assigns a constant colour of the silhouette, and moves each vertex along the normal by the size of the required silhouette. Allow only back face rendering of this mesh.

Below is a quick example of vertex and frag shaders for this technique.
```cpp
//////////////////////////////////
// VERTEX SHADER /////////////////
#version 330

// vertex attributes layout(location = 0) in vec3 i_position;
layout(location = 1) in vec3 i_normal;

uniform mat4 u_mvp_mat; // model-view-projection matrix

uniform float u_offset1; // offset along normal

void main(void){
   vec4 tPos   = vec4(i_position + i_normal * u_offset1, 1.0);
   gl_Position	= u_mvp_mat * tPos;
}

//////////////////////////////////
// FRAGMENT SHADER ///////////////
#version 330

uniform vec3 u_color1;

layout(location = 0) out vec4 o_FragColor;

void main(void){
   o_FragColor = vec4(u_color1, 1.0);
}
```
_Vertex/Fragment Shader (source: http://sunandblackcat.com/tipFullView.php?l=eng&topicid=15 Accessed: 16/11/2018)_  


### Examples of cel-shaded graphics
#### Jet Set Radio
![Jet Set Radio, 2000 by Smilebit (SEGA)](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/jetsetradio_550661.png)  
_Jet Set Radio, 2000 by Smilebit (SEGA) (source: GameReactor - https://www.gamereactor.eu/images/?textid=46341&id=550661 Accessed: 14/11/2018)_  

_Jet Set Radio_ is distinctive for being the first game using cel shading. Thin outlines are rendered around the characters but not the environment, and lighting is quantised to only two shades per surface.  

The outlines are possibly achieved by rendering a slightly enlarged, black copy of the model over it. Inverse backface culling ignores the front polygons, so that the main model isn't obscured. Since the black model is slightly enlarged, this creates an appearance of an outline around the model.

![Okami, 2005 by Clover Studios (Capcom)](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/Okami_HD_screens01_png_jpgcopy-FINAL.jpg)
_Okami, 2005 by Clover Studios (Capcom) (source: Wired - https://www.wired.com/story/okami-hd-review/ Accessed: 14/11/2018)_  

_Okami_ is similar, except the outlines are much larger and cover not only the characters, but the environment as well. The slightly jagged effect of the outlines is most likely achieved by randomising the expansion of each vertex in the black model. This could be done by adding the [[normal|Normals]] vector multiplied by a random magnitude, effectively 'stretching' it out by an amount.  


### Comic Book Style Cel Shading
![Spider-man Ultimate](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/SpiderMan.jpg)
(Source:https://aminoapps.com/c/spider-amino/page/item/ultimate-spider-man-2005/G5Yk_mjjFVIJnl64Qkd4xKnoXmE6p76Yvpv)

Games such as Spider-man Ultimate used cel shading, but did it in a comic book style which fitted the game better other spider man games have used cel shading like Spider-man Unlimited  , both of these games used cel shading but have a comic book style to it such as sharp outlines and block coloring.

![Spider-man Unlimited](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/spidermanunlimited02.jpg)
(Source:http://crazyelbows.blogspot.com/p/game-projects.html)

Another game that had cel shading was Afro Samurai that was based on the anime which used cel shading but in an anime style which was quite unique when the game released in 2009, another game was planned to be released epsiodically but was cancelled due to bad fan reception. 

![Afro Samurai](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/AfroSamurai.jpg)
(Source:https://downloadgameps3.com/afro-samurai-ps3-iso/)
  
Comic Book Style Cel Shading Unity Example - https://www.reddit.com/r/Unity3D/comments/817our/old_school_comic_book_style_toon_shader/
### Resources
* [Cel shading code example.](http://sunandblackcat.com/tipFullView.php?l=eng&topicid=15)
* [Cel Shading tutorial.](http://nehe.gamedev.net/tutorial/cel_shading/25001/)
* [Toon Shader](http://www.lighthouse3d.com/tutorials/glsl-12-tutorial/toon-shader-version-ii/)

### See also
- [[Fragment Shader|Fragment Shaders]]
- [[Vertex Shader|Vertex Shaders]]
- [[Shaders|Shaders]]