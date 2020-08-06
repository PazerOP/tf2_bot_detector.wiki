# Compiling

### Note: You probably only want to compile from source if you intend on making changes to the code. If all you want is the absolute latest build:
* Make sure you are signed into GitHub
* Go to https://github.com/PazerOP/tf2_bot_detector/actions?query=workflow%3Abuild
* Click on the latest build
* Download one of the artifacts that starts with the name `tf2_bot_detector_`

***

This guide assumes you are already familiar with the fundamentals of git and compiling programs from source code.

TF2 Bot Detector currently only works on MSVC and Windows, but support for Linux is planned. 

## Windows

1. Download and install git for Windows: https://git-scm.com/download/win
1. Download and install CMake: https://cmake.org/download/
2. Save the following as a batch file and run it:
```batch
@ECHO OFF

REM Don't leak environment variables
SETLOCAL

ECHO Downloading vcpkg...
git clone --depth=1 https://github.com/Microsoft/vcpkg.git vcpkg

ECHO Setting up vcpkg...
CD vcpkg
SET VCPKG_ROOT=%CD%
CALL bootstrap-vcpkg.bat

ECHO Installing dependencies for TF2 Bot Detector...
vcpkg install SDL2 openSSL glbinding cpp-httplib libzippp fmt discord-game-sdk --triplet x64-windows

ECHO Downloading TF2 Bot Detector source...
CD ..\
git clone --depth=1 https://github.com/PazerOP/tf2_bot_detector.git tf2_bot_detector --recursive

ECHO Compiling TF2 Bot Detector...
CD tf2_bot_detector
MKDIR build
CD build
cmake ../ -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=..\..\vcpkg\scripts\buildsystems\vcpkg.cmake
cmake --build . --config Release

ECHO Copying default configuration...
XCOPY /E /Y ..\staging\* Release

ECHO Opening compiled output...
explorer "%CD%\Release"

PAUSE
ENDLOCAL
```