Welcome to the DearPyGui_Animate wiki!

Here **API** will be described.

```python
def add(type, object, startval, endval, ease, duration, **options)
```
Add/initialize an animation

Parameters:

type
> str <br>type of animation: "position", "size", "opacity"

object
> str <br>name of window/item which should receive the animation

startval
> float, list [int,int] <br>starting value(s) for animation, item will be set to those when animation starts, float for opacity only

endval
> float, list [int,int] <br>end value(s) for animation, float for opacity only

ease
> list[float,float,float,float] <br>parameters for bezier curve, see https://cubic-bezier.com/

duration
> int <br>animation duration in frames, 60 frames is one second

options: name
> kwarg, str <br>name of animation

options: timeoffset
> kwarg, float <br>delay of animation in seconds

options: loop
> kwarg, str <br>type of loop: "ping-pong", "cycle", "continue"

options: callback
> kwarg, callable <br>callback function executed after animation

options: callback_data
> kwarg, any <br>data for callback function

options: early_callback
> kwarg, callable <br>callback function executed before animation

options: early_callback_data
> kwarg, any <br>data for early callback function

<br>
<br>

```python
def run()
```
Animation handler, set as render callback

Parameters:

none

<br>
<br>

```python
def play(animation_name)
```
Start/continues a paused animation

Parameters:

animation_name
> str <br>name of animation to played

<br>
<br>

```python
def pause(animation_name)
```
Pauses an animation

Parameters:

animation_name
> str <br>name of animation to pause

<br>
<br>

```python
def remove(animation_name)
```
Terminates/stops an animation

Parameters:

animation_name
> str <br>name of animation to terminate

<br>
<br>

```python
def get(*args)
```
Returns current animation values as list

Parameters:
"name"
> names of animation

"type"
> animation types

"object"
> animated items and windows

"startval"
> start values

"endval"
> endvalues

"ease"
> bezier values

"duration"
> animation durations

"starttime"
> animation starttimes

"framecounter"
> frames animation have already progressed

"loop"
> animation loops

"loopcounter"
> iteration of animation loops

"callback"
> callbacks of animation

"callback_data"
> data for animation callbacks

"early_callback"
> early callbacks of animation

"early_callback_data"
> data for animation early callbacks

"isplaying"
> True when animation is currently running

"ispaused"
> True when animation is currently paused

