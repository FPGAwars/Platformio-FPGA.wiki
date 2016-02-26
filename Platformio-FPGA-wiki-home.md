![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/icestick-1.png)

# Introduction

The goal is to add **FPGAs** to the [PlatformIO](http://platformio.org) opensource ecosystem

This is a **working repo** for testing and developing building scripts, boards and platforms definition. When they are ready, they will be pull-requested to the PlatformIO main project

**ANY HELP IS WELCOME :-)**

# Installation

One goal of this project is to **integrate the FPGAs opensource development toolchains and boards into platformio** so that it will be very easy to install them in the future

But... in the meantime, the installation process is not straightforward. It is being tested under **Ubuntu 15.10**. Any help for migrating it to other OS is welcome (Mac, Windows, arm...)

## Install APIO
Follow the instructions of the [Apio github project](https://github.com/bqlabs/apio)

Apio is a tool for easily installing and testing the fpga tools while they are integrated into platformio. **The fpga integration in platformio is taken longer than expected** due to the long delay responses to our issues and pull request. So, in the meanwhile, we have developed apio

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

The new platform **lattice_ice40** should be installed before being used:
```
$ pio platforms install lattice_ice40
```
When this commands is executed, the package **toolchain-icestorm** is downloaded and installed

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/pio-platforms-install-lattice_ice40-1.png)

Now everything is ready for working with the Lattice ICE40 FPGAs!!

**NOTE for Linux-32 bits users**: If you get the following error message: "**Error: The package 'toolchain-icestorm' is not available for your system 'linux_i686'**", you are running platformio in an 32-bits linux system. [You can find here a workaround](https://github.com/bqlabs/Platformio-FPGA/issues/43)

# Testing the examples

## Example 1: Hello world: leds

* Enter into the **examples/lattice_ice40/lattice_ic40_leds** folder:
```
$ cd examples/lattice_ice40/lattice_ice40_leds/
```

* Build the example:
```
$ pio run
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/lattice_ic40_example_leds-1-pio-run.png)

* **Upload the bitstream into the icestick**:
```
$ pio run --target upload
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/lattice_ic40_example_leds-2-pio-run-upload.png)

* All the leds are now on:

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/icestick-2.png)

## Example 2: Counter

* Enter into the directory **examples/lattice_ice40/lattice_ice40_counter**
```
$ cd examples/lattice_ice40/lattice_ice40_counter
```

* **Upload the bitstream directly**:
```
$ pio run --target upload
```
It will build the project and then upload into the icestick board
After some seconds you should see the 5-bits counter on the icestick leds

* Install simulation tools: gtkwave, iverilog:
```
$ sudo apt-get install gtkwave iverilog
```

* Simulate the counter:
```
$ pio run --target sim
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/lattice_ic40_example_counter-1-pio-run-sim.png)

The gtkwave window will be open showing counter signals:

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/lattice_ic40_example_counter-2-pio-run-sim-gtkwave.png)

# Creating an example from scratch

Let's create our **first hello world fpga project**

* Create a directory named **hello_world_fpga** and cd into it:
```
$ mkdir hello_world_fpga
$ cd hello_world_fpga
```

* Create a **new project** for the **Icestick board**:
```
$ pio init --board icestick
```
![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-init--board-icestick-fpga.png)

The folder **libs** and **src** are created, as well as the **platformio.ini** file

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-fpga-hello-world.png)

* Enter into the **src folder** and create the **hello world verilog** program (leds.v):

File **src/leds.v**:

```verilog
//-- File: src/led.v
module leds(output wire D1,
            output wire D2,
            output wire D3,
            output wire D4,
            output wire D5);

//-- icestick Red leds
assign D1 = 1'b1;
assign D2 = 1'b1;
assign D3 = 1'b1;
assign D4 = 1'b1;

//-- Green led
assign D5 = 1;

endmodule
```
* Add the **leds.pcf** file in the **src** directory:

```
set_io D1 99
set_io D2 98
set_io D3 97
set_io D4 96
set_io D5 95
```
This file associate each **port name** with an **FPGA pin**. Pins from 95 to 99 correspond to leds in the icestick board

The src folder should contain only these two files: leds.v and leds.pcf

* Move up to the **hello_world_fpga** directory:
```
cd ..
```

* Let's **synthesize** our design and **generate the bitstream**

Execute the command:

```
$ pio run
```
The initial messages generated are:

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/platformio-run-icestick-1.png)

and this is the terminal once the process has finished:

![](https://github.com/Obijuan/Platformio-FPGA/raw/master/doc/images/platformio-run-icestick-2.png)

* Finally, **let's upload the bitstream into the FPGA**:

```
$ pio run --target upload
```
![](https://github.com/Obijuan/Platformio-FPGA/raw/master/doc/images/platformio-run-upload-icestick-1.png)

# Notes on development

For developers:
[Notes on development](https://github.com/bqlabs/Platformio-FPGA/wiki/Notes-on-development)

# OLD instruction parts

## Install the FPGA opensource toolchain: icestorm
* Follow the instructions of the [icestorm project](http://www.clifford.at/icestorm/)

**This step is no longer needed**. The Linux package toolchain-icestorm is installed with the command: **pio platforms install lattice_ice40**

## Configure the USB connection

* Create the file: **/etc/udev/rules.d/80-icestick.rules** with the following content:
```
ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="0403",
 ATTRS{idProduct}=="6010", OWNER="user", GROUP="dialout",
 MODE="0777"
```
* Execute this command:

```
$ sudo udevadm control --reload-rules && sudo udevadm trigger 
```
In ubuntu you should reboot the machine

**This step is no longer needed**. The USB configuration is performed by the apio tool (apio install)

# Authors
* Juan González (Obijuan)
* Jesús Arroyo

# License

![](https://github.com/bqlabs/Platformio-FPGA/raw/master/doc/images/bq-logo-cc-sa-small-150px.png)

Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Links
* [Icestorm project](http://www.clifford.at/icestorm/)
* [Platformio main site](http://platformio.org/#!/get-started)
* [Scons](http://scons.org/)



