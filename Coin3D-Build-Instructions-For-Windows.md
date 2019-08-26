This page describes how to build Coin 3D for the Windows 7 operating system.

## Table of Contents

- [Build Dependencies](#build-dependencies)
- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [Patch files](#patch-files)
  * [Patch SbBasic.h](#patch-sbbasic.h)
  * [Patch freetype.cpp](#patch-freetype.cpp)
- [Configure the Build Directory](#configure-the-build-directory)
- [Build the Coin Libraries](#build-the-coin-libraries)
- [Build the Coin Documentation](#build-the-coin-documentation)
- [Install the Coin Libraries](#install-the-coin-libraries)

-----

## Build Dependencies
Install the required tools and development libraries:

* **Git for Windows**: https://git-for-windows.github.io/. The current version tested with these instructions is 2.13.3.
* **Microsoft Visual Studio 2010** is installed with _Service Pack 1_ applied.
* **Doxygen**: http://www.stack.nl/~dimitri/doxygen/download.html#srcbin

## Environment Variables
### COINDIR Environment Variables
Set the COINDIR variable to the installation directory for Coin3. For these instructions, use C:\Coin3.

## Download the Source
The Wizzer Works Coin 3D source code resides on Sourceforge (https://sourceforge.net/projects/coin3d/). It is in a Git repository and the following instructions can be used to retrieve the source.

In the Git Bash Window, run:

~~~~
cd <workarea>
git clone git://git.code.sf.net/p/coin3d/code coin3d-code
~~~~

A ***coin3d-code*** project will be created in the <workarea> directory.

### Use the Magic Lantern Branch
To build the source modified for the Wizzer Works Magic Lantern project,  switch to the **magiclantern** branch:

~~~~
cd <workarea>/coin3d-code
git checkout magiclantern
~~~~

Note that the master branch contains the source from the original Coin3 v3.1.3 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.


## Build the Coin Libraries
Build the Coin libraries using the coin3 Solution:

* Visual Studio 2010 Solution : *<workarea>/coin3d-code/build/msvc10/coin3.sln*

The library components that are built (using **coin3** project) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**coin3s.lib**_ | _"<workarea>/coin3d-code/build/msvc10"_ | Coin 3D library (Release) 
_**coind3sd.lib**_ | _"<workarea>/coin3d-code/build/msvc10"_ | Coin 3D library (Debug) 
_**coin3.dll**_ | _"<workarea>/coin3d-code/build/msvc10"_ | Coin 3D library (Release DLL) 
_**coin3d.dll**_ | _"<workarea>/coin3d-code/build/msvc10"_ | Coin 3D library (Debug DLL) 

## Build the Coin Documentation
To generate the Coin documentation, do the following:

~~~~
Use the **coin3_docs** project provided by the coin3 Solution.
~~~~

## Install the Coin Libraries
To install the library, header files and documentation, do the following:

~~~~
mkdir %COINDIR%
Use the **coin3_install** project provided by the coin3 Solution.
~~~~

The libraries will be installed in *%COINDIR%\lib*. The DLLs will be installed in "%COINDIR%\bin". The header files will be installed in the *%COINDIR%\include* directory. HTML pages are populated in the *$COINDIR%\doc\coin\html* directory.