# OpenRCT2 on Android
OpenRCT2 has support for Android, but it does require some additional steps of manual setup. This guide aims to help you set it up.

## Important to know
* The Android version is exactly the same as the "desktop" versions and has most of the same new features.
* Setup can be a bit challenging and finicky due to the differences between Android phones.
* User interface is not optimized for phones.
* Controls are not optimized for phones. (Currently: single tap is left-click, double tap is right-click)
* Plugins and multiplayer is only supported since v0.4.10 ([#21631](https://github.com/OpenRCT2/OpenRCT2/pull/21631)).
* Since v0.5.0 ([#26044](https://github.com/OpenRCT2/OpenRCT2/pull/26044)), downloading the OpenRCT2 data assets separately is not required anymore. If you want to play an older version than v0.5.0, [see here](#installing-openrct2-on-android-prior-to-v050).

**If you have experience with Android development and are interested in helping out, it would be highly appreciated!**

## Requirements
For running OpenRCT2, the following things need to be present on the phone:
* RCT2 assets;
* Installed OpenRCT2 app.

As of writing, the minimum required Android version is Android 7.0 ([SDK 24](https://github.com/OpenRCT2/OpenRCT2/blob/develop/src/openrct2-android/app/build.gradle#L22)).

If you want to play an OpenRCT2 version older than v0.5.0, you'll also need:
* [OpenRCT2 data assets](#installing-openrct2-on-android-prior-to-v050).

### RCT2 assets (required)
The Android version (just like other versions) requires assets from the original RCT2 game to work. This means you need to copy (parts of) the RCT2 desktop installation folder to your phone. 

Only original RCT2 or RCT Classic **desktop** versions (from GOG, Steam, CD-ROM, etc.) are supported. It's not possible to use the Android or iOS version of RCT Classic, due to OS-limitations put up by Google and Apple respectively.

There a few ways to get these files:
* a) Install RCT2 on a Windows computer and navigate to the installation folder.
   * Default Steam location: `C:\Program Files (x86)\Steam\steamapps\common\RollerCoaster Tycoon 2`.
   * Default GOG location: `C:\Program Files (x86)\GalaxyClient\Games\RollerCoaster Tycoon 2 Triple Thrill Pack`
   * Default CD location: `C:\Program Files (x86)\Infogrames\RollerCoaster Tycoon 2`
   * _These paths may be slightly different on different RCT2 versions, or different system configurations._
* b) If you own RCT on either Steam or GOG, but do not have access to a Windows computer: there's a few ways to get the files, like on MacOS described [here](https://docs.openrct2.io/en/latest/installing/installing-on-macos.html#from-a-gog-com-offline-installer) and the steps for Linux are described [here](https://docs.openrct2.io/en/latest/installing/installing-on-linux-bsd.html#getting-the-rct2-files-required).

The following folders from RCT2 are required and must be copied over: _'Data', 'ObjData'_

The following folders are optional: _'Landscapes', 'Saved Games', 'Scenarios', 'Tracks'_

The other folders and files are not used by OpenRCT2.

#### Steps
1. Get hold of the RCT2 asset folders from the game's installation folder as described above.
2. On your Android phone's main storage, create a folder called `rct2`.
3. Copy the RCT2 folders you need into this new `rct2` directory.
   - Tip: [how to transfer files between your computer & Android device](https://support.google.com/android/answer/9064445?hl=en)

**Result:** your `rct2` folder should look like the first and second screenshots in the reference image below.

### OpenRCT2 app
Most importantly, you will need the OpenRCT2 app.

#### Steps
1. [Download](https://openrct2.io/download) the Android APK on your phone. Make sure the version of the game is the same of the one that was used for the OpenRCT2 data files.
   * Make sure to get the download for "Android". It may be in the list under "Other artifacts" if you don't see it.
2. Launch the APK on your phone to install the app.
   * Your phone may complain the APK is untrusted. This happens to all APK's that are not installed through Google's Play Store. You can enable the "Allow unknown sources" setting to continue installation. Make sure to disable the setting again after the installation is complete.
3. Launch the app from your phone's home screen or app launcher.
4. Accept the permissions to read and write to disk (so the game can read the assets and create saved games).

**Result:** OpenRCT2 should launch, like shown in the fourth reference screenshot below.

The first launch may take some time, or crash once or twice, but after a while it should work. If you run into any errors, take a look at the [Potential problems](#potential-problems) section.

### Reference image
Your folders should look like this:

![Setup of folders](https://github.com/user-attachments/assets/270bdd97-25ae-48c2-9ee0-9f4145d8e50c)

The `openrct2` folder is only necessary prior to v0.5.0 ([see here](#installing-openrct2-on-android-prior-to-v050)). The `openrct2-user` folder should be automatically generated after you have launched the game and allowed permissions for access to the file system.

If everything is set up correctly, your game should launch like this:

![OpenRCT2 when ingame](https://github.com/user-attachments/assets/7bb6a3dd-52e7-4247-8314-46f57131c242)


### RCT1 assets (optional)
Just like on PC, you can also link RCT1/RCT Deluxe to also unlock the assets and scenarios from this game. You'll need to get a hold of these files in a similar fashion to the [RCT2 assets](#rct2-assets-required).

From this game, only the _'Data'_ folder is required to be copied.

The following folders are optional: _'Saved Games', 'Scenarios', 'Tracks'_

The other folders and files are not used by OpenRCT2.

#### Steps
1. Get hold of the RCT1/RCT Deluxe asset folders from the game's installation folder as described above.
2. On your Android phone's main storage, create a folder called `rct1`.
3. Copy the RCT1 folders you need into this new `rct1` directory.
   - Tip: [how to transfer files between your computer & Android device](https://support.google.com/android/answer/9064445?hl=en)

**Result:** your `rct1` folder should look like the first and third screenshot in the reference image above.

If RCT1 content does not show up, please refer to the [Original files](#original-files), [Paths](#paths), or [Configuration](#configuration) sections for more information. If the `rct1` and `rct2` folders are in the same directory, then their parent folder should have the same path as well.

## Savegames and other user content
Your savegames will be saved in the automatically created `openrct2-user` folder in the root of your phone's main storage. You can also put downloaded parks, tracks, custom scenery and other custom content here.

## Potential problems
### The scaling is way too big or way too small
It's possible that the initial scaling settings of the interface and the game are not matching your Android device. 

You have two options:
- Try to open 'Options' in the top right corner, or via the diskette in the top left corner while in a park.
- Edit the `config.ini` file in the root of the `openrct2-user` folder.

The option you're looking for is "Window scale factor" on the first tab of the Options window.

When editing `config.ini` instead:
 * If you have an Android app that can edit *.ini files, you can use that. But be careful because some apps that allow text styling may corrupt this file.
 * If you have the phone connected to a desktop via USB, you can copy the file off the phone to your desktop and edit it there with programs like Notepad. Afterwards copy the edited file back to the phone's storage.

Inside 'config.ini', find the `window_scale` property.
 * Bigger number is zooming in, e.g. `2.0` is double the zoom of `1.0`.
 * Smaller number is zooming out, e.g. `0.5 is half the zoom of `1.0`.
 * The screenshot above is taken at `window_scale = 3.5` on a Huawei P Smart 2019 with a 94.7 cm/6.21 inch screen and 1080 x 2340 display (415 pixels per inch).


### Language files
If you get the following popup:
> Failed to load language file! Your installation may be damaged.

You have installed the OpenRCT2 data files in the incorrect location, or these files are incomplete. Please review the steps for the [OpenRCT2 data files](#OpenRCT2-data-files) again. If that does not work, please review the technical chapter about [Paths](#Paths).

### Original files
If you get the following popup:
> OpenRCT2 needs files from the original RollerCoaster Tycoon 2 in order to work. Please set the "game_path" variable in config.ini to the directory where you installed RollerCoaster Tycoon 2, then restart OpenRCT2.

1. Go to the 'openrct2-user' folder on the phone's main storage. This folder is automatically created after you launch the app for the first time.
2. Open 'config.ini'.
   * If you have an Android app that can edit *.ini files, you can use that. But be careful because some apps that allow text styling may corrupt this file.
   * If you have the phone connected to a desktop via USB, you can copy the file off the phone to your desktop and edit it there with programs like Notepad. Afterwards copy the edited file back to the phone's storage.
3. Inside 'config.ini', find the `game_path` property.
4. Ensure this is set to `"/sdcard/rct2"` or `"/storage/emulated/0/rct2"` (should work for most phones).

Note: on most phones, `sdcard` refers to the internal storage instead of an external SD-card. It's a confusion quirk.

Example of the final setting:
```
game_path = "/sdcard/rct2"
```

Make very sure there are no typos in `rct2`. We've seen many times that people accidentally type it as `rtc2`, which is not the same as `rct2`!

If it still does not work, you have installed the RCT2 assets in the incorrect location, or the assets are incomplete. Please review the steps for the [RCT2 assets](#RCT2-assets) again. If that does not work, please review the technical chapter about [Paths](#Paths).

### Mismatched g2.dat size (or sprite or text issues)

This error should only be possible on versions prior to v0.5.0.

If you launch the game and you get a warning about "Mismatched g2.dat", or there are some sprite or text issues (like all 'L' characters replaced with something else), then you have installed OpenRCT2 data files from a different version than what the APK is.

- When using the release version APK; use the OpenRCT2 data files from the exact same release version.
- When using the develop version APK; use the OpenRCT2 data files from exact same develop version and commit hash. The commit hash is the scrambled text that comes after the version number, for example in `v0.4.5-ed875a1` the commit hash is the `ed875a1` part. **Both the APK and the data files must have the same commit hash.**

For more information, see [OpenRCT2 data files](#OpenRCT2-data-files).

## Technical information
### Paths
By default the app searches for its asset and data files under `/sdcard` which is often an alias for `/storage/emulated/0`. This location is internal to the Android operating system and often the path where your main storage device gets mounted. On newer Android phones this is often the internal storage device, but on older phones it might be the actual external SD-card.

If the OpenRCT2 app cannot find the required files, despite trying all previous steps:
* It might help to try moving the files to other storage devices on your Android.
* Try to figure out for your specific phone where `/sdcard` maps too.
* Try to figure out what path maps to your favourite storage device and set it in the [Configuration](#Configuration).

### Configuration
Similar to the desktop versions, you can edit `/openrct2-user/config.ini` to reconfigure settings that are not in the ingame options window.

Some examples:
* `game_path`: where the RCT2 asset files are located.
* `rct1_path`: where the RCT1 asset files are located, if you want to link RCT1 as well.

### Launching from ADB
If you have the ADB (Android Debug Bridge) commandline tool installed, you can launch the game with `am` (activity manager) to pass in additional arguments, like `--verbose`:
```
adb shell am start \
    -a android.intent.action.MAIN \
    -n io.openrct2.debug/io.openrct2.MainActivity \
    --esa commandLineArgs --verbose,--rct2-data-path="/sdcard/rct2"
```
Following `commandLineArgs`, is the comma-seperated list of arguments for OpenRCT2.

To read out the logs, you can run this in your terminal:
```
adb logcat --regex="(?i)openrct2"
```

More info regarding ABD [here](https://developer.android.com/studio/command-line/adb).

## Installing OpenRCT2 on Android prior to v0.5.0

The Android versions prior to v0.5.0 do not ship with the OpenRCT2 data files. For these versions, you will need to get them from a desktop version of OpenRCT2 and copy these files to your phone manually, like with the RCT2 assets.

**Note: these files need to be from the same version as the OpenRCT2 Android app.**

There are a few ways to get these files:
* a) Get them from an already installed OpenRCT2 on a desktop computer, which is the same version as the Android app you are planning to download.
   * If you use the OpenRCT2 Launcher on Windows, the data file folder is `Documents/OpenRCT2/bin/data`.
* b) Download a Windows portable ZIP with the correct version from the [website](https://openrct2.io/download). 
   * Click "View all versions" for the variant that matches your APK (release or develop), scroll down to "Other artifacts". 
   * Once downloaded, the data files are in the folder called _'data'_.

This folder contains the following required folders and files: _'language', 'object', 'sequence', 'shaders', 'fonts.dat', 'g2.dat', 'tracks.dat'_

#### Steps

1. Get a hold of the OpenRCT2 data files as described above.
2. On your Android phone's main storage, create a folder called `openrct2`.
3. Copy the requires OpenRCT2 folders and files into this new `openrct2` directory.

**Result:** your `openrct2` folder should look like the first and second screenshot in the reference image below.

Your folders should look like this:
[![OpenRCT2 required folders prior to v0.5.0.](https://i.imgur.com/X3mqnjc.png)](https://i.imgur.com/X3mqnjc.png)

