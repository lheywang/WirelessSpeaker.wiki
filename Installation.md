# Installation

How to deploy the software on your recently fabricated (or bought) hardware ?

There is multiples ways to deploy the speaker, and all of them end up to the same point.
- Compiling your whole software
- Using a precompiled binaries, found on the releases.

In any case, the software is designed to be standalone, it doesn't need any dependencies to be installed on the target.

For beginners and user who only want a working system, I recommend the second option, since it doesn't need to install a lot of things !

## Base setup
All of this tutorial is expecting that your in possession of the final hardware, with a configured raspberry-pi.
This include an installed OS (Raspian lite is recommended, since it doesn't package useless functions here).
This also include a configured SSH access to it (or any other way to convey data to the Pi).

On the computer side, any PC is fine for the precompiled binary. If you wish to compile your own, you're going to need Linux (a bare one, or WSL).

## Compiling
For user who are using a precompiled binary, skip this paragraph.

### Tools installations
On the main repo, under the scripts directory there is some shell scripts to install the tool suites.
There is two install scripts, install and install-dev. The last one is aimed to developper who want to become active on the projects. Just run the install script for now.

### Compiling the software
All of the software relies on makefile and any other automated build tools.
Go on the root of the project, and type : make all. 

This shall compile the whole project. It may take few seconds, depending on the speed of your PC and the number of cores.

If no errors where triggered, you're done !

## Installation
