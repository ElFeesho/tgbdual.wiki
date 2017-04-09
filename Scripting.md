# Overview
TGBDual provides a simple API for scripts to use to modify the RAM, to queue button presses and to render text, rectangles and images to the screen.

TGBDual interacts with a script in four different ways; the `onLoad` function will be invoked when the script is loaded, the `tick` function will be invoked every time a frame is rendered, the `activate` function will be invoked when the space bar is pressed and the `handleCommand` function will be invoked when a console command can not be handled by TGBDual, allowing scripts to provide console commands.

# RAM API
The API for modifying the RAM of the running GameBoy instance is fairly simple. Currently, it is possible to set and read 8bit and 16bit values. This will expand to 24bit and 32bit.

## RAM Functions
| Function                   | Lua                                        | Wren                              |
|----------------------------|--------------------------------------------|-----------------------------------|
| Read 8bit from address     | `GameBoy.get_8bit_value(address)`          | `GameBoy.get8bit(address)`        |
| Read 16bit from address    | `GameBoy.get_16bit_value(address)`         | `GameBoy.get16bit(address)`       |
| Read 24bit from address    | `GameBoy.get_24bit_value(address)`         | `GameBoy.get24bit(address)`       |
| Read 32bit from address    | `GameBoy.get_32bit_value(address)`         | `GameBoy.get32bit(address)`       |
| Set 8bit value at address  | `GameBoy.set_8bit_value(address, value)`   | `GameBoy.set8bit(address, value)` |
| Set 16bit value at address | `GameBoy.set_16bit_value(address, value)`  | `GameBoy.set16bit(address, value)`|
| Set 24bit value at address | `GameBoy.set_24bit_value(address, value)`  | `GameBoy.set24bit(address, value)`|
| Set 32bit value at address | `GameBoy.set_32bit_value(address, value)`  | `GameBoy.set32bit(address, value)`|

# Input API
Input events can be queued by specifying a button, a depress time and a release time. 

## RAM Functions
| Function                   | Lua                                       | Wren                                    |
|----------------------------|-------------------------------------------|-----------------------------------------|
| Queue button press/release | `GameBoy.queue_key(key, start, duration)` | `GameBoy.queueKey(key, start, duration) |

**NOTE: Durations are specified in milliseconds**

## RAM Constants
| Constant         | Lua                 | Wren               |
|------------------|---------------------|--------------------|
| Button A         | GameBoy.KEY_A       | GameBoy.KEY_A      |
| Button B         | GameBoy.KEY_B       | GameBoy.KEY_B      |
| Button Select    | GameBoy.KEY_SELECT  | GameBoy.KEY_SELECT |
| Button Start     | GameBoy.KEY_START   | GameBoy.KEY_START  |
| DPad Down        | GameBoy.KEY_DOWN    | GameBoy.KEY_DOWN   |
| DPad Up          | GameBoy.KEY_UP      | GameBoy.KEY_UP     |
| DPad Left        | GameBoy.KEY_LEFT    | GameBoy.KEY_LEFT   |
| DPad Right       | GameBoy.KEY_RIGHT   | GameBoy.KEY_RIGHT  |

# Drawing API
TGBDual exposes simple drawing APIs to allow HUDs to be rendered.

## Drawing Functions

| Function                   | Lua                                        | Wren                              |
|----------------------------|--------------------------------------------|-----------------------------------|
| Draw rectangle with outline and fill | `GameBoy.add_rect(x, y, width, height, stroke colour, fill colour)` | `GameBoy.addRect(x, y, width, height, stroke colour, fill colour)`  |
| Draw an image              | `GameBoy.add_image(image file, x, y)` | `GameBoy.addImage(image file, x, y)` |
| Draw text                  | `GameBoy.add_text(text, x, y)`        | `GameBoy.addText(text, x, y)`        |

**NOTE: When drawing an image, if the file cannot be loaded, nothing will be rendered**
