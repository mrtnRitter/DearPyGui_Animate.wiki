Welcome to the DearPyGui_Animate wiki!

Here API will be descriped: 



**API:**

```python
def add(type, object, startval, endval, ease, duration, **options)
```
Add/initialize an animation

Parameters:

type<br>
*&nbsp;&nbsp;&nbsp;&nbsp;str: type of animation: "position", "size", "opacity"</br>*
object</br>
*&nbsp;&nbsp;&nbsp;&nbsp;str: name of window/item which should receive the animation</br>*
startval</br>
*&nbsp;&nbsp;&nbsp;&nbsp;float (opacitiy only) or list [int,int]: starting value(s) for animation, item will be set to those when animation starts</br>*
endval</br>
*&nbsp;&nbsp;&nbsp;&nbsp;float (opacitiy only) or list [int,int]: end value(s) for animation</br>*
ease</br>
*&nbsp;&nbsp;&nbsp;&nbsp;list[float,float,float,float], parameters for bezier, see https://cubic-bezier.com/</br>*
duration</br>
*&nbsp;&nbsp;&nbsp;&nbsp;int, animation duration in frames, 60 = 1 second</br>*
options</br>
&nbsp;&nbsp;&nbsp;&nbsp;name</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;str: name of animation</br>*
&nbsp;&nbsp;&nbsp;&nbsp;timeoffset</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;float: delay of animation</br>*
&nbsp;&nbsp;&nbsp;&nbsp;loop</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;str: type of loop: "ping-pong", "cycle", "continue"</br>*
&nbsp;&nbsp;&nbsp;&nbsp;callback</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;callable, callback function executed after animation</br>*
&nbsp;&nbsp;&nbsp;&nbsp;callback_data</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;any, data for callback function</br>*
&nbsp;&nbsp;&nbsp;&nbsp;early_callback</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;callable, callback function executed before animation</br>*
&nbsp;&nbsp;&nbsp;&nbsp;early_callback_data</br>
*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;any, data for early callback function</br>*


```python
def play(animation_name)
```
Add/initialize an animation

Parameters: