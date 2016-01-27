# Introduction

The goal is to add **FPGAs** to the [PlatformIO](http://platformio.org) opensource ecosystem

This is a **working repo** for testing and developing building scripts, boards and platforms definition. When they are ready, they will be pull-requested to the PlatformIO main project

**ANY HELP IS WELCOME :-)**

# Installation

One goal of this project is to **integrate the FPGAs opensource development toolchains and boards into platformio** so that it will be very easy to install them in the future

But... in the meantime, the installation process is not straightforward. It is being tested under **Ubuntu 15.10**. Any help for migrating it to other OS is welcome (Mac, Windows, arm...)

## Install the FPGA opensource toolchain: icestorm
* Follow the instructions of the [icestorm project](http://www.clifford.at/icestorm/)

## Configure the USB connection
TODO

## Install Platformio
Follow the instructions of the [Platformio main site](http://platformio.org/#!/get-started)

## Install SCONS
Platformio-FPGA uses [scons](http://scons.org/). For installing it, just type:

```
$ sudo apt-get install scons
```

## Install Platformio-FPGA
* **Clone the Platformio-FPGA repo**:
```
$ git clone https://github.com/bqlabs/Platformio-FPGA.git
```
* **Enter into the Platformio-FPGA folder and install it**:
```
$ cd Platformio-FPGA
$ scons install
```
It installs some files in the platformio home user directory ($HOME/.platformio)

* **The new installed icestick board can be checked** by running this command:
```
$ platformio boards icestick
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-icestick-board.png)

* **The lattice_ice40 platform** can be checked with this:
```
$ platformio platforms search fpga
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-fpga-search.png)

## Install the platform lattice_ice40

The new platform lattice_ice40 should be installed before being used:
```
$ platformio platforms install lattice_ice40
```
Now everything is ready for working with the Lattice ICE40 FPGAs!!

# Hello world example

Let's create our **first hello world fpga project**

* Create a directory named **hello_world_fpga** and cd into it:
```
$ mkdir hello_world_fpga
$ cd hello_world_fpga
```

* Create a **new project** for the **Icestick board**:
```
$ platformio init --board icestick
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-init--board-icestick-fpga.png)

The folder **libs** and **src** are created, as well as the **platformio.ini** file

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-fpga-hello-world.png)

$ platformio run
$ platformio run --target upload

# Author

# License

# Links
* [Icestorm project](http://www.clifford.at/icestorm/)
* [Platformio main site](http://platformio.org/#!/get-started)
* [Scons](http://scons.org/)



