## MoodLamp API


### Update
``` c++

void update();
```

This functions has to be in the loop() function. This controls the internal changes of the object.

### Color

#### To get and/or change color
``` c++
int color();
int color(int color_);
```
If you only want to know the color value, use this function without parameters.
If you want to change the color, then pass a integer to the function.
The value must be between 0 and 360.

You could pass a pre-defined color value too.
Examples:

``` c++
Serial.println(moodlamp.color());

moodlamp.color(360);

int color_value = moodlamp.color(COLOR_VIOLET);
```

#### Pre-defined colors:

``` c++
  const byte  COLOR_RED      = 0;
  const byte  COLOR_ORANGE   = 30;
  const byte  COLOR_YELLOW   = 60;
  const byte  COLOR_LIME     = 90;
  const byte  COLOR_GREEN    = 120;
  const byte  COLOR_AQUA     = 150;
  const byte  COLOR_CYAN     = 180;
  const byte  COLOR_OCEAN    = 210;
  const byte  COLOR_BLUE     = 240;
  const byte  COLOR_PURPLE   = 255;
  const short  COLOR_VIOLET  = 270;
  const short  COLOR_MAGENTA = 300;
  const short  COLOR_PINK    = 330;
  const short  COLOR_WHITE   = 360;
```


### Brightness

#### To get and/or change the brightness of the led

``` c++
int brightness();
int brightness(int brightness_);
```
If you only want to know the brightness value, use this function without parameters.
If you want to change the brightness, then pass a integer to the function.
The value must be between 0 and 100. This value is the luminosity percentage.


### Special Functions

#### Fade

``` c++
boolean fade();
boolean fade(boolean state);

int fade_speed();
int fade_speed(int speed);
```

The fade function change the brightness of the led, creating an fade in / fade out effect.
To active fade you pass the value 1, and to deactivate fade you pass 0.
fade function returns its state.

It's possible to change the fade speed. The function receives an integer between 0 to 10000.
the function returns its current speed.

### Wheel

``` c++
boolean wheel();
boolean wheel(boolean state);

int wheel_speed();
int wheel_speed(int speed);
``` 

This functions will pass for all colors follow a wheel of color, starting from 0 - Red, to 120 - Green, 240 - Blue until go back to 0 - Red.

whell() function whitout parameter returns its state, and passing 1 - to activate, 0 - to deactivate.

Its possible to change the speed using the function wheel_speed()

