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
* `DEBUG`

### XBE generation

* `XBE_TITLE` sets the application title of you Xbox executable(XBE)

### Image generation

The nxdk build-system allows you to generate a disc image for quick-testing and distribution.

See <XISO article> [and maybe UDF article] [maybe move content here instead, to centralize the build-system?]

## Enable linking of optional libraries

For some of libraries included with nxdk, linking must be enabled explicitly. This is done by setting a variable.

*(If a library is not listed here, it is linked by default)*

### C++ STL
By setting `NXDK_CXX = y` linking against [LLVM libcxx](http://libcxx.llvm.org) is enabled. This allows you to access the C++ standard template library as shown in [this sample](https://github.com/XboxDev/nxdk/tree/master/samples/hello%2B%2B).

### Networking
Set `NXDK_NET = y` to enable support for [lwIP](https://github.com/lwip-tcpip/lwip). lwIP is a small independent implementation of the TCP/IP protocol suite. It allows you easily access the network via regular sockets - exactly the same way you would do so on a regular PC. It also features IPv6 support.

### SDL2
After setting `NXDK_SDL = y` you project gets linked against [SDL2](https://libsdl.org/index.php). The Simple DirectMedia Layer is a commonly used library to enable easy low-level to audio, video, controller and more. Its easy to use as shown in the [SDL sample](https://github.com/XboxDev/nxdk/tree/master/samples/sdl).