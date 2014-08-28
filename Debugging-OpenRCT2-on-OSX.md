When debugging with `winedbg`, you probably found out that you can't:

  1. Set break/watch points (not even using the literal address),
  2. Use debug symbols.

To debug OpenRCT2 with these features, a particularly strange setup has to be used. I've been searching for ways to debug cross-compiled MinGW executables, and finally found this StackOverflow post: http://stackoverflow.com/questions/3720434/can-gdb-be-used-on-a-cross-compiled-win32-application-on-the-target-platform

In summary, the setup is as follows:

  1. Use a `gdbserver` executable compiled with **i686-w64-mingw32** as **host** (So when you've compiled `gdbserver`, the result is `gdbserver.exe`)
  2. Use a `gdb` executable compiled with **i686-w64-mingw32** as **target** (So the "host" is native)
  3. Start `gdbserver.exe` using wine, e.g.: `wine gdbserver.exe :0 openrct2.exe`
     A port number will now be shown, this is the port you should connect to in step 4.
  4. Start `gdb` and connect to the server with `target remote :[gdbserver-port-number]`
  5. run `set sysroot /path/to/sysroot` (most of the time this is `~/.wine/drive_c`)
  6. run `set solib-search-path`

After this, you can set breakpoints as you like!