### OUTLINE
 
1. References
2. the Terminal
3. Python
4. virtual environments
5. Printing
6. Looping
7. blessings
8. Colors
9. Dimensions
10. Movement
11. Noise
 
 
 
### REFERENCES
 
#### Technical
- [Blessings](https://pypi.python.org/pypi/blessings)
- [Blessings API reference](https://pythonhosted.org/blessings/)
- [Noise](https://pypi.python.org/pypi/noise/1.2.2)
 
#### Artistic
- [Tennis for Two](https://www.youtube.com/watch?v=s2E9iSQfGdg)
- [Maze](https://www.youtube.com/watch?v=Ym2nimY1hs0)
- [Wave](https://www.youtube.com/watch?v=0yKwJJw6Abs)
- [Glitch](https://www.youtube.com/watch?v=PGitwpsw2qI)

### TERMINAL

- Open your terminal by hitting `CMD+Space` and then typing `Terminal` on a Mac, or by hitting the `Windows` key and then typing `Console`.
- By default, you are in your home directory. (Users/yourname/ on OSX or C:\ on Windows). Navigate to any subfolders by typing `cd *nameofthedirectory*`, or by typing `cd ..` to move to the parent directory.
 
### VIRTUAL ENVIRONMENTS
 
Virtual environments allow you to create a clean environment to start developing python scripts. It’s useful when you want to use different versions, or different dependencies for different scripts (e.g. I use python 2.7 for a script, and python 3 for another one).
 
- Install virtualenv by typing `pip install virtualenv`
- To create your environment, navigate through the Terminal, using the `cd` command.
- Then, to create your environment, type `virtualenv *myproject*` where *myproject* is replaced by the name of your project.
- Now that we’ve created that virtual environment, we need to activate it by typing `source myproject/bin/activate`. - You should now see `(myproject)` next to your current directory in the terminal.
- From now on, everything you install (by using `pip install *anypackage*`), will be installed in your project directory, instead of globally, and will only be accessible by this project (i.e. invisible to other projects).
- If you want to change the version of python you are running this project with, type `virtualenv -p /path/to/python` (you can find the location of the version of python by typing `which python` or `which python3` then copy and paste the line that under that command (should be something like `/usr/bin/python2.7`)
- Once you’re done, type `deactivate` to exit your virtual environment
 
### PYTHON
 
#### Printing strings
- Print is a term that refers to the display of information by the computer to the programmer. It dates back to the days of screen-less computers who would physically print out the results of their computations. Today, we still use it to communicate the state of the script (success/error/input/etc).
- Strings is a data type that represents text. The only thing that Python can print to our screen is text, so whatever we write inside the print command is going to be between double quotes `print(“ “)`. Anything that is encoded as Unicode is a string (that’s a lot).

#### Printing anything else as strings
- If we want to start printing anything else (let’s say, the result of numbers), we need to *cast it* as a string, essentially forcing python to accept what we give it as a string. For that, we write `str(a_non_string_thing)`

#### Getting rid of the return carriage
- Now that we’re printing our symbols, we notice that python automatically includes a **return carriage**. That is, it returns to the next line for each print statement. To avoid that, we are going to tell python to replace the last character (which it automatically sets as a return carriage) to be an empty character. This results in something like that `print(“whatever”, end=””)`

#### Using a loop
- If we only print things once, it might be slightly boring. In order to have something happen over and over and over (whether identically or differently), we need to use a **loop**. In Python, it’s a matter of writing **while** followed by **a_condition_currently_met** and what should happen as long as this condition is true. So if we write something like:
```
while True:
    print(“lo”, end=””)
```
- Then the result will be something along the lines of `lolololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololo` until we tell it to stop. To stop a script that is currently in a loop, the easiest way to do so is to hit `CTRL+C` which is the kill command for the terminal.

### BLESSINGS

- blessings is a package for python that allows you to modify the aspect of whatever you're printing on the terminal (such as colors and position)
- To install blessings, make sure your virtual environment is activated and type `pip install blessings`
- In order to use it, you need to include it in your script. At the very beginning, include the line `import blessings`.
- The one thing you will always need is to have a reference to your terminal window, by saving it to a variable. Something like `term = Terminal()`
- Once we have that, we can specify things that we want to change on our terminal, such as **color**.

### COLOR

- there are two things that we can do with color, we can change the *foreground color* (color of the font), or the *background color* (color of, well, the background).
- to do that, we need to include what we want inside the `print()` statement. blessings only understands numbers, so we need to write something like `term.color(*number_of_color*)`
- if we wanted to print the sentence `too late for climate change` in a non-white color: `print(term.color(2)+"too late for climate change ", end="")`.
- for a different background color, then we need to write `term.on_color(*number_of_color*)`. Remember that `term` is the name of the variable we wrote in `term = Terminal()`
- if we want it to be white, but with a different background color, we would do `print(term.on_color(2)+"too late for climate change ", end="")`

### DIMENSIONS

- blessings also gives us access to the exact dimension of our Terminal, in terms of how many rows and how many columns we can play with.
- We can access this by saving them to a variable, such as `width = term.width` and `height=term.height`.

### MOVEMENT

- Now that we have the exact dimensions of our terminal, we can decide where exactly we want to print a character (top, bottom, left, right, center, etc.)
- To do that, the syntax is:
```
with term.location(*x position*, *y position*):
    print('lol', end="")
```
- This will print the word `lol` at the specified location. If we wanted it at the bottom left, we would need to replace `*x position*` by `0` and `*y position*` by `height-1`, because `height` is the very bottom of our terminal window.


### NOISE

- Noise is very cool. It's a way to have *controlled randomness*. A little bit of random, but not too much.
- In order to use noise inside python, we need to install it using `pip install noise`.
- The `pnoise1` function needs two arguments to work. The first one is the step, and the second one is the octave. So it would look something `noise.pnoise1(*step*, 2)`. This gives us a value between 0 and 1. To change that value, we need to change (increase) `*step*`.
- So, if we wanted to smoothly randomize the x position at which we're drawing, we could do something like:
```
step = 0
while True:
    with term.location(int(noise.pnoise1(step, 2)*width), 2):
        print("yolo", end="")
    step += 0.1
```