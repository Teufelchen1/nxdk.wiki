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
* `XBE_TITLE` set the application title of you Xbox executable(XBE)
* `NXDK_DIR` should point to the root of your local nxdk installation
* `SRCS` is a list of your source files
* `include $(NXDK_DIR)/Makefile` is the usual way of including the nxdk Makefile
***

## Libraries and advanced configuration

One of nxdks most interesting features is the ability to include some modern libraries out of the box.

### Networking
Set `NXDK_NET = y` to enable support for [lwIP](https://github.com/lwip-tcpip/lwip). lwIP is a small independent implementation of the TCP/IP protocol suite. It allows you easily access the network via regular sockets - exactly the same way you would do so on a regular PC. It also features IPv6 support.

### C++ STL
DEBUG enable debug build
NXDK_CXX enable C++ support
NXDK_NET enable network support
NXDK_SDL include SDL in the build