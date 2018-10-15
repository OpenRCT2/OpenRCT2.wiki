If you have the original RollerCoaster Tycoon and its expansions, Corkscrew Follies/Added Attractions and Loopy Landscapes, you can point OpenRCT2 to those files in order to play the original scenarios. This will also load a couple of extra RCT1 sprites that will make certain roller coaster types look that little bit better.

## Step 1: Install RCT1

Install RCT1 and any expansions with their normal Windows installer.

For those running the game on macOS or Linux, you can extract the files from the RCT1 installer in the same way as that for RCT2, [following the instructions here](https://github.com/OpenRCT2/OpenRCT2/wiki/Installation-on-Linux).

## Step 2: Point OpenRCT2 to the RCT1 installation

Once you have the files installed/extracted, point OpenRCT2 to those files: Either via the options window, or by editing OpenRCT2's configuration by hand.

### Method 1: Via options window

Open the options window within OpenRCT2.

![](http://i.imgur.com/46zdBBi.png)

Go to the sixth tab (the spanner), and click the box under 'Path to RCT1 installation'.

![](http://i.imgur.com/TFcYvDv.png)

A folder selection dialog will pop up - navigate to the folder where your RCT1 files are and click 'Open'.

That's it - go back to the menu and you should see the original scenarios ready to play.

### Method 2: By editing configuration

Alternatively, you can point OpenRCT2 to RCT1 by editing the OpenRCT2 configuration files.

In the OpenRCT2 configuration directory (`~/.config/OpenRCT2/` on Linux), open `config.ini` with a text editor. Find this line:
```
rct1_path = ""
```
Add the full path to the RCT1 installation between the quotes. On Windows, directory separators `\` must be escaped as `\\`, therefore the RCT1 installation path might be:
```
rct1_path = "C:\\Program Files (x86)\\Hasbro Interactive\\RollerCoaster Tycoon"
```
On Linux, that path might be (replace `yourUserName` with your user name):
```
rct1_path = "/home/yourUserName/.wine/drive_c/Program Files (x86)/Hasbro Interactive/RollerCoaster Tycoon"
```
You only need one path to RCT1 here, even when you have RCT1 expansions installed. These expansions sit in the same directory as the base game. Save `config.ini`, start OpenRCT2, and the menu should offer the RCT1 scenarios.