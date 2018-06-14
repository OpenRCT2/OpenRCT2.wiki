_This page is a work in progress by Gymnasiast._

As of 10 January 2016, OpenRCT2 needs some files from RCT2 in order to run. This page describes which files you need and where to retrieve them.

## Two approaches
You can either do a full install of RCT2 and point OpenRCT2 to its files, or only extract the files you want in order to conserve disk space. If you belong to the first group, you can now skip to _How to retrieve_.

## Required and optional files
_Note: this represents the needed files as of 10 January 2016._

* Data:
  * Required: g1.dat
  * Optional: CSS1.DAT and CSS2.DAT (sound effects)
  * Optional: CSS3.DAT - CSS9.DAT, CSS11.DAT - CSS15.DAT and CSS18.DAT - CSS46.DAT (music styles)
  * Optional: CSS17.DAT (title screen music)
  * Optional: CSS17.DAT from RCT1, renamed to CSS50.DAT, which enables you to have the RCT1 title screen music.
* ObjData:
  * Required: The 772 default RCT2 objects. Easy to identify by sorting on date, since all 772 have a similar timestamp (usually from 2002 or 2003).
  * Optional: The ObjData from Wacky Worlds, Time Twister and any custom content you like.
* Scenarios:
  * Required: If you use the OpenRCT2 title sequence, no scenarios are needed. Six Flags Magic Mountain.SC6 is needed for the RCT2 title sequence.
  * Optional: The standard scenarios from RCT2, and any custom scenarios you like. If you want the RCT1 scenarios, you can use the excellent conversions found here: http://www.mediafire.com/download/3cw47sd2wt3hues/ExactRCT1Recreations.zip
Or the original scenarios from RCT1.
* Tracks:
  * Required: None.
  * Optional: The entire Tracks folder (with the *.TD6 files), which will enable you to select prebuilt rides if you don't want to create them all manually. Note though that these will **not** work in multiplayer. 

If you place those files in the OpenRCT2 folder, it should automatically detect them.

## How to retrieve
The method to retrieve the files varies, as it depends on your operating system (Windows, OS X and various Linux distributions are supported) and your RCT2 media.
* Disk version
* [GOG version](https://www.gog.com/game/rollercoaster_tycoon_2)
* [Steam version](http://store.steampowered.com/app/285330/)
* Existing install
* Mini game (follow these instructions if you don't own RCT2)

### Disk version
On Windows, the easiest way is to install RollerCoaster Tycoon 2 and simply point OpenRCT2 to the install directory. On Linux (and possibly macOS?), copy the file `data2.cab` from the CD to a place where you want to extract the files. Then you can use a tool called `unshield` like this:

```unshield -d extracted/ x data2.cab```

If unshield throws a `Failed to open data2.cab as an InstallShield Cabinet File`, try 

```unshield -d extracted/ x data1.hdr``` 

instead.

This will create a directory "extracted", in which you'll find another directory called "Default_File_Group". That directory contains all the required files.

### Existing install
### Mini Game 
RollerCoaster Tycoon 2: Mini Game (RCT2:MG) is a demo released by Infogrames in 2002. It can be used to play OpenRCT2 if you don't own RCT2. However, there are some caveats:
* It does not contain all ObjData. This will prevent many scenarios and saved games from opening.
* It lacks most scenarios, including Six Flags Magic Mountain, so you can't use the original RCT2 title sequence - the OpenRCT2 will mostly work, however.
* Its scenarios use a different checksum algorithm, which means they will be detected as corrupt. To use them, you must enable the "Allow loading files with incorrect checksums" option.

#### Obtaining the Mini Game
It can be obtained at no cost from some game sites or one of the following links:
* [Archive.org mirror] (https://archive.org/download/RollerCoasterTycoon2Demos/RCT2_Demo.exe),
* [OpenRCT2.org website](https://openrct2.org/download-demo),
* [Mega.nz mirror](https://mega.nz/#!P8IgzJbB!wBIT90AXReO8VgrF53ulAHctrRWMsvmy0g1HPLv1T3M),
* [Download Free Games mirror](http://www.download-free-games.com/dl/rollercoaster_tycoon2).

#### Using its assets
Install the Mini game. Then either point OpenRCT2 to its folder or copy the required files 