## Introduction 

nxdk is build using make, all you have todo is to include nxdks Makefile into yours. 
This example is taken from the [Hello nxdk! sample](https://github.com/XboxDev/nxdk/blob/master/samples/hello/Makefile)
```Makefile
XBE_TITLE=hello
GEN_XISO = $(XBE_TITLE).iso
SRCS = $(wildcard $(CURDIR)/*.c)
NXDK_DIR = $(CURDIR)/../..
include $(NXDK_DIR)/Makefile
```
As you can see, there are multiple flags you must set in order to successfully build the sample.
These options are explained below.

## Supported inputs

The nxdk makefile will support the following targets:

- .c
- .cxx
- <shader stuff>
...

## Variables

#### Environment

`include $(NXDK_DIR)/Makefile` is the usual way of including the nxdk Makefile

`NXDK_DIR` must point to the root of your local nxdk installation.
It is used to find the Makefile, and nxdk tools and libraries.

You should not set this variable as part of your Makefile.
It should have been defined in your environment. See the <"getting started" should be extended to contain setup for this>

#### Compilation

* `SRCS` is a list of your source files
* `CFLAGS`
* `CXXFLAGS`
* `LDFLAGS`
* `DEBUG` if set, enables the build to include debug symbols

### XBE generation

* `XBE_TITLE` sets the application title of you Xbox executable(XBE)

### Image generation

The nxdk build-system allows you to generate a disc image for quick-testing and distribution.

* `GEN_XISO` sets the name of the xiso if given, otherwise the image building is skipped

See the [XISO article](https://github.com/XboxDev/nxdk/wiki/Create-an-XISO)

## Enable linking of optional libraries

For some of libraries included with nxdk, linking must be enabled explicitly. This is done by setting a variable.

*(If a library is not listed here, it is linked by default)*

### C++ STL
By setting `NXDK_CXX = y` linking against [LLVM libcxx](http://libcxx.llvm.org) is enabled. This allows you to access the C++ standard template library as shown in [this sample](https://github.com/XboxDev/nxdk/tree/master/samples/hello%2B%2B).

### Networking
Set `NXDK_NET = y` to enable support for [lwIP](https://github.com/lwip-tcpip/lwip). lwIP is a small independent implementation of the TCP/IP protocol suite that also supports BSD sockets as shown in [this sample]. FIXME

### SDL2
After setting `NXDK_SDL = y` you project gets linked against [SDL2](https://libsdl.org/index.php). The Simple DirectMedia Layer is a commonly used library to enable easy low-level to audio, video, controller and more. Its easy to use as shown in the [SDL sample](https://github.com/XboxDev/nxdk/tree/master/samples/sdl).