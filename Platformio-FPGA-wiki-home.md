# Introduction

TODO

# Installation

The goal of this project is to **integrate the FPGAs opensource development toolchains and boards into platformio** so that it will be very easy to install them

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

* **The new installed boards can be checked** by running this command:
```
$ platformio boards
```

Currently only the Icestick board is supported. Scrolling down we should see it:

TODO:imgs

# Hello world example
TODO

# Author

# License

# Links
* [Icestorm project](http://www.clifford.at/icestorm/)
* [Platformio main site](http://platformio.org/#!/get-started)
* [Scons](http://scons.org/)



