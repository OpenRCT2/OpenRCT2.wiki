# Requirements
* Windows 7 / 8 / 10
* Visual Studio 2019 (Enterprise / Professional / [Community (Free)](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip))
* [[7-Zip](https://www.7-zip.org/](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip)) (for deployment only)
* [NSIS](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip) (for deployment only)

# Building
1. Check out the repository. This can be done using [GitHub Desktop](https://desktop.github.com) or [other tools](https://help.github.com/articles/which-remote-url-should-i-use).
2. Open a new `Developer Command Prompt for VS 2019`, then navigate to the repository (e.g. `cd C:\GitHub\OpenRCT2`).
3. Run:
   1. `msbuild openrct2.proj /t:build /p:platform=x64` for 64-bit version.
   2. `msbuild openrct2.proj /t:build /p:platform=Win32` for 32-bit version.
4. Run the game: `bin\openrct2`.

Once you have ran msbuild once, further development can be done within Visual Studio by opening `openrct2.sln`.

### Notes:
* If you get errors when building the game, or graphics appear to glitch, your project might need to update its dependencies. Run the msbuild again to update your dependencies.
* If you're using Visual Studio, open `openrct2.sln` and be sure to right click on `openrct2-win` in 'Solution Explorer' and choose 'Set as StartUp Project'. Then debug it in x64 mode. This will build the game correctly.
* If step 3 fails, try to open `openrct2.sln` and see if Visual Studios ask for extensions needed for the project.

### Other examples:
```
set platform=x64
msbuild openrct2.proj /t:clean
msbuild openrct2.proj /t:rebuild /p:configuration=release
msbuild openrct2.proj /t:g2
msbuild openrct2.proj /t:PublishPortable
```
