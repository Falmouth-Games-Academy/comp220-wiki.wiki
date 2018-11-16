### Introduction
Joystick controls for games are now expected in this day and age, below will be some coding examples and some game examples.

### Code Examples
http://lazyfoo.net/tutorials/SDL/19_gamepads_and_joysticks/index.php
The above link is to a tutorial which will go through how to code Joystick/Gamepad controls.

The tutorial starts with setting the data type for the SDL_Joystick.
```
//Game Controller 1 handler
SDL_Joystick* gGameController = NULL;
```
After setting the Data type next is initializing the joystick, if this is not done the controller will not work.
```
bool init()
{
    //Initialization flag
    bool success = true;

    //Initialize SDL
    if( SDL_Init( SDL_INIT_VIDEO | SDL_INIT_JOYSTICK ) < 0 )
    {
        printf( "SDL could not initialize! SDL Error: %s\n", SDL_GetError() );
        success = false;
    }
```
Next is seeing if there is a controller connected
```
 //Set texture filtering to linear
        if( !SDL_SetHint( SDL_HINT_RENDER_SCALE_QUALITY, "1" ) )
        {
            printf( "Warning: Linear texture filtering not enabled!" );
        }

        //Check for joysticks
        if( SDL_NumJoysticks() < 1 )
        {
            printf( "Warning: No joysticks connected!\n" );
        }
        else
        {
            //Load joystick
            gGameController = SDL_JoystickOpen( 0 );
            if( gGameController == NULL )
            {
                printf( "Warning: Unable to open game controller! SDL Error: %s\n", SDL_GetError() );
            }
        }
```

Here is a very basic example of how various inputs of a controller can be handled using SDL:
```cpp
                // Poll for the events which have happened in this frame
		while (SDL_PollEvent(&event))
		{
			// Getting Controller inputs 
			if (SDL_CONTROLLERAXISMOTION)
			{
                                // Which Controller it is
				if (event.caxis.which == 0)
				{
					// Horizontal axis of left analog stick
					if (event.caxis.axis == 0)
					{
                                                // Stick is left of Dead Zone
						if (event.caxis.value < -32000)
						{
							//Move Camera Left
						}
                                                // Right of Dead Zone
						else if (event.caxis.value > 32000)
						{
							//Move Camera Right
						}
					}
                                        // Vertical axis of left analog stick
					if (event.caxis.axis == 1)
					{
                                                // Stick is above Dead Zone
						if (event.caxis.value < -32000)
						{
							//Move Player Forward
						}
                                                // Stick is below Dead Zone
						else if (event.caxis.value > 32000)
						{
							//Move Player Backwards
						}
					}

					// Horizontal axis of Right analog stick
					if (event.caxis.axis == 3)
					{
                                                // Stick is left of Dead Zone
						if (event.caxis.value < -32000)
						{
							// Rotate Camera Left
						}
                                                // Stick is right of Dead Zone
						else if (event.caxis.value > 32000)
						{
							// Rotate Camera Right
						}
					}
                                        // Vertical axis of Right analog stick
					if (event.caxis.axis == 4)
					{
                                                // Stick is above Dead Zone
						if (event.caxis.value < -32000)
						{
							// Rotate Camera Up
						}
                                                // Stick is below Dead Zone
						else if (event.caxis.value > 32000)
						{
							// Rotate Camera Down 
						}
					}

					// Left trigger
					if (event.caxis.axis == 5)
					{
                                                // Trigger is pulled
						if (event.caxis.value > 32000)
						{
                                                        // Do Something 
						}
					}
					// Right trigger
					if (event.caxis.axis == 2)
					{
                                                // Trigger is pulled
						if (event.caxis.value > 32000)
						{
							// Do Something
						}
					}
				}
			}
                }
```

### Game Examples
![Joystick](https://raw.githubusercontent.com/Falmouth-Games-Academy/comp220-wiki/master/Joystick.jpg)
(Source:https://www.rxbrad.com/2016/10/arcade-cabinetcontrol-panel.html)
Above is what controls for arcade machines to be like but as gaming has evolved and been improved more types of controllers are now available, such as PlayStation and Xbox controllers which are hand held and not attached to the machine like old school joystick controls, some gamers still use Joystick controllers when playing fighting games but these are now improved upon such as being able to plug them into a PC via USB.



### Resources
* [SDL GameController Wiki](https://wiki.libsdl.org/CategoryGameController)
* [SDL_ControllerAxisEvent Wiki](https://wiki.libsdl.org/SDL_ControllerAxisEvent)
* [SDL_Joystick Tutorial](http://lazyfoo.net/tutorials/SDL/19_gamepads_and_joysticks/index.php)
* [SDL_Joystick Tutorial](https://www.libsdl.org/release/SDL-1.2.15/docs/html/guideinput.html)
