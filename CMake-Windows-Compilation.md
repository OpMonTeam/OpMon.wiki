* Download SFML [here](https://www.sfml-dev.org/download.php) (Take the GCC 6 32 bits version)
* Extract in a folder
* Add `lib` and `include` folder of SFML in the Windows path :<br/>
`set PATH=%PATH%;C:\_where_is_the_folder\SFML\lib` <br/>
`set PATH=%PATH%;C:\_where_is_the_folder\SFML\include`<br/>
To see if the folder is in the Path, type in CMD : `path`
---------------------------------------------------------------------
* Download MinGW (with a link below in the SFML download page)
* Extract
* Add the `bin` folder of MinGW in the Windows path :<br/>
`set PATH=%PATH%;C:\where_is_the_folder\mingw32\bin`
----------------------------------------------------------------------
* Download and install cmake
* In the cmake installation, don't forget to check "Add CMake to the system PATH"
* If this is not work, type in CMD: `set PATH=%PATH%;C:\Program Files\CMake\bin`
* Download OpMon [here](https://github.com/cyrioncentori/OpMon/archive/develop.zip)
* Extract
* Go to the OpMon folder
* Copy what you can find in `installers/windows` in `bin/Release`
* Copy the `data` folder in `bin/Release`
* Open CMD in this folder and type :
* `cmake . -G "MinGW Makefiles"`
* `mingw32-make`