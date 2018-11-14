### Description
A style of non-photorealistic rendering suggesting the hand-drawn appearance of a comic or cartoon.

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

### Examples of cel-shaded graphics
![Jet Set Radio, 2000 by Smilebit (SEGA)](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/jetsetradio_550661.png)
Jet Set Radio, 2000 by Smilebit (SEGA) (source: GameReactor - https://www.gamereactor.eu/images/?textid=46341&id=550661 Accessed: 14/11/2018)
![Okami, 2005 by Clover Studios (Capcom)](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/Okami_HD_screens01_png_jpgcopy-FINAL.jpg)
Okami, 2005 by Clover Studios (Capcom) (source: Wired - https://www.wired.com/story/okami-hd-review/ Accessed: 14/11/2018)

### Resources
* [Cel shading code example.](http://sunandblackcat.com/tipFullView.php?l=eng&topicid=15)
* [Cel Shading tutorial.](http://nehe.gamedev.net/tutorial/cel_shading/25001/)
* [Toon Shader](http://www.lighthouse3d.com/tutorials/glsl-12-tutorial/toon-shader-version-ii/)