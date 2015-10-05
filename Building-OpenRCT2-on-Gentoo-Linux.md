# This is likely very outdated and concerns mingw target only, please consult https://github.com/OpenRCT2/OpenRCT2/wiki/Building-OpenRCT2-on-Linux

## Compiling

1. Install crossdev and wine: ```emerge sys-devel/crossdev app-emulation/wine```
2. Build the mingw-w64 toolchain with: ```crossdev -t i686-w64-mingw32```. This will create a kind of "chroot" under ```/usr/i686-w64-mingw32/``` and install the cross-toolchain into ```/usr/bin/i686-w64-mingw32-[gcc,g++,...]```.
3. Either pull the anyc-overlay with layman ```layman -a anyc``` or copy the content of https://github.com/anyc/anyc-overlay/tree/master/media-libs/libsdl2-mingw into your local overlay ```/usr/local/portage``` (see [Gentoo Wiki](http://wiki.gentoo.org/wiki/Overlay)).
4. Cross-compile libsdl2: ```i686-w64-mingw32-emerge -av libsdl2-mingw```. This will install the library into ```/usr/i686-w64-mingw32/usr/``` hierarchy. The libsdl2 ebuild in the main tree won't do as it disables windows-specific parts.
5. Go into your OpenRCT2 directory and create a new folder "build". Go into ```build/``` and execute ```cmake -DCMAKE_TOOLCHAIN_FILE=../CMakeLists_mingw.txt -DCMAKE_BUILD_TYPE=Debug ..``` to create the Makefiles.
6. Execute ```make``` (or ```make -jX``` to compile in parallel with X processes) to compile OpenRCT.

## Execute

1. Go into the root directory of the repository and link the openrct2.dll from the build directory: ```ln -s build/openrct2.dll .```
2. Make sure the repository is accessible in wine (i.e. one of the "Drives" in ```winecfg``` contains the OpenRCT2 directory.
2. Start OpenRCT2: ```wine openrct2.exe```