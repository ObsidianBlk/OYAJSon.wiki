### OYAJSon - ObsidianBlk's Yet Another JSon library
This is a simple C++11 library for creating, managing, and parsing JSon.

I wrote this so that I can include a very simple JSon system into my projects that I was intimately familiar with.

This library does not require any additional C++ libraries and should compile on Linux, Mac, and Windows systems.

_NOTE: Only tested on Linux so far._

### Compiling
A simple test program can be compiled using cmake or the Code::Blocks project included in the repo. Otherwise, it can be included in any project directly.

**WARNING:** This project includes a pre-compile script (*nix, Bash) that generates the file OYAJSon_version.cpp which contains the version number of the library. Compiling the library and test program with Code::Blocks or cmake re-generate this file.

_NOTE: For Windows users, compiling via mingw should work._

### Usage
More to come soon. For now, just take a look at main.cpp and the JSonValue class documentation in OYAJSon.h