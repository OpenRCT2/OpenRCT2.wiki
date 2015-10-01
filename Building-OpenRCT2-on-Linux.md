## Building
Recently (in Sept 2015) OpenRCT2 build system has undergone quite a big overhaul.

This was done in relation to new targets becoming available, mostly Linux.

As you can now build OpenRCT2 for native system (well, an x86-compatible system is required), this has become a default setting. You can still build using mingw quite easily.

### MinGW
To build using mingw toolchain, you will need the toolchain itself, cmake and some basic system utilities you likely already have (bash, unzip, wget, sha256sum).

The `install.sh` script should largely handle that case. Said script should also download latest version of zip including precompiled libraries we use in the project and copy extracted contents to places where you could expect to find them.

Keep in mind we have no capacity to test the script thoroughly and while some caution and code review has been applied, don't come crying if it eats your homework, but rather submit a patch.

The most competent part of the script has been written to support travis, if in doubt do as travis would do.

Consult build matrix in `.travis.yml` or study `CMakeLists.txt` file to see what options are there, but in most basic case you should be fine with just
```
export OPENRCT2_CMAKE_OPTS="-DCMAKE_TOOLCHAIN_FILE=../CMakeLists_mingw.txt" TARGET=windows
```

`build.sh` is (roughly) just a fancy wrapper for
```
cmake -DCMAKE_BUILD_TYPE=Debug $OPENRCT2_CMAKE_OPTS ..
make
```
You can use either the script or invoke make directly.

To launch the game, you would simply start `openrct2.exe` using wine or windows.

### Linux
To build natively on Linux, you will need a set of libraries set up. Since most distributions come with a package manager, we expect you to use that. Required libraries include:
* `SDL2`
* `SDL2_ttf`
* `speex`

Optional are:
* `curl`
* `openssl`
* `jansson`

The exact package names will differ from distribution to distribution, but here's a short list of the common ones:
* Debian (tested continuously on Ubuntu 14.04, as provided by travis):
```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install --no-install-recommends -y --force-yes cmake libsdl2-dev:i386 libsdl2-ttf-dev:i386 gcc-4.8 pkg-config:i386 g++-4.8-multilib gcc-4.8-multilib libjansson-dev:i386 libspeex-dev:i386 libspeexdsp-dev:i386 libcurl4-openssl-dev:i386 libcrypto++-dev:i386
wget https://launchpad.net/ubuntu/+archive/primary/+files/libjansson4_2.7-1ubuntu1_i386.deb
wget https://launchpad.net/ubuntu/+archive/primary/+files/libjansson-dev_2.7-1ubuntu1_i386.deb
sudo dpkg -i libjansson4_2.7-1ubuntu1_i386.deb
sudo dpkg -i libjansson-dev_2.7-1ubuntu1_i386.deb
```
* Arch (tested continuously with our own dockerfile and then travis)
```
yaourt -S --noconfirm lib32-jansson lib32-curl lib32-sdl2 lib32-sdl2_ttf lib32-speex
```
* Fedora (provided by one of our users):
```
sudo dnf install jansson-devel jansson-devel.i686 SDL2_ttf-devel SDL2_ttf-devel.i686 speex-devel speex-devel.i686 libcurl-devel libcurl-devel.i686 glibc-devel glibc-devel.i686 mingw32-gcc-c++ gcc gcc-c++ cmake
```

As mentioned earlier, we also have a dockerfile. This is useful when you cannot easily install i386 packages alongside x86_64 ones *cough Ubuntu cough*.

To later run the binary, some filesystem preparation is required.

Assets are expected to be in specific places, so to launch it, following needs to satisified:
* $build/data/ has to have contents of $RCT2/Data/
* $build/data/ (same as above) has to have contents of $repo/data/
* $build/ObjData/ has to have contents of $RCT2/ObjData/
* $build/../openrct2.exe has to be $repo/openrct2.exe (as of 976ea0d)
Keep in mind you can symlink stuff and that filesystems are case sensitive!
You can copy more of required data to possibly improve your experience.