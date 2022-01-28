This is not written by the author. It is written in 2022, so things may change still.

First, a word of advice for those trying to get this to run on Windows OS. Don't bother; it's quicker just to install Ubuntu (or another Linux distro).

This game is not compiled yet, so you'll have to do it yourself, but fear not even if you have no idea how to compile c++ at all. First, you'll need to install the necessary packages if you don't already have them.
On Ubuntu, the four packages needed for the game to work can be installed with the following commands in the terminal.
* `sudo apt install gdb`
* `sudo apt install make`
* `sudo apt install g++`
* `sudo apt install libncurses5-dev libncursesw5-dev`.

If you get a compilation error, change `#include<math.h>` to `#include<cmath>` in `world.cpp`.

After everything is finished, it's a simple matter of navigating to your edigotia directory, and typing in the terminal `make` and `gdb ./edigotia` in order to run the game.