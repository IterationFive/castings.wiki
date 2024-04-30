To understand `castings`, you have to understand four things: [[glammer]], [[Wards|Ward]]. [[Containers|Container]], [[Screens|Screen]],  and [[Windows|Window]].

# The Components

## glammer

Glammer is the text color, background color, and any special [[attributes]] (bold, underline, etc.) that should be applied to a given area or block of text.  Glammer is specified as a string in the following syntax:

*[textcolor[,background]],[attributes]*

Examples:  

* "red" (red text with the default background color)

* "white,blue" (white text with a blue background)

* "red,underline" (red text, default background, underlined)

* "underline" (default text/background, underline)

* "white,blue,underline" (white text, blue background, underlined)

Additionally, one can name a given glammer so that it can be referred to by name. 

## Wards

The object class `Ward` is the parent class of pretty much every class in `castings`.  An object of this class controls the output for a specific area of the screen.  Optionally, it has customizable [[borders]], [[margins]], and named glammers.

Each ward either has its own specified size, or configuration for how it can be sized externally.

Wards can either output content themselves or act as a container.  

## Containers

The `Container` class is a child of the ward class, but its objects manage the size and position of a group of other wards, arranging them either horizontally or vertically within its boundaries.  An object of this class can be contained within another ojbect of this class.  

The named glammers of a container are available to any wards it contains, but can be overridden at the ward level.

## Screens

An object of the `Screen` class, in addition to being a container, initializes the `curses` environment, manages the main `curses` screen, creates and manages the libraries of colors, attributes, [[glyphs]], and [[keys]], handles keyboard input, and manages `Window` objects (see below).  All `castings` applications must have a screen to build on.

The named glammers of a screen are available globally, but can overriden at the container, window, or ward level.

## Windows

An object of the `Window` class creates and manages a curses window, which can be overlaid on top of the screen or another window, and then hidden.

# The Assembly

[[>> Screens|Tutorial 1: Screens]]