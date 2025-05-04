# Usage

## Quick Start

Install requirements from requirements.txt

```
from turtlegl import *

mywindow = Window() # Window object
turtle = Turtle(mywindow) # A new Turtle object

@run(mywindow) # Boilerplate wrapper. Supply with a Window object
def main(): # Put your stuff inside this function
    # Always put your code inside a wrapped (by the run decorator) function
    turtle.goto((100, -200))
    turtle.goto((200, 200))
    turtle.sleep(5) # 5 seconds
    turtle.setColor((0.5,0.0,1.0))
    turtle.goto((-37, -50))
    # Sorry, no other functions yet.

start() # Start the program
```
You must always have a `Window` object and a `run` decorator wrapping your code. Put `start()` at the end of every TurtleGL program

## Available Classes
### Window
A unique Window must be present in a project, in order to create a window (duh) and an OpenGL context.

`
mywindow = Window(title="TurtleGL testing", width=800, height=600)
`

**Parameters:**
- `width` and `height`: `int` - set window dimensions.
- `title`: `string` - window title.
- `resizable`: `bool` - if true, you will be able to change window size while running the app (does not affect the already present drawing, it stretches instead).
- `vsync`: `bool` - Vertical Synchronisation on/off
- Any other pyglet window params.

### Turtle 
A turtle object, usage is similar to the Python's built-in turtle module.

```
turtle = Turtle(mywindow)

[...]

turtle.goto((100, -200))
turtle.goto((200, 200))
turtle.sleep(5)
turtle.setColor((0.5,0.0,1.0))
turtle.goto((-37, -50))
```

**Parameters:**
- `window`: `Window` - link the turtle to the previously created `Window` object (needed to get the OpenGL context and window dimensions).
- `color`: `tuple[float,float,float]` - initial color in the format `(r,g,b)`, each value being between 0.0 and 1.0 (ex. `(0.0,0.0,0.0)` - black; `(1.0,0.0,0.0)` - red etc.).
- `init_pos`: `tuple[int,int]` - initial position for turtle to spawn in (a tuple in the format `(from -WINDOW_WIDTH/2 to WINDOW_WIDTH/2, from -WINDOW_HEIGHT/2 to WINDOW_HEIGHT/2)`).
- `max_vertices`: `int` - pre-defined buffer size (you cannot have more points in your drawing than this) 

**Methods:**
TODO (meanwhile you can check out the comments inside turtlegl classes' methods.