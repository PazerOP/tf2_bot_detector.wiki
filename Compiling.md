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
IF EXIST tf2_bot_detector (
	ECHO Updating TF2 Bot Detector source...
		CD tf2_bot_detector
		git pull
		IF %ERRORLEVEL% NEQ 0 EXIT /B
) else (
	ECHO Downloading TF2 Bot Detector source...
		git clone --depth=1 https://github.com/PazerOP/tf2_bot_detector.git tf2_bot_detector --recursive
		IF %ERRORLEVEL% NEQ 0 EXIT /B
		CD tf2_bot_detector
)

ECHO Setting up vcpkg...
	PUSHD submodules\vcpkg
		SET VCPKG_ROOT=%CD%
		CALL bootstrap-vcpkg.bat
		IF %ERRORLEVEL% NEQ 0 EXIT /B

		ECHO Installing dependencies for TF2 Bot Detector...
		vcpkg install @../../vcpkg_packages.txt
		IF %ERRORLEVEL% NEQ 0 EXIT /B
	POPD

ECHO Compiling TF2 Bot Detector...
	RMDIR /S /Q build
	MKDIR build
	CD build
	cmake -A Win32 -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=..\submodules\vcpkg\scripts\buildsystems\vcpkg.cmake ../
	IF %ERRORLEVEL% NEQ 0 EXIT /B
	cmake --build . --config Release
	IF %ERRORLEVEL% NEQ 0 EXIT /B

ECHO Copying default configuration...
	XCOPY /E /Y ..\staging\* Release
	IF %ERRORLEVEL% NEQ 0 EXIT /B

ECHO Opening compiled output...
	explorer "%CD%\Release"
	IF %ERRORLEVEL% NEQ 0 EXIT /B

PAUSE
ENDLOCAL
```