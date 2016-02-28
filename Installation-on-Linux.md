Once you have compiled the game, you will need assets to properly launch it.

This page will guide through ways you can use to provide said assets.

# OpenRCT2-specific files

We use a file called `g2.dat` to provide few graphic assets we need. To create the file, use `g2` target:

```
make g2
```

The file needs to be with the OpenRCT2 data directory. We search for few paths: `data/`, `/var/lib/openrct2`, `/usr/share/openrct2` and you can specify your own path with `--openrct-data-path=path`.

# Installing the game

## GOG

GOG installers are simply self-extracting archives, packaged to Win32 PE.

If you bought the game on GOG, you can either download it via website or using [`lgogdownloader`](https://github.com/Sude-/lgogdownloader) (check if your distribution already has a package available).

To extract files from installer, you will need to use `wine` to launch it or use [`innoextract`](http://constexpr.org/innoextract/) (again, check if your distribution has a package available already).

In future, perhaps using GOG Galaxy client would also become an option.

## Steam

If you bought the game through Steam, you will have to use their client to download the files.

### Wine

If you wish to use `wine`, please read how to install Steam on Linux, most comprehensive guides are:
* [Valve Developer Community](https://developer.valvesoftware.com/wiki/Steam_under_Linux)
* [ArchWiki](https://wiki.archlinux.org/index.php/Steam/Wine)

Using `wine` version has the game listed in GUI, just click install and remember where to have you decided to install it.

### Native

When using native client, *with GUI* you can only install the games that match your current platform. RCT2 is not listed as available for Linux (*aka SteamOS*), so you won't see an 'Install' button.

You will have to launch Steam with console enabled:
```
steam -console
```
If you're using OS X, this command is a little different. Assuming you have Steam installed in the default location, run:
```
/Applications/Steam.app/Contents/MacOS/steam_osx -console
```

You should now see additional "tab" in the top menu called `CONSOLE`. If you have `steam://` links installed, you can also try using [steam://open/console](steam://open/console)

Once in console, execute this command:
```
download_depot 285330 285331
```
Console should reply:
```
Downloading 1109 MB
```
When the download is complete, you should get following message:
```
Depot download complete : /home/<username>/.local/share/Steam/ubuntu12_32\steamapps\content\app_285330\depot_285331
```
There are a lot of small files and it can take a while to download them all, even on good link and with ssd. Remember, the game will not show up in your `installed` games list.

## Retail

Use `wine` to execute Windows installer if there is any or copy the files if they are available like that.

If the retail copy uses a Windows InstallShield installer, then it is possible to extract the necessary data without wine using a program called [unshield](https://github.com/twogood/unshield). For the instructions below, I'm going to assume that `$INSTALLDIR` is the directory where the disc is mounted and `$EXTRACTDIR` is the directory you want the extracted data to go. You can set these as a bash variable (ex. `INSTALLDIR=/path/to/installer`) or just replace them before running.

First download [unshield](https://github.com/twogood/unshield) and `cd` into it. Then run the following commands:

```
cmake .
make
src/unshield -g Minimum -d "$EXTRACTDIR" x "$INSTALLDIR/data1.hdr"
cp -R "$INSTALLDIR/Data/" "$EXTRACTDIR/Minimum/Data"
mv "$EXTRACTDIR/Minimum" "$EXTRACTDIR/RCT2"
```

# Putting assets in proper places

As of 2015-10-07, the game still need the `openrct2.exe` provided with the project, it has to be available in your current directory.

Regardless of how have you installed the game in the first place, in your current directory you also need to have following paths (they can be symlinked) available:
* `data` -> `OpenRCT2/data`
* `Data` -> `RCT2/Data`
* `ObjData` -> `RCT2/ObjData`
* `Scenarios` -> `RCT2/Scenarios`
* `Tracks` -> `RCT2/Tracks`
* `Landscapes` -> `RCT2/Landscapes`