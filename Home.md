Welcome to the Questers wiki!

## Introduction

Questers is a very simple text-based gaming engine, written in Python 3. It consists of 2 files:
* `questers.config` - contains logic of the game.
* `questers.py` - interprets the logic configured within the `questers.config` file.

## History

My 12-year old and 10-year old sons wanted to learn to code, to write their own game. They were not quite ready yet, to learn Python. So, as an interim measure, I wrote a simple text-based gaming engine, which they in turn could configure. They chose to call it Quester. It brings them much joy, to configure the `questers.config` file and see the gaming logic change upon execution.

## Installation

Download the 2 files:
* `questers.config`
* `questers.py`
The easiest way to get hold of them, is to visit the github project page:
* `https://github.com/scribas/questers`
On the right-hand side is a green `Clone or Download` button. If you click on it, a `Download ZIP` option appears. Choose this and unzip the file into the same folder you create on your harddrive. 

To run the python files, please download the 64-bit Python 3 package at:
* `https://www.python.org/`

Python is available for Windows, Mac and Linux. While installing the package, make sure to allow the installation to add python to the operating system path, so that the command `python` will be recognised as a valid command, regardless of where you launch it from.
  
To launch the questers applicaton, either double-click on the `questers.py` file, or open a terminal, change the directory to the correct location, where the files are situated and execute:
* `python questers.py`

This will launch the application, which will read in the `questers.config` file and execute the game logic.

## Configuration

The configuration file `questers.config` contains the game logic. The file may contain any number of empty rows or informational text, which will be ignored. Rows containing logic must contain exactly 4 parameters, separated by pipe symbols:
* `SCENE ID` - This is a scene number that  
* `SELECTION` 
* `TEXT OR DESTINATION (T or D)` 
* `TARGET INFO`
