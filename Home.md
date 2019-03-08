Welcome to the Questers wiki!

## Introduction

Questers is a very simple text-based gaming engine, written in Python 3 and still heavily evolving. It currently consists of 2 files:
* `questers.config` - contains the logic of the game that you can configure.
* `questers.py` - interprets the logic configured within the `questers.config` file.

## History

My 12-year old and 10-year old sons wanted to learn to code, to write their own game. They were not quite ready yet, to learn Python. So, as an interim measure, I wrote a simple text-based gaming engine, which they in turn can configure. They chose to call it Questers. It brings them much joy, to configure the `questers.config` file and see the gaming logic change upon execution. This is also a great opportunity to introduce them to the concepts of Git version control and how the open source community uses Github to collaborate on projects.

## Installing

Download the 2 files:
* `questers.config`
* `questers.py`

The easiest way to get hold of them, is to visit the github project page:
* [Questers Project Page](https://github.com/scribas/questers)

On the right-hand side is a green `Clone or Download` button. If you click on it, a `Download ZIP` option appears. Choose this and unzip the file into some folder you create on your harddrive. Please note that it is very important, that both `questers.config` and `questers.py` end up in the same folder, otherwise `questers.py` will not be able to find the config file. 

To run the python files, please download the 64-bit Python 3 package at:
* `https://www.python.org/`

Python is available for Windows, Mac and Linux. While installing the package, make sure to allow the installation to add Python to the operating system path, so that the command `python` will be recognised as a valid command, regardless of where you launch it from.
  
To launch the Questers applicaton, either double-click on the `questers.py` file, or open a terminal, change the directory to the correct location, where the files are situated and execute:
* `python questers.py`

This will launch the application, which will read in the `questers.config` file and execute the game logic.

## Uninstalling

Simply delete the 2 files and the folder you created. You can also uninstall Python, if you really want to. Although, Python is typically too useful for that!

## Configuration

The configuration file `questers.config` contains the game logic. The file may contain any number of empty rows or informational text, which will be ignored. Rows containing logic must contain exactly 4 parameters, separated by pipe symbols:
`SCENE ID|SELECTION|TEXT OR DESTINATION (T or D)|TARGET INFO`

### Syntax details:
* `SCENE ID` - Each Scene is given a number. This allows you to specify this scene as a destination, when the player is in a different scene.  
* `SELECTION` - The numbers which a player can choose to reach a new destination.
* `TEXT OR DESTINATION (T or D)` - A selection will typically be specified on 2 rows. One row will specify the text that is displayed, while the other specifies the destination scene number that a player will move to, if he chooses that option.
* `TARGET INFO` - The text or destination for the particular selection option.

### Example: 
* `1|0|T|You are standing in the bedroom`
* `1|1|T|Go to the kitchen`
* `1|1|D|2`
* `1|2|T|Go to the bathroom`
* `1|2|D|3`

Here, `Scene 1` is the bedroom, `Scene 2` the kitchen and `Scene 3` the bathroom. The game will display:
```
You are standing in the bedroom.

What would you like to do?
1. Go to the kitchen
2. Go to the bathroom

Please make your selection:
```
If a player types in a `1` or `2`, the game will swap to the kitchen or bathroom, respectively. You would have to configure these in a similar fashion.

## Future plans

In between homework commitments and learning for tests and exams, I am under severe pressure by my sons to add the following features in the near future:
* The player is able to pick up objects in various scenes.
* The player can use objects from his inventory to achieve new goals.
* Possibly add an image for each scene.

## Bugs and feature requests

If you find any bugs or have some good ideas we should consider, please find the `Issues` menu item at the top of this page and log either a `bug` or `feature request`. You may also `clone` this project, make changes and then log a `pull request` for us to consider using your work. Please read through the MIT License that governs this project.