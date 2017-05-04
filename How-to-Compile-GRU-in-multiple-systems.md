# Linux and FreeBSD

The usual. Install the dependencies according to your package manager and compile as described in the README. 

# OS X

Install the packages using brew. After that, follow the steps on the README.

# OpenIndiana 2017

Obs.: I don't really have any intention of maintaining it on this system, but I tried it just for fun. And it works.

## Install Dependencies
> pkg install system/header
> pkg install gcc-5 autoconf automake libtool cmake

## Build uriparser
> git clone --branch uriparser-0.8.4 git://git.code.sf.net/p/uriparser/git uriparser
> cd uriparser
> ./autogen.sh
> LIBS=-lnsl ./configure --disable-test --disable-doc
> make && sudo make install

After that, follow the steps on the README.

# Windows

Visual Studio is needed. Once installed, the steps are:

> mkdir build
> cd build
> "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x64
> cmake -G "NMake Makefiles" -DCMAKE_VERBOSE_MAKEFILE=On -DCMAKE_BUILD_TYPE=Release ..
