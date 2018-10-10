# Description
The tutorials linked in the resources cover how one could go about creating a game engine.

# Examples
Example from Game Programming Patterns: Game Loop. Shows how you can handle variable frame rate.
```cpp double previous = getCurrentTime();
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

To get the current time in milliseconds you use the [chrono library](http://www.cplusplus.com/reference/chrono/high_resolution_clock/now/).

### Example using milliseconds in C++ with chrono and doubles.
```cpp
#include <chrono>

std::chrono::high_resolution_clock::time_point current = std::chrono::high_resolution_clock::now();
double elapsed = std::chrono::duration<double, std::nano>(current - previous).count();
std::chrono::high_resolution_clock::time_point previous = current;
```
Elapsed is a double so can be used as an offset like in the game loop example.

# Resources
[Game Programming Patterns: Game Loop](http://gameprogrammingpatterns.com/game-loop.html)

[CREATE A GAME ENGINE: PART I SHADER MANAGER](http://in2gpu.com/2015/02/25/create-a-game-engine-part-i-shader-manager/)

[CREATE A GAME ENGINE: PART II PREPARING OPENGL](http://in2gpu.com/2015/02/27/create-a-game-engine-part-ii-preparing-opengl/)

[CREATE A GAME ENGINE: PART III GLUT](http://in2gpu.com/2015/03/02/create-a-game-engine-part-iii-glut/)

[CREATE A GAME ENGINE: PART IV SCENE MANAGER](http://in2gpu.com/2015/03/04/create-a-game-engine-part-iv-scene-manager/)

[CREATE A GAME ENGINE: PART V RENDERING](http://in2gpu.com/2015/03/06/create-a-game-engine-part-v-rendering/)