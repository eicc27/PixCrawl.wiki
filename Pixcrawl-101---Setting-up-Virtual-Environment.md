In this part, you will know:

# What is a virtual environment?

A virtual environment is a copy of python and its basic package extensions(such as `sys`, `os` or `urllib` which can be used without downloading), located everywhere, and *is not restricted to Python in `PATH`*. When you install an external package in this environment, the major environment which is the Python in `PATH`, will not get affected.

For example. If I run `pip install tqdm` in a virtual environment, for its independency, it will raise an `ImportError` while trying not to run the program which imported tqdm outside the virtual environment. e.g., directly using `python`.

# What are the pros of a virtual environment?

It helps you recognize the mininal dependencies the program has to be based on, and overall helps you manage each project independently. Moreover, a virtual environment has solved the incompatibility among packages. For example, the package `msedge` needs `selenium` whose version equals to `3.141.0`, but while using `selenium 4`, you cannot have the `msedge` used. In this case, you can create a virtual environment for `selenium 4`.

# How to create a virtual environment?

## On Windows platform:

`>py -<version> -m venv <path to the virtual environment>`

example:

`>py -3.10 -m venv ./venv`, which means to create a `venv`-named virtual environment using Python 3.10, in current working directory.

## On Linux:

`>python<version> -m venv <path to the virtual environment>`

example:

`>python3.10 -m venv ./venv`, which is analogous to which on Windows.

To have a further insight on dealing with a virtual environment, you can also refer to Python's official document: [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html)
