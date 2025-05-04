# Usage

## Quick Start
`
#TODO
`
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
TODO