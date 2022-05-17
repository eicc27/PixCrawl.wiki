PixCrawl has an amazing command line arguments parser, named `cli.py`. Go check it out if you want to learn more:

[cli.py]()

# Don't know what to do?

**Case 1**: You don't have a proper virtual environment for PixCrawl, and you want to set it up automatically.

*Solution*: Specify python 3.10 to run `preinit.py` in the default working directory. For example, on Windows:

`PixCrawl>py -3.10 preinit.py`

It will get all packages downloaded using `pip` and set your browser's profile directory in an interactive manner.

Mind out that any warning(colored yellow) and severe warning(colored maganta) is worth noticing, and if you do not know the context of these popups, please strictly follow the steps the program instructs you.

**Case 2**: You have set up your venv through `preinit.py`, and you don't know how to activate it and run PixCrawl functionally.

*Solution 1*: Read this Wiki and learn how to activate a virtual environment manually.

*Solution 2*: There is two batch processing files called `run_pc.ps1` which corresponds to Windows platform and `run_pc.sh` on Linux. Directly run them:

`PixCrawl> .\run_pc.ps1 [<arguments>]`

**Case 3**: You want to do some setups.

*Solution 1*: Follow Case 1.

*Solution 2*: In the command line arguments, these are the arguments that can modify the program:

`--browser`: Set the browser you want to automate with. It can be either `firefox`, `edge`, or `chrome` (it also supports chromium although). In field tests, the browser will automatically pop up to browse the target urls (If `--headless` not set). You can directly see the difference then. It accepts one following argument, which specifies a browser.

`--profile`: Set the corresponding profile to a browser. If you don't know where they are, here are some tricks:

1. Firefox Profile:

  Type about:profiles in the address bar.

2. Edge Profile：
 
  Type edge://version in the address bar.

3. Chrome Profile:

  Type chrome://version in the address bar.

It accepts two following arguments, first pointing out a browser, second setting a profile directory.

*Solution 3*: Directly modify the corresponding configurations in `startups.json`. But *if you do not know the meaning of a specified option, just leave it alone*.
