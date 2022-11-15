This tutorial will guide you through getting TermEngine installed and setting up a new project.

***
## Installation

You can download TermEngine [here](https://github.com/JamesHoltom/TermEngine/releases).

If a release isn't available for your system, you can build TermEngine by following the instructions [here](https://github.com/JamesHoltom/TermEngine/blob/master/BUILDING.md).

For the purposes of this tutorial, we will be installing TermEngine in our Downloads folder:

* `C:\Users\{YourUserName}\Downloads\TermEngine` for Windows users.
* `/home/{YourUserName}/Downloads/TermEngine` for Linux users.

***
## Text Editor

Projects can be developed solely with the use of a text editor. A few good editors include:

* Notepad++ - [link](https://notepad-plus-plus.org/)
* Visual Studio Code - [link](https://code.visualstudio.com/)
* Atom - [link](https://atom.io/)
* Sublime Text - [link](https://www.sublimetext.com/)

***
## Project Setup

To start a new project, create a new folder in the _projects_ folder. In this tutorial, we'll call the folder _my-project_.

In the _my-project_ folder, create a new file called _main.lua_. This file is the entrypoint for all projects.

Copy the following code into the _main.lua_ file:

```
--[[
  || The Init() function runs once, when the project is loaded.
  ||
  || This is where you would run code to load assets, do setup, etc.
  ||
  || This function must return a true/false value.
  || If a problem occurs, or if you want to stop the project from running, you can pass false to stop TermEngine.
--]]
function Init()
  print("Hello World!")

  return true
end

--[[
  || The Quit() function can run multiple times, whenever the user tries to exit TermEngine.
  ||
  || This is where you would run code to tear down assets, save game data, etc.
  ||
  || Like Init(), this function must return a true/false value.
  || If you want the user to confirm they want to exit (e.g. A "Would you like to save?" dialog),
  || you can pass false to prevent TermEngine from automatically closing.
--]]
function Quit()
  print("Goodbye World!")
  
  return true
end
```

To run the project, run the following command in a terminal: `./TermEngine my-project`

If successful, you should see "_Hello World!_" printed in the terminal and a new window pop up with a black screen. When you quit TermEngine, you should see "_Goodbye World!_" printed in the terminal.

__NB__: TermEngine will automatically look for projects in the root folder where TermEngine resides, or inside the _projects_ or _lua_ folders. Projects outside of the root folder require you to pass the full path to the folder.

You can run the project in this tutorial with any of the following commands:

* `./TermEngine my-project`
* `./TermEngine /home/{YourUserName}/Downloads/TermEngine/projects/my-project` (_on Linux_)
* `./TermEngine C:\Users\{YourUserName}\Downloads\TermEngine\projects\my-project` (_on Windows_)
