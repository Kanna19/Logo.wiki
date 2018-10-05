Language Manual for Logo (for this implementation)

# The language has these 5 basic commands
## Movement Commands
### fd _real_
Moves the turtle forward by the given number

### bk _real_ 
Moves the turtle backward by the given number

### rt _real_
Rotates the turtle right (clockwise) by the given number of degrees. Rotates anti-clockwise for negative values. And works even for angles whose absolute value is greater than 360

### lt _real_
Rotates the turtle left (anti-clockwise) by the given number of degrees. Rotates clockwise for negative values. And works even for angles whose absolute value is greater than 360.

## The Clear command
### clear
Clears the screen of the drawing and resets the turtle to start position.

## The Repeat Command
### repeat _int_ [_commands_]
Repeats all the commands given inside the square brackets. The integer argument of the command determines how many times the commands are executed. The commands have to space separated.

## Syntax
There can be more than one command per line, but they have to be space separated. And the commands will be executed in the order in which they are written.

## The Save Feature
On clicking the save button the program saves and exits. The drawing is saved in the form of a PNG image in the same folder as the program.

## Some fun commands to try!
The command "_repeat 4 [fd 100 rt 90]_" draws a square.

What do you think the command "_repeat 360 [fd 2 rt 1]_" does?

There **tree** command which takes size as an argument draws a tree of the corresponding size. For example try typing in "_tree 150_" and see what happens!