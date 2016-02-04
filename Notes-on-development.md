# Notes

The prebuild packages for building the projects are stored in [This Sourceforge repo](http://sourceforge.net/projects/platformio-storage/files/packages/)

## Package example: toolchaing-atmelavr
The packages that are stored in the [the Sourceforge repo](http://sourceforge.net/projects/platformio-storage/files/packages/) for the different platforms are:
* [toolchain-atmelavr-windows-3.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-atmelavr-windows-3.tar.gz/download)
* [toolchain-atmelavr-linux_x86_64-4.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-atmelavr-linux_x86_64-4.tar.gz/download)
* [toolchain-atmelavr-linux_armv6l-3.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-atmelavr-linux_armv6l-3.tar.gz/download)
* [toolchain-atmelavr-linux_i686-2.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-atmelavr-linux_i686-2.tar.gz/download)
* [toolchain-atmelavr-darwin_x86_64-1.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-atmelavr-darwin_x86_64-1.tar.gz/download)

**The fields are**:
* **Name**: toochain-atmelavr
* **Platform**: linux_i686, linux_x86_64, linux_armv6l, darwin_x86_64, windows
* **Version**: A number (1, 2, 3...)

**The package name should have this structure**:
```
<name>-<platform>-<version>.tar.gz
```
## Toolchain-icestorm

* **Package**: toochain-icestorm-linux_x86_64-1.tar.gz

# Versions

## Arch: x86_64

### Version 1

* **Package**: [toochain-icestorm-linux_x86_64-1.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-icestorm-linux_x86_64-1.tar.gz/download)
* **Date**: 2016-Feb-01
* Yosys 0.5+435
* arachne-pnr 0.1+136+0
* Status: upload to PlatformIO Storage
* Tests:
    * * First test under Linux Ubuntu 15.10: the toolchain-icestorm is automatically installed!!!!  It works!!
    * But It did not work on Ubuntu 14.04 --> Yosys fail: Error message:
    ```
symbol _ZTTNSt7__cxx1118basic_stringstreamIcSt11char_traitsIcESaIcEEE, version GLIBCXX_3.4.21 not defined in file libstdc++.so.6 with link time reference
    ```
* **Solution**: It is necessary to compile it statically
* **Dynamic libraries**:


# Links:
* [Issue 480: Adding support for Lattice ice40 FPGAs](https://github.com/platformio/platformio/issues/480)
* [Initial pull request](https://github.com/platformio/platformio/pull/482) (Not accepted)
* [PlatformIO 3.0.0 Roadmap](https://github.com/platformio/platformio/issues/423)
* [Issue 479: platform.json manifest for development platform](https://github.com/platformio/platformio/issues/479)
* [Package manifest file](http://api.platformio.org/packages/manifest)
* [Package files](http://sourceforge.net/projects/platformio-storage/files/packages/)

# News
* **2016/Feb/03**: The package [toochain-icestorm-linux_x86_64-1.tar.gz](http://sourceforge.net/projects/platformio-storage/files/packages/toolchain-icestorm-linux_x86_64-1.tar.gz/download) is uploaded into the [official PlatformIO Storage](http://sourceforge.net/projects/platformio-storage/files/packages/)

* **2016/Jan/28**:
    * [The Issue 480: Adding support for Lattice ice40 FPGAs](https://github.com/platformio/platformio/issues/480) is place on platformio github
    * [Initial pull request](https://github.com/platformio/platformio/pull/482)