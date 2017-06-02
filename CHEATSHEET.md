### OUTLINE
 
1. Introduction + Showing references
2. Introduction to the Terminal
3. Introduction to Python
4. Introduction to virtual environments
5. Printing in Python
6. Looping the prints
7. Introducing blessings
8. Colors
9. Dimensions
10. Movement
11. Introducing noise
 
 
 
### REFERENCES
 
#### Technical
[Blessings](https://pypi.python.org/pypi/blessings)
[Blessings API reference](https://pythonhosted.org/blessings/)
[Noise](https://pypi.python.org/pypi/noise/1.2.2)
 
#### Artistic
[Tennis for Two](https://www.youtube.com/watch?v=s2E9iSQfGdg)
[Maze](https://www.youtube.com/watch?v=Ym2nimY1hs0)
[Wave](https://www.youtube.com/watch?v=0yKwJJw6Abs)
[Glitch](https://www.youtube.com/watch?v=PGitwpsw2qI)
 
### VIRTUAL ENVIRONMENTS
 
Virtual ENVIRONMENTS allow you to create a clean environment to start developing python scripts. It’s useful when you want to use different versions, or different dependencies for different scripts (e.g. I use python 2.7 for a script, and python 3 for another one).
 
- Install virtualenv by typing `pip install virtualenv`
- To create your environment, navigate through the Terminal, using the `cd` command.
- Then, to create your environment, type `virtualenv *myproject*` where *myproject* is replaced by the name of your project.
- Now that we’ve created that virtual environment, we need to activate it by typing `source myproject/bin/activate`. - You should now see `(myproject)` next to your current directory in the terminal.
- From now on, everything you install (by using `pip install *anypackage*`), will be installed in your project directory, instead of globally, and will only be accessible by this project (i.e. invisible to other projects).
- If you want to change the version of python you are running this project with, type `virtualenv -p /path/to/python` (you can find the location of the version of python by typing `which python` or `which python3` then copy and paste the line that under that command (should be something like `/usr/bin/python2.7`)
- Once you’re done, type `deactivate` to exit your virtual environment
 
### PRINTING THINGS IN PYTHON
 
#### Printing strings
- Print is a term that refers to the display of information by the computer to the programmer. It dates back to the days of screen-less computers who would physically print out the results of their computations. Today, we still use it to communicate the state of the script (success/error/input/etc).
- Strings is a data type that represents text. The only thing that Python can print to our screen is text, so whatever we write inside the print command is going to be between double quotes `print(“ “)`. Anything that is encoded as Unicode is a string (that’s a lot).

#### Printing anything else as strings
- If we want to start printing anything else (let’s say, the result of numbers), we need to *cast it* as a string, essentially forcing python to accept what we give it as a string. For that, we write `str(a_non_string_thing)`

#### Getting rid of the return carriage
- Now that we’re printing our symbols, we notice that python automatically includes a **return carriage**. That is, it returns to the next line for each print statement. To avoid that, we are going to tell python to replace the last character (which it automatically sets as a return carriage) to be an empty character. This results in something like that `print(“whatever”, end=””)`

#### Using a loop
- If we only print things once, it might be slightly boring. In order to have something happen over and over and over (whether identically or differently), we need to use a **loop**. In Python, it’s a matter of writing **while** followed by **a_condition_currently_met** and what should happen as long as this condition is true. So if we write something like:
`while True:
    print(“lo”, end=””)`
- Then the result will be something along the lines of `lolololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololololo` until we tell it to stop. To stop a script that is currently in a loop, the easiest way to do so is to hit `CTRL+C` which is the kill command for the terminal.