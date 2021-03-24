Welcome to the DearPyGui_Animate wiki!

Here **API** will be described.

```python
def add(type, object, startval, endval, ease, duration, **options)
```
Add/initialize an animation

Parameters:

type
str: type of animation: "position", "size", "opacity"
object
str: name of window/item which should receive the animation
startval
float (opacitiy only) or list [int,int]: starting value(s) for animation, item will be set to those when animation starts
endval
float (opacitiy only) or list [int,int]: end value(s) for animation
ease
list[float,float,float,float], parameters for bezier, see https://cubic-bezier.com/
duration
int, animation duration in frames, 60 = 1 second
options
name
str: name of animation
timeoffset
float: delay of animation
loop
str: type of loop: "ping-pong", "cycle", "continue"
callback
callable, callback function executed after animation
callback_data
any, data for callback function
early_callback
callable, callback function executed before animation
early_callback_data
any, data for early callback function


```python
def play(animation_name)
```
Add/initialize an animation

Parameters: