# Description
The tutorials linked in the resources cover how one could go about creating a game engine.

# Examples
Example from Game Programming Patterns: Game Loop. Shows how you can handle variable frame rate.
```double previous = getCurrentTime();
double lag = 0.0;
while (true)
{
  double current = getCurrentTime();
  double elapsed = current - previous;
  previous = current;
  lag += elapsed;

  processInput();

  while (lag >= MS_PER_UPDATE)
  {
    update();
    lag -= MS_PER_UPDATE;
  }

  render();
}
```

# Resources
[Game Programming Patterns: Game Loop](http://gameprogrammingpatterns.com/game-loop.html)

[CREATE A GAME ENGINE: PART I SHADER MANAGER](http://in2gpu.com/2015/02/25/create-a-game-engine-part-i-shader-manager/)

[CREATE A GAME ENGINE: PART II PREPARING OPENGL](http://in2gpu.com/2015/02/27/create-a-game-engine-part-ii-preparing-opengl/)

[CREATE A GAME ENGINE: PART III GLUT](http://in2gpu.com/2015/03/02/create-a-game-engine-part-iii-glut/)

[CREATE A GAME ENGINE: PART IV SCENE MANAGER](http://in2gpu.com/2015/03/04/create-a-game-engine-part-iv-scene-manager/)

[CREATE A GAME ENGINE: PART V RENDERING](http://in2gpu.com/2015/03/06/create-a-game-engine-part-v-rendering/)