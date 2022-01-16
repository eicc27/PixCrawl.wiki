# A Brief Intro

If you have some basic knowledge of Python, you should have known that running a python program generally follows the following step:

`>python <a python file>`

For instance, we have a `foo.py` written:

```
from platform import system
print(system())
```

Then if you run `python foo.py`, the program should show your current working system in a single line in the terminal. Just like below if you're on Windows:

```
cwd>python foo.py
Windows
cwd>
```

See, it's as simple as you guys imagined. But in the upcoming sections, we're going to discuss how to make everything correct through specifying *the* Python to work with us.

# Working with specified Python version

