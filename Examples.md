# Examples

**Contents**<br>
[Simple Static Library](#simple-static-library)<br/>
[Simple Linux Kernel Module](#simple-linux-kernel-module)

## Simple Static Library
### Example Project Information
```
[Project Information]
Project Name: SimpleStaticLib
Project type: Static Library

[Directory Structure]
SimpleStaticLib
|--- libsrc
|    |--- libfile.c
|    |--- libfile.h
|    |--- Makefile
|--- Makefile
|--- ndr-build-env

[Dependency Graph]
int lib_function (libfile.h : Declare)
int lib_function (libfile.c : Define)
```

### SimpleStaticLib/Makefile
```Makefile
PROJECT_NAME = SimpleStaticLib

RDIRS += libsrc

include $(CURDIR)/ndr-build-env/ndr.mkroot.mk
```
### SimpleStaticLib/libsrc/Makefile
```Makefile
LIB = SimpleStaticLib

HDRS += libfile.h
SRCS += libfile.c

include $(NBE_DIR)/ndr.lib.mk
```

### Make Result
```
Clean complete [SimpleStaticLib]
== Depset libsrc
make[1]: Entering directory '/home/revimal/SimpleStaticLib'
#Output directories pre-init
make[1]: Leaving directory '/home/revimal/SimpleStaticLib'
Prepare dependency complete [SimpleStaticLib]
== Build libsrc
make[1]: Entering directory '/home/revimal/SimpleStaticLib/native/libsrc'
make[1]: Leaving directory '/home/revimal/SimpleStaticLib/native/libsrc'
Build complete [SimpleStaticLib]
```

### Output Information
```
Output header: SimpleStaticLib/native/include/SimpleStaticLib.h
Output libfile: SimpleStaticLib/native/include/SimpleStaticLib.a
```

### Known bugs
#### In static library build, output files' name is invalid. #2 
* Name of **Output header** is invalid <br/>
* In this example, we expected output header's name as '**SimpleStaticLib.h**', but it was '**libfile.h**'.
* Bugfix is a Work in progress (v1.0.2-rc2)

## Simple Linux Kernel Module
### Example Project Information
```
[Project Information]
Project Name: SimpleStaticLib
Project type: Linux Kernel Module

[Directory Structure]
SimpleKernMod
|--- kmodsrc
|    |--- module.c
|    |--- Makefile
|--- Makefile
|--- ndr-build-env

[Dependency Graph]
static int __init kmodload (module.c : Define)
static void __exit kmodunload (module.c : Define)
```

### SimpleKernMod/Makefile
```Makefile
PROJECT_NAME = SimpleKernMod

RDIRS += kmodsrc

include $(CURDIR)/ndr-build-env/ndr.mkroot.mk
```
### SimpleKernMod/kmodsrc/Makefile
```Makefile
KMOD = SimpleKernMod

SRCS += module.c

include $(NBE_DIR)/ndr.kernmod.mk
```

### Make Result
```
Clean complete [SimpleKernMod]
== Depset kmodsrc
make[1]: Entering directory '/home/revimal/SimpleKernMod'
#Output directories pre-init
make[1]: Leaving directory '/home/revimal/SimpleKernMod'
Prepare dependency complete [SimpleKernMod]
== Build kmodsrc
make[1]: Entering directory '/home/revimal/SimpleKernMod/native/kmodsrc'
make -C /lib/modules/4.13.0-32-generic/build M=/home/revimal/SimpleKernMod/native/_kbuilt/SimpleKernMod modules
make[2]: Entering directory '/usr/src/linux-headers-4.13.0-32-generic'
  CC [M]  /home/revimal/SimpleKernMod/native/_kbuilt/SimpleKernMod/module.o
  LD [M]  /home/revimal/SimpleKernMod/native/_kbuilt/SimpleKernMod/SimpleKernMod.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/revimal/SimpleKernMod/native/_kbuilt/SimpleKernMod/SimpleKernMod.mod.o
  LD [M]  /home/revimal/SimpleKernMod/native/_kbuilt/SimpleKernMod/SimpleKernMod.ko
make[2]: Leaving directory '/usr/src/linux-headers-4.13.0-32-generic'
make[1]: Leaving directory '/home/revimal/SimpleKernMod/native/kmodsrc'
Build complete [SimpleKernMod]
```

### Output Information
```
Output Kernel Module: SimpleKernMod/native/kmod/SimpleKernMod.ko
```