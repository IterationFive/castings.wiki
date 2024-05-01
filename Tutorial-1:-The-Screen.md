Let's start with a simple `castings` program.

`import castings`

`screen = castings.Screen()`

`castings.Field( screen, contents='Hello, World!' )`

`screen.show()`

`screen.nap(15000)`

`screen.hide()`

Now, we know nobody actually runs the "Hello, World" example, but if you had run this code, you'd have gotten a blank screen with the words "Hello, World!" at the top center for a fifteen seconds, then it would have closed.  Let's break it down.

`import castings`

If we have to explain this one to you, you need a basic python tutorial before this one.  Sorry.

`screen = castings.Screen()`

This creates a `Screen` object-- the canvas upon which you shall cast your interface-- the same size as the window you executed the code in, and sets up the `castings` environment.

`castings.Field( screen, 'Hello, World!' )`

This creates a basic output ward; we'll talk more about it later, but for now, just think of `Field` objects as `print()` statements.  The first parameter refers to the screen object we created, and tells the field to store itself there.  The second tells it what to display.

`screen.show()`

This tells the screen to arrange and display its contents, which in this case means the field we created.  Since the field is stored within the screen, the screen will automatically call `.show()` on the field.  

At this point, we've created our application.  If you were to resize the window you were running it in, the screen will adjust the position of the field accordingly.  The thread that monitors the window size runs continuously until you explicitly shut down the application, which is why we have the next line.

`screen.nap(15000)`

This is basically a pause command.  In this case we've told it to wait for 15000 milliseconds, or 15 seconds.

`screen.hide()`

This shuts down the curses environment and returns you to the console/command window.  In this case, it means that we're done with the program, and it will exit, but if you wanted to drop out to the console to, for example, dump a log file to the screen, you could return to the application by running `screen.show()`.

[[<< Introduction|Tutorial 0: Introduction]] [[Layout >>|Tutorial 2: Layout]]