# A Brief Intro

If you have some basic knowledge of Python, you should have known that running a python program generally follows the following step:

`>python <a python file> [<args>]`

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

Imagine a situation where you both get Python 3.9 for `torch` & `tensorflow` for they have no appropriate support for newer python version, but you have a Python 3.10 installed for trying the `match-case` syntax in advance. Suppose you have a `foo.py` like below:

```
usr_input = input("Hi, how was your day?")
match usr_input:
    case "good":
        print("That's nice!")
    case "bad":
        print("That's awful!")
    case _:
        print("I have no idea what you're talking about.")
```

However, when you run this program as usual as `python foo.py`, it reports a syntax error as unexpected, you have to specify the Python 3.10 to do this work.

If my prediction were correct, the following situation should be like:

If you type `python -V` which aims to find out which version of Python you're using, you'll find the Python default is `3.9`, which is what we don't want to see.

Then you type `py -3.10 foo.py` on Windows or `python3.10 foo.py` on Linux, the program works like below:
```
cwd>py -3.10 foo.py
Hi, how was your day?good
That's nice!
cwd>
```
Which means it successfully ran.

Therefore, specifying a Python version is rather easy both on Windows and on Linux. It follows the aforementioned syntax which is generally rewritten as below:

## On windows:
`cwd>py <version> <python file> [<args>]`

## On Linux:
`cwd>python<version> <python file> [<args>]`

# Working with specified Python virtual environment

Imagine we have a virtual environment that has a proprietary package named `selenium`. It involves browser automation and is not compatible to older version which has an official Edge extension-like package support called `msedge`. We are in great need to run `foo.py` which has imported `selenium` directly without using an `msedge` api, and run Edge with specified options only defined in the new `selenium` package.

Firstly, we have to figure out where the virtual environment we need is. In my situation, suppose the virtual enviroment is in a directory named `venv` in the current working directory(`cwd`).

Then, activate it and run `foo.py` using the following steps, respectively on Windows and on Linux:

## On Windows:

```
cwd>.\venv\Scripts\activate
(venv) cwd>python .\foo.py [<args>]
```
Where the green(maybe?) `venv` in the front indicates that you are in the virtual environment.

## On Linux:

```
cwd>./venv/bin/activate                        <√<...
cwd>python ./foo.py [<args>]           <√<venv<0s<...
```

Where the right sidebar is the status of the terminal, and it simulates the situation where you use `zsh` and have installed `oh-my-zsh`.
That `venv` is also a proper indicator.