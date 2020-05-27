This page describes how to build Coin 3D v4.0.0 for the Ubuntu 18.04 LTS platform. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Build Dependencies](#build-dependencies)
* [Download the Source](#download-the-source)

# Build Dependencies

Install the required tools and development libraries:

````
sudo apt-get install git g++ mesa-common-dev libglu1-mesa-dev freeglut3-dev autoconf autogen doxygen cmake
````

# Download the Source

The Coin 3D 4.0.0 source code resides on Github (https://github.com/coin3d/coin). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --branch --recurse-submodules Coin-4.0.0 git@github.com:coin3d/coin.git
````

The last tagged release, **Coin-4.0.0**, will be cloned to the _coin_ directory.