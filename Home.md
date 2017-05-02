# Turtel

_Turtel_ is a scripting language that is designed for code golfing challenges pertaining to ASCII Art/Animation.
It does so with [turtle based graphics](https://en.wikipedia.org/wiki/Turtle_graphics) where the turtles have
a positioning function and a grid. The pen for these turtles are the ASCII characters and can be written to
particular cells in the grid. The positioning function (or move function) describes what the turtle will do
when it goes to take a step. This function takes in the current location of the turtle on its grid and outputs
the next position for the turtle to go. The `¤` token (turtle command) indicates to set the move function of the currently selected turtle. [Move Expressions]().