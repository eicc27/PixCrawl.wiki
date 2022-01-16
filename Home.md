Welcome to the PixCrawl wiki! This Wiki is occasionally maintained to guide you to use the crawler. It involves, but is not restricted to:

# Pixcrawl 101

This part ensures that you satisfy all the prerequisites of using Pixcrawl. Although some part of my program ensures that the buildup process won't be too complicated, it has been proved by some around me that few people know anything about Python's virtual environment and browsers' user profiles, or even running the python program through command line. Therefore, in this section, it will not only tell you about how to set up a proper python environment, but will also guide you to type properly in command lines to have the program work.
It includes:

* [How to setup a virtual environment manually in Python](https://github.com/eicc27/PixCrawl/wiki/Pixcrawl-101:-Setting-up-Virtual-Environment)

* [How to use Python to run `.py`-extended files](https://github.com/eicc27/PixCrawl/wiki/Pixcrawl-101:-Run-Programs-with-a-Specified-Python-Interpreter)

* [How to recognize command line arguments](https://github.com/eicc27/PixCrawl/wiki/Pixcrawl-101:-How-to-Pass-Proper-Command-Line-Arguments)

* [How to use pixcrawl properly](https://github.com/eicc27/PixCrawl/wiki/Pixcrawl-101:-Get-Familiar-with-PixCrawl)

# Command line interface introduction

This part provides literal help analogous to which in `args.json`. Additionally, it provides some more information about each command line argument accepted and tells the functions and limitations they have.
It includes:

* -h, --help

* --browser

* -g, --get

* -d, --database

* --doujin

* --cap

* --mirror

* --headless

# Per-file specification

In this part, we discuss the main theme of designing each of the file included. It tells you what I was thinking when I programmed that module. Moreover, if you were me who wish to devise a better crawler continually, you should have taken my thoughts into account through scanning this section.
It includes:

* cli.py

* strformat.py

* check_browser.py

* preinit.py

* crawler.py

* native_crawler.py

* pixiv_crawler.py

* doujin.py

* downloader.py

* database.py 

# Unsolved problems

In this part, I list out all of my thoughts on developing this program further. Some of them may never realize, though. The status of this release is going more and more stable, and I do not want to add more major functions if not necessary.

# To-do list

In this part, I specify all things that would definitely, or has a much higher possibility to be done which are included in Unsolved Problems. This indicates the future developing direction of this program.
