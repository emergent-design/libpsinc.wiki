Installation
============

Under Ubuntu there are 64-bit packages [available to download](http://downloads.emergent-design.co.uk/libpsinc/). For
all other platforms it must be built from source and manually installed.


Building
========

We use [premake4](http://industriousone.com/premake) to generate files for make, but it can also be used to generate
project files for a variety of IDEs such as CodeLite, Code::Blocks and Visual Studio. On Ubuntu it can be installed
via apt-get, otherwise it should be [downloaded](http://industriousone.com/premake/download) and made available on the path.

Prerequisites
-------------

  * [libemergent](https://github.com/emergent-design/libemergent)
  * [FreeImage](http://freeimage.sourceforge.net/download.html)
  * [libusb-1.0](http://libusb.org/wiki/libusb-1.0) (latest 
[downloads](http://sourceforge.net/projects/libusb/files/libusb-1.0/) including 32-bit and 64-bit libraries for Windows)


Linux
-----

Install the libemergent library or build it from source.

```bash
$ sudo apt-get install build-essential libusb-1.0-0-dev
$ premake4 gmake
$ make
```

Windows (mingw)
---------------

  * Install [MinGW](http://www.mingw.org/) and make its "bin" folder available on the path.
  * Download the [FreeImage](http://freeimage.sourceforge.net/download.html) Windows binary image.
    * Copy the header file to `{path-to-mingw}/include`.
    * Copy the dll to `{path-to-mingw}/lib`.
  * Download the [libusb](http://sourceforge.net/projects/libusb/files/libusb-1.0/) Windows binary image.
    * Copy the libusb-1.0 header directory to `{path-to-mingw}/include`.
    * Copy the appropriate MinGW dll to `{path-to-mingw}/lib`.
  * Build libemergent
    * Copy the emergent header directory to `{path-to-mingw}/include`.
    * Copy the emergent dll to `{path-to-mingw}/lib`.

```cmd
> premake4 gmake
> mingw32-make
```

To build a 64-bit library you will need to install the appropriate version of [MinGW](http://mingw-w64.sourceforge.net/) 
and possibly build the FreeImage library manually.


Windows (msvc)
--------------

  * Copy the FreeImage header to the include folder of libpsinc.
  * Copy the libusb-1.0 header directory to the include folder of libpsinc.
  * Copy the emergent header directory to the include folder of libpsinc.

```cmd
> premake4 vs2010
```

The generated solution can then be opened in Visual Studio, updated to the latest version and then
built.

**Note**: The msvc build will generate a static library since this avoids polluting the headers with
`__declspec(dllexport)` and `__declspec(dllimport)`.

To build a msvc project that uses libpsinc you must ensure that all of the headers described above can be found 
and the project must link against emergent.lib, psinc.lib, FreeImage.lib and libusb-1.0.lib.

~~Since libemergent and libpsinc make no distinction between debug and release builds (under linux the symbols are
stripped out to a separate file that is only used where necessary) the static libraries are effectively release
builds and therefore cannot be linked into a debug msvc build. It should be trivial to manually update the solution 
to produce both debug and release builds.~~

There is now a premake5 script that supports debug/release and x32/x64 configurations when generating visual studio solutions without affecting the standard linux build. At the time of writing premake5 was available as a [nightly release](http://sourceforge.net/projects/premake/files/Premake/nightlies/).

premake5 also supports VS2013 as an action:

```cmd
> premake5 vs2013
```