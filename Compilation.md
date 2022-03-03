_Warning:_ OpMon uses C++17 features. Make sure your compiler is compatible with these. We recommend using GCC version 7 or higher.
## Windows
* [With Visual Studio](https://github.com/OpMonTeam/OpMon/wiki/Visual-Studio-Compilation)
* [With CMake](https://github.com/OpMonTeam/OpMon/wiki/Compilation#download-and-install-the-sfml-library)
### Download and install the SFML library
* Download SFML [here](https://www.sfml-dev.org/download.php) (Take the version matching your compiler. If you don't have one yet, we recommend you to download the build for "GCC 7.3.0 MinGW (DW2) - 32-bit")
* _Note:_ If there is no download for your compiler version, you'll have to [build SFML yourself](https://www.sfml-dev.org/tutorials/2.5/compile-with-cmake.php).
* Extract in a folder
* Add `bin`, `lib` and `include` folder of SFML in the [Windows path](https://docs.alfresco.com/4.2/tasks/fot-addpath.html).
---------------------------------------------------------------------
### Download and install GCC
**If you don't already have a compiler** (Instructions for GCC 7.3.0 MinGW (DW2) - 32-bit, if you have downloaded the matching SFML build according to our recommendation)
* Download MinGW [here](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.3.0/threads-posix/dwarf/i686-7.3.0-release-posix-dwarf-rt_v5-rev0.7z/download)
* Extract
* Add the `bin` folder of MinGW in the Windows path.
----------------------------------------------------------------------
### Download and install CMake
* Download and install cmake
* In the cmake installation, don't forget to check "Add CMake to the system PATH"
   * You can check by typing "path" in CMD and verifying the cmake path is present. If it's not, add it manually.
----------------------------------------------------------------------
### Compile the game
Instructions for MinGW, you only have to change the generator if you're using another compiler (see `cmake --help`)
* Download OpMon source ([Develop branch](https://github.com/OpMonTeam/OpMon/archive/develop.zip))
* Extract
* Go to the OpMon folder
* Open CMD or Powershell and use cmake :
   * `cmake . -G "MinGW Makefiles"` (Add `-DCMAKE_BUILD_TYPE=Debug` if you want to get a debug build)
   * `cmake --build .`
* _Note:_ You can also use `cmake-gui`.
* Copy the `data` folder in `bin/Release`
* You can now launch the game!
## GNU/Linux
### All GNU/Linux distributions :
* Install the dependencies according to your GNU/Linux system, [click here](https://github.com/OpMonTeam/OpMon/wiki/Dependencies) to show the dependencies.
* Download the [OpMon repository](https://github.com/cyrioncentori/OpMon/archive/develop.zip)
* Extract!

* Create `bin` folder (in the `OpMon-develop` folder) and in the `bin` folder, create a `Release` folder
* Open a terminal in the `OpMon-develop` folder and type :
* `./build-and-run.sh`<br/>
 If it doesn't work, type :<br/>

`submodule update --init` <br/>
`mkdir build && cd build`<br/>
`cmake ..            #If you want to build in Debug, use -DCMAKE_BUILD_TYPE=Debug`<br/>
`make` <br/>
`sudo make install   # install the game into your system`<br/>
`make package        # generate both .deb package and .tar.gz package`<br/>
If there is a problem :
####We answer as soon as we can on this [discord](https://discord.gg/XwyKFzh)

### openSUSE Installation :

openSUSE users can add games repos and install OpMon like this:

   `zypper ar -f obs://games games` <br/>
   `zypper ref` <br/>
   `zypper in opmon` <br/>

   rpms can currently be downloaded [here](https://build.opensuse.org/package/binaries/games/opmon/openSUSE_Leap_15.0)

   Here you can see recipe to build the rpm [Here (Github)](https://github.com/OpMonTeam/OpMon/blob/develop/installers/rpm/opmon.spec)
   or [here (OpenSUSE)](https://build.opensuse.org/package/show/games/opmon)

  _by jubalh_

## Mac OS
 __Please fix me ! (suggest us your modifications on the [discord](https://discord.gg/XwyKFzh))__
* Install [SFML](https://www.sfml-dev.org/download.php) (click on SFML 2.x.x  then on Download in the mac section) and  [CMake](https://www.youtube.com/watch?v=sK4sVg4SRsg) for macOS.
* Install OpMon dependancies (gcc, libstdc++, [smpeg librairy](https://brewinstall.org/Install-smpeg-on-Mac-with-Brew/))
* Download OpMon [here.](https://github.com/cyrioncentori/OpMon/archive/develop.zip)
* Generate a Makefile to compile with CMake : `cmake`
* Compile OpMon : `make`
* Copy the `data` folder in which `opmon` executable file is located.
* Start OpMon! :+1: 