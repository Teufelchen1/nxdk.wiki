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
As you can see, there are multiple flags you must set in order to successfully build the sample:
* `XBE_TITLE` sets the application title of you Xbox executable(XBE)
* `NXDK_DIR` should point to the root of your local nxdk installation
* `SRCS` is a list of your source files
* `include $(NXDK_DIR)/Makefile` is the usual way of including the nxdk Makefile
***

## Libraries and advanced configuration

One of nxdks most interesting features is the ability to include some modern libraries out of the box.

### Networking
Set `NXDK_NET = y` to enable support for [lwIP](https://github.com/lwip-tcpip/lwip). lwIP is a small independent implementation of the TCP/IP protocol suite. It allows you easily access the network via regular sockets - exactly the same way you would do so on a regular PC. It also features IPv6 support.

### C++ STL
By setting `NXDK_CXX = y` linking against [LLVM libcxx](http://libcxx.llvm.org) is enabled. This allows you to access the C++ standard template library as shown in [this sample](https://github.com/XboxDev/nxdk/tree/master/samples/hello%2B%2B).

### SDL2
After setting `NXDK_SDL = y` you project gets linked against [SDL2](https://libsdl.org/index.php). The Simple DirectMedia Layer is a commonly used library to enable easy low-level to audio, video, controller and more. Its easy to use as shown in the [SDL sample](https://github.com/XboxDev/nxdk/tree/master/samples/sdl).