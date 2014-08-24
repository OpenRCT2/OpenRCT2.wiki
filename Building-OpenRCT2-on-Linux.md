## Building
Compiling on Debian-based systems is quite simple, and can be done using the install.sh script in the root project directory. Users of a different Linux distribution are encouraged to adapt the script to also work for other systems, so that others may benefit from that. It may be as simple as replacing the install command for the packages with the package manager of your system.

1. Run `$ bash install.sh && bash build.sh`

2. Create a symbolic link for `openrct2.dll` in the root directory:

   ```
   $ ln -s build/openrct2.dll
   ```

3. run `$ wine openrct2.exe`

## What the install script does
1. Install required packages with your package manager, e.g., for Ubuntu:
 ```
 apt-get install binutils-mingw-w64-i686 gcc-mingw-w64-i686 g++-mingw-w64-i686 wine cmake
 ```
  
   _I also needed `apt-get install libc6-dev-i386`_


2. Fetch precompiled SDL2 + headers for MinGW:
 ```
 export SDL2_PV=2.0.3
 wget http://libsdl.org/release/SDL2-devel-${SDL2_PV}-mingw.tar.gz
 tar -xzvf SDL2-devel-${SDL2_PV}-mingw.tar.gz
 ```

3. Fix SDL2 2.0.3 bug:
 ```
 wget "https://github.com/anyc/anyc-overlay/raw/master/media-libs/libsdl2-mingw/files/libsdl2-mingw-2.0.3-fix-platform-detection-for-mingw.patch"
 pushd SDL2-${SDL2_PV}/i686-w64-mingw32/include/SDL2/
 patch -p2 < ../../../../libsdl2-mingw-2.0.3-fix-platform-detection-for-mingw.patch
 popd
 ```
4. Push it into the expected directory:
 ```
 mkdir -p /usr/local/cross-tools/
 mv SDL2-${SDL2_PV}/i686-w64-mingw32 /usr/local/cross-tools/
 ```

5. Build a wrapper that looks for the sdl2.pc file in the new directory
 ```
 echo -e "#! /bin/sh\nexport PKG_CONFIG_LIBDIR=/usr/local/cross-tools/i686-w64-mingw32/lib/pkgconfig\npkg-config \$@" > i686-w64-mingw32-pkg-config
 chmod +x i686-w64-mingw32-pkg-config
 mv i686-w64-mingw32-pkg-config /usr/local/bin/
 ```
6. Actually build OpenRCT2:
 ```
 mkdir build
 pushd build
 cmake -DCMAKE_TOOLCHAIN_FILE=../CMakeLists_mingw.txt -DCMAKE_BUILD_TYPE=Debug  ..
 make
 popd
 ```

 or use `make -jX" to build in parallel with X processes.

## Execute

1. Go into the root directory of the repository and link the openrct2.dll from the build directory: ```ln -s build/openrct2.dll .```
2. Make sure the repository is accessible in wine (i.e. one of the "Drives" in ```winecfg``` contains the OpenRCT2 directory.
2. Start OpenRCT2: ```wine openrct2.exe```