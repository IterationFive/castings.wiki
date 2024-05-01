Layout is accomplished through the use of `Container` objects.  `Screen` objects are also container objects, so let's go back to that first program we didn't actually run and add another field to it.

`import castings`

`screen = castings.Screen()`

`castings.Field( screen, contents='Hello, World!' )`

`castings.Field( screen, contents='Soon, you will tremble before me!' )`

`screen.show()`

`screen.nap(15000)`

`screen.hide()`

This, predictably, places a second line under the first line.