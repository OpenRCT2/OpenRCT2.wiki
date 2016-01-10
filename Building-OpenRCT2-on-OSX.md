To build natively on OS X, you will need a set of libraries set up. This guide assumes you already have the following installed:

- a copy of the game files, downloaded onto your machine.
- OS X Developer Tools
- [Homebrew](http://brew.sh/) / MacPorts / Fink
- Optional: Xcode

## Installing libraries

We'll install dependent libraries through a package manager using the Terminal. For Homebrew, run the following command:
```
$ brew install cmake sdl2 sdl2_ttf speex openssl jansson libpng
```
MacPorts (`port`) and Fink (`apt-get`) are analogue.

## Building OpenRCT2

Here, you have a choice. You can use Xcode to build the project, or use `cmake` to build it through the Terminal.

### Using cmake

Navigate to the directory OpenRCT2 is in (`cd`), then make a build directory and invoke `cmake`:
```
$ cd path/to/OpenRCT2
$ mkdir build
$ cd build
$ cmake ..
```

If any libraries are missing, you will see an error message. Adjust as needed, then build:
```
$ make
```

If this is your first time building, you'll have to build the `g2.dat` object file, too:
```
$ ln -s ../data
$ make g2
```

This will likely fail the first time, as you will need to set the path to the original game's data files in `~/Library/Application Support/OpenRCT2/config.ini`. This file will be created when running OpenRCT2 for the first time, which `make g2` does.

Open the config.ini file in your favourite editor and adjust the following line to match:
```
game_path = "/absolute/path/to/RCT2"
```

Don't forget to `make g2` again.

### Using Xcode

...


## Running OpenRCT2

Fire up the binary or application you just built. You should be good to go!

That's it! If you run into problems please paste all of the information you have into a github issue and we'll take a look.