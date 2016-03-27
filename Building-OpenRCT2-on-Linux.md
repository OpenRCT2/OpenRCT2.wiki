Recently (in Sept 2015) OpenRCT2 build system has undergone quite a big overhaul.

This was done in relation to new targets becoming available, mostly Linux.

As you can now build OpenRCT2 for native system (well, an x86-compatible system is required), this has become a default setting. You can still build using mingw quite easily.

This page tells you how to build the project. For instructions on how to get assets and run it check https://github.com/OpenRCT2/OpenRCT2/wiki/Installation-on-Linux.

## Required Packages (General)
To build natively on Linux, you will need a set of libraries set up. Since most distributions come with a package manager, we expect you to use that. Required libraries include:
* `SDL2`
* `SDL2_ttf`
* `speexdsp`
* `fontconfig`
* `jansson`

Optional are:
* `curl`
* `openssl`

## Apt-Get (Debian, Ubuntu)

This solution is tested continuously by Travis.

The exact package names will differ from distribution to distribution, but here's a short list of the common ones:
```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install --no-install-recommends -y --force-yes libjansson-dev:i386 \
    cmake libsdl2-dev:i386 libsdl2-ttf-dev:i386 pkg-config:i386 gcc-multilib \
    g++-multilib libspeex-dev:i386 libspeexdsp-dev:i386 libcurl4-openssl-dev:i386 \
    libcrypto++-dev:i386 libfontconfig1-dev:i386 libfreetype6-dev:i386
```
This listing should work on Debian and Ubuntu.

If your `jansson` package is older than 2.7, you will need to use the one from newer ubuntu version. It should install without any additional dependencies.
```
wget https://launchpad.net/ubuntu/+archive/primary/+files/libjansson4_2.7-1ubuntu1_i386.deb
wget https://launchpad.net/ubuntu/+archive/primary/+files/libjansson-dev_2.7-1ubuntu1_i386.deb
sudo dpkg -i libjansson4_2.7-1ubuntu1_i386.deb
sudo dpkg -i libjansson-dev_2.7-1ubuntu1_i386.deb
```

###libpng###

You can probably get working libpng from here: https://github.com/dimensio/libpng16-deb or from our PPA: https://launchpad.net/~openrct2/+archive/ubuntu/nightly which I (janisozaur) maintain.

If this does not work for you, try manual installation.

####Manual installation####
First, install libpng-dev. Now, OpenRCT2 needs libpng16-dev as well, but these are conflicting packages. To solve this, you will have to download and build them yourself. I've tested this with https://sourceforge.net/projects/libpng/files/libpng16/1.6.21/ but you can use the newest version at https://sourceforge.net/projects/libpng/files/libpng16/ if you so wish. 
First, cd into /tmp (this will clear on reboot, so either compile it entirely without rebooting or put it somewhere else), and run:
```
wget https://sourceforge.net/projects/libpng/files/libpng16/1.6.21/libpng-1.6.21.tar.xz/download
```
Figure out what it saved that as, and tar -xvf it. Here's an example
```
tar -xvf libpng-1.6.21.tar.xz\?r\=https%3A%2%2Fsourceforge.net%2Fprojects%2Flibpng%2Ffiles%2Flibpng16%2F1.6.21%2F
```
Now, continue on
```
cd libpng-1.6.21
./configure
```
Find out what libraries this will error because you havn't installed and install them. For me, debian jessie gave no issues, but a peppermint VM it needed the zlib1g-dev package (saying it needed zlib)
```
make check
sudo make install
```
Now you should have these libraries.  
[verifcation: - please try verifying this
varified built libpng & RCT2 & ran on Debian Jessie 32-bit
varified built libpng but RCT2 nor libpng/rct2 run on Peppermint virtualboxed 64-bit]

## pacman/yaourt (Arch)

This solution is tested continuously with our own dockerfile and then travis.

As with other distros, you'll need gcc capable of producing 32-bit binaries. The package is called `gcc-multilib`, but it conflicts with `gcc` which you probably have installed already. 

1. First install [yaourt](https://wiki.archlinux.org/index.php/Yaourt#Installation).

2. [Enable 32-bit libraries](https://wiki.archlinux.org/index.php/Multilib#Enabling).

3. Run the following commands (Replaces gcc with gcc-multilib, and installs cmake):
    ```
    sudo pacman -Rdd gcc gcc-libs
    sudo pacman -S gcc-libs-multilib gcc-multilib cmake git
    ```
4. Install these packages (uses yaourt to install the remaining required packages):

    ```
    yaourt -S lib32-jansson lib32-curl lib32-sdl2 lib32-sdl2_ttf \
        lib32-speex lib32-fontconfig
    ```

When running yaourt, you **MUST NOT** be running as root, as it will **NOT** allow you do finish the install process. pacman **SHOULD** be run as root via Sudo.

## DNF (Fedora, Tested on 24 rawhide):
This install procedure has not been verified by a developer, if someone could confirm, that would be great.

Basically run this command:
```
sudo dnf install gcc gcc-c++ jansson-devel jansson-devel.i686 SDL2_ttf-devel \
    SDL2_ttf-devel.i686 mingw32-gcc-c++ speex-devel speex-devel.i686 \
    speexdsp-devel speexdsp-devel.i686 libcurl-devel libcurl-devel.i686 \
    glibc-devel glibc-devel.i686 cmake fontconfig-devel.i686 freetype-devel.i686 \
    libpng-devel libpng-devel.i686
```

## Gentoo

This install requires either plain `x86` system or `amd64` with multilib enabled.

With regular `x86` system, you just need to configure the sources with cmake (see below) and compile.

On `amd64` you first need to enable multilib and then add `abi_x86_32` to at least following libraries:

```
# cat /etc/portage/package.use/abi_x86_32
## Please note that this library list may be incomplete due to USE flag differences
dev-libs/jansson        abi_x86_32
media-libs/libsdl2      abi_x86_32
media-libs/sdl2-mixer   abi_x86_32
media-libs/sdl2-ttf     abi_x86_32
media-libs/speex        abi_x86_32
net-misc/curl           abi_x86_32
```

Then you need to `emerge` required libraries and in case portage gives shows some dependency issues, fix up the libraries with missing `abi_x86_32` flags by adding them to the list above.


## Other required files

As mentioned earlier, we also have a dockerfile. This is useful when you cannot easily install i386 packages alongside x86_64 ones. (Ubuntu can be an example, depending what you else have installed.)

To later run the binary, some filesystem preparation is required.

Assets are expected to be in specific places, so to launch it, following needs to satisified:
* `$build/data/` has to have contents of `$repo/data/`
* `$build/openrct2.exe` has to be `$repo/openrct2.exe`
* `$XDG_CONFIG_HOME/OpenRCT2/` (or `~/.config/OpenRCT2/` in its absence) has to have `config.ini` with `game_path` set to an RCT install.
Keep in mind you can symlink stuff and that filesystems are case sensitive!
You can copy more of required data to possibly improve your experience.

## Compiling

The usual cmake-based build process:
```
rm -R CMakeFiles CMakeCache.txt cmake_install.cmake # only if you want to rebuild from scratch
cmake ../
make
```
If this is the first time you are building it, or you have added/removed an image resource, you also need to run:
```
make g2
```


If your distribution does not find required libraries make sure you have them available for x86 arch (32 bit).

You may also have to specify `PKG_CONFIG_PATH` explictily when invoking `cmake`:
```
PKG_CONFIG_PATH=/usr/lib/i386-linux-gnu/pkgconfig/:$PKG_CONFIG_PATH cmake ../
```

## Known problems

* Creating a release build with clang fails in runtime. GCC is capable of producing a working build, so this has low priority.

## Docker
Docker is a nice way of doing things when you have problems installing all the dependencies or just want to test on clean system. Docker containers are ephemeral snapshots of a specified system (described via `Dockerfile`), where you can run your commands.

Let's see example from our current `build.sh`:

```
PARENT=`readlink -f ../`
chmod a+rwx `pwd`
chmod g+s `pwd`
docker run -u travis -v $PARENT:/work/openrct2 -w /work/openrct2/build -i -t openrct2/openrct2:32bit-only bash -c "cmake ../ $OPENRCT2_CMAKE_OPTS && make"
```

This runs specified command (`bash -c "cmake ../ $OPENRCT2_CMAKE_OPTS && make"`) interactively as a `travis` user (https://github.com/OpenRCT2/OpenRCT2/blob/develop/dockerfiles/32bit/Dockerfile#L7), having previously mounted your local (host's) `$PARENT` as container's `/work/openrct2`, and will use `/work/openrct2/build` as cwd.

You may want to update mountpoints so you can reflect your local paths easily, especially when debugging.

Apart from contents of mounted volumes, all results of commands you executed in this container will be gone after it exits.

## MinGW
To build using mingw toolchain, you will need the toolchain itself, cmake and some basic system utilities you likely already have (bash, unzip, wget, sha256sum).

The `install.sh` script should largely handle that case. Said script should also download latest version of zip including precompiled libraries we use in the project and copy extracted contents to places where you could expect to find them.

Keep in mind we have no capacity to test the script thoroughly and while some caution and code review has been applied, it's possible that the script doesn't work properly or even breaks things. We welcome any patch to solve these kinds of problems.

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