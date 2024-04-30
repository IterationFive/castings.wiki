The ``War`` class is the parent class for pretty much everything in the `castings` toolkit.  A `Ward` object controls a designated area of the display which can be anywhere from a single character to the entire screen, and provides raw tools for outputting to that area, as well as a library of [[glammer]] definitions for that output.

# Constructor

`def __init__(self, container, height, width, y_minimum=None, x_minimum=None, border=False,margin=0, span=1, style=None, borderstyle=None):
`

**container**: the [[container]] that manages the object.  All wards should be included in a container, excepting the [[Screen]] and [[Windows|Window]]].

**height**:  The height of the area managed, in characters, or MIN, MAX, or AUTO. 
 
**width**:  The width of the area managed, in characters, or MIN, MAX, or AUTO.
 
**y_minimum**: _(optional, default None)_ A hard limit on how small ward can be sized vertically.
 
**x_minimum**: _(optional, default None)_ A hard limit on how small ward can be sized vertically.

**border**: _(optional, default False)_ - the [[border]] configuration. 

**margin**: _(optional, default False)_ - the [[margin|margins]] configuration. 

**span**:  _(optional, default 1)_ - If this is an automatically sized ward, setting this to a number higher than 1 will cause it to take up the space of that many auto-sized `Ward` objects, including any spacing in between.

**glammer**: _(optional, default None)_ - the default [[glammer]] (colors and/or attributes) to apply to text.  If None, then the default style of the container will be used instead, unless this is a `Screen` object in which case the default of white text on a black background will be applied.  If provided, the glammer will be stored as 'default', and can be changed dynamically.

**borderglammer**:  _(optional, default None)_ - the glammer to apply to the border.  If None, then the default (defined or inherited) will be used.  If provided, the glammer will be stored as 'border', and can be changed dynamically.