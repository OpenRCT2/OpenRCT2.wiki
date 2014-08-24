For the moment, the game is tied to Windows and the Windows build system, so you'll need to run Visual Studio/Windows in a virtual machine. 

### Mac

It's actually really easy to get OpenRCT2 running on Mac! You will need:

- a copy of the game files, downloaded onto your machine.
- Wine
- OS X Developer Tools

Here follows a step by step instruction:

1. Open the Terminal, navigate to the directory containing OpenRCT2, then run:
    
        $ bash install.sh

   The script will install MinGW tools (binutils, cross-compilers, headers and libraries), MinGW SDL2 and a MinGW version of pkgconfig to /usr/local/. Furthermore it will install wine, cmake, and wget (needed for script).

2. Append `/usr/local/mingw-w32-bin_i686-darwin/bin/` to your `PATH` variable. Do this by adding the line `export PATH=/usr/local/mingw-w32-bin_i686-darwin/bin/:$PATH` to your .bashrc, .bash_profile or /etc/bashrc.

3. Run `bash build.sh`

4. Create a symbolic link for the `openrct2.dll`

   ```
   $ ln -s build/openrct2.dll
   ```

The next time you run it all you have to do is run:

```
$ bash build.sh && wine openrct2.exe
```

That's it! If you run into problems please paste all of the information you have into a github issue and we'll take a look.

#### Getting a Windows VM up and running

This isn't really recommended because the performance is so much worse than it is when running with Wine. However sometimes using Visual Studio can be useful to detect errors and things. Here are instructions if you'd like to do that.

1. Download VirtualBox from here: https://www.virtualbox.org/wiki/Downloads

2. Get a Windows 7 virtual machine instance from here: https://github.com/xdissent/ievms

    ```bash
    curl -s https://raw.githubusercontent.com/xdissent/ievms/master/ievms.sh | env     IEVMS_VERSIONS="10" bash
    ```

    (This will download ~15GB of files onto your machine)


3. In VirtualBox click "Start"

3. Download Github for Windows, or similar, and check out OpenRCT2 inside of your virtual machine.

4. In the VM download Visual Studio 2013 Express for Windows Desktop from here: http://www.visualstudio.com/de-de/downloads/download-visual-studio-vs#DownloadFamilies_2 (just google "visual studio 2013 express"). Run the smaller .exe which will open the ISO and extract it in your VM.

5. Open Visual Studio 2013 Express. Click "Open Solution", navigate to OpenRCT2 folder, click the "projects" folder and open the solution.

6. Click "Build"

7. At this point I had trouble with various different header files not being included by Visual Studio, including (not limited to) `dsound.h`, `windows.h`, also `ShlObj.h` which might have just been corrupted on my own machine, but had some very odd goings-on around line 2900 that prevented the whole thing from compiling.

    Follow the instructions here: http://www.curlybrace.com/words/2012/12/17/setting-global-c-include-paths-in-visual-studio-2012-and-2011-and-2010/, you'll want to add `C:\Program Files\Microsoft SDKs\Windows\v7.1A\(Bin/Include/Lib) to the relevant properties in that list. You can verify these are the right file locations by running

        dir dsound.h /b/s

    from the root of your filesystem.