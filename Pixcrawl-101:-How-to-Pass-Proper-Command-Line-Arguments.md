In this section, I'm going to briefly explain how to inform the program with some command line arguments, and how they should be given.

# What is a Command Line Argument?

It is pretty hard to say without a proper example. Take this instance into account:

**Case 1**: On Archlinux, we install software using a command called `pacman`, which is actually a powerful binary executable featuring package management. It may be called as below (suppose you already have the root permission):

 `pacman -S firefox`

This command means to *install* *Firefox*. As you can guess out, `-S` suggests that the action you are now performing is installation, and `firefox` is the target. In this case, both '-S' and `firefox` are command line arguments.

**Case 2**: Also on Linux. Suppose we have a directory called `My Nice Codes` located in the `home/Documents` directory. I don't want to open a file explorer and I want to have an insight into what it contains, we type:

`ls "~/Documents/My Nice Codes"`

Mind out that quotation of the string. In this case, we pass the directory `"~/Documents/My Nice Codes"` as a whole. The only command line argument for `ls` is that. However, the following command is wrong:

`ls ~/Documents/My Nice Codes`

Now you might be thinking that *the arguments are seperated by spaces*. Yes, you are generally right. Therefore, the latter command passed 3 arguments to `ls`, which is `~/Documents/My`, `Nice` and `Codes`, apparently wrong!

 # Passing Arguments to Python

To be more specific, Python uses a special argument built inside the module support. Use it as follows:

`from sys import argv`

The `argv` is a variable containing `args` that you have typed while running this program like below:

`>python <python file> [<args>]`

Which is a list of string. Mind out that `argv[0]` is your current file name `<python file>`. Therefore, we can take these arguments in the next step.