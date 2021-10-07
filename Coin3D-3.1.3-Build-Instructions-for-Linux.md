This page describes how to build Coin 3D version 3.1.3 for the Ubuntu 18.04 LTS 64-bit platform.

## Table of Contents

- [Build Dependencies](#build-dependencies)
- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
  * [Patch files](#patch-files)
    * [Patch SbBasic.h](#patch-sbbasic.h)
    * [Patch freetype.cpp](#patch-freetype.cpp)
- [Configure the Build Directory](#configure-the-build-directory)
- [Build the Coin Library](#build-the-coin-library)
- [Install the Coin Library](#install-the-coin-library)

-----

## Build Dependencies
Install the required tools and development libraries:

~~~~
sudo apt-get install git g++ mesa-common-dev libglu1-mesa-dev freeglut3-dev autoconf autogen doxygen
~~~~

### Install Boost
Coin 3D has a dependency on the [Boost](https://www.boost.org/) utility libraries. Install this by doing:

````
sudo apt-get install libboost-all-dev
````

## Download the Source
The Wizzer Works Coin 3D source code resides on Github (https://github.com/magic-lantern-studio/mle-coin3d). It is in a Git repository and the following command can be used to retrieve the source:

~~~~
git clone git@github.com:magic-lantern-studio/mle-coin3d.git mle-coin3d-code
~~~~

### Use the Magic Lantern Branch
To build the source modified for the Wizzer Works Magic Lantern project, switch to the **magiclantern** branch:

~~~~
cd mle-coin3d-code
git checkout magiclantern
~~~~

Note that the master branch contains the source from the original Coin3D v3.1.3 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

#### Patch files
The version of g++ distributed with Ubuntu 14.04 (or higher) does not cleanly compile the Coin 3.1.3 source. Use the following patches to rectify this issue.

> **_Note:_** These patches have already been applied to the **magiclantern** branch.

> **_Note:_** These patches do not appear to be necessary if building on an Ubuntu 12.04 based platform.

##### Patch SbBasic.h
In *"include/Inventor/SbBasic.h"*, add the following **#include** reference:

~~~~
#ifndef NDEBUG
#include <Inventor/C/errors/debugerror.h>
#endif // !NDEBUG
~~~~

##### Patch freetype.cpp
In *"src/fonts/freetype.cpp"*, add the following** #include** reference at line 49:

~~~~
#include <cstdlib>
~~~~

Do this right before the **extern "C"** code.

## Configure the Build Directory
Build the libraries and distribution elements (i.e. documentation) in a separate directory. Be sure to enable the HTML and man page generation.

~~~~
mkdir coin3d-build
cd coin3d-build
../coin3d-code/configure --enable-html --enable-man
~~~~

## Build the Coin Library
Build the Coin library, libCoin.so:

~~~~
make
~~~~

## Install the Coin Library
To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libCoin.so*. The header files will be installed in the */usr/local/include* directory. HTML pages are populated in the */usr/local/share/doc/coin/html* directory. The manual pages are installed into */usr/local/man*.