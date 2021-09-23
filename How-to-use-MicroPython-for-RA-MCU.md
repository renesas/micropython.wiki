# MicroPython for RA MCU
* It is a port of MicroPython to the Renesas RA MCU.
  * Supports RA4M1 and RA6M2 (RA4W1 and RA6M1 have not been tested)
  * The target boards are [RA4M1 Clicker board](https://www.mikroe.com/ra4m1-clicker) and [EK-RA6M2 board](https://www.renesas.com/us/en/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m2-ra6m2-mcu-group-evaluation-board).
* The ported functionality is part of the implementation for pyboard.
  * For details on how to use it, refer to the HTML document in release assets. 
  * rab module for RA board is defined as alias of pyb module.
  * However, Hardware Timer, PWM (Servo), USB, CAN, WDT… are not implemented yet.
  * The parameters of some modules of Pyboard may not be implemented.
  * The specification of the modules is different from other MicroPython implementations for MCUs.

# What to prepare
* PC running Windows 10
  * Terminal Software (In this document, Tera Term or Visual Studio Code with PyMakr) 
  * J-Flash Lite programmer which is included in J-Link Software (to write firmware on a target board) 
* Target boards

  <img src="uploads/ef6379d36c0aecea3684727193465796/image.png"> 　OR　<img src="uploads/6b7aea16653fe9cef94b5f17f1286c07/image.png">

* USB serial conversion (cable)

  <img src="uploads/4f57d3353a97645bb3f18cb3baf6bbb1/image.png">

  OR

  <img src="uploads/4f327eb6ff1dbfa7c45c1c540b05dbba/image.png">
  
  Note that this type requires soldering of the connection cable.

<!--
  <img src="uploads/usb-serial-image.png" width=480px>
-->

* Other gadget
  * MAX7129 8x8 LED Matrix board
  * NeoPixel Ring 12 
  * …



# How to program firmware on a target board
* Download pre-build image files in release assets.

* Download [J-Link Software and Documentation pack](https://www.segger.com/downloads/jlink/) and install it.

  <img src="uploads/bdf96e2f767446f37dfd9c1ccbd23521/image.png" width=480px>

* Execute J-Flash-Lite program

  <img src="uploads/5bc47c217039acca408bd1e782c8ba74/image.png"><BR>

  <img src="uploads/cb59df526c93816a1fbf08fe3fefea25/image.png" width=480px>

* Select a target device and program firmware hex file

  |     BOARD   |    DEVICE    |
  |-------------|--------------|
  |RA4M1 Clicker|   R7FA4M1AB  |
  | EK-RA6M2    |   R7FA6M2AF  |
  | EK-RA4M1    |   R7FA4M1AB  |
  | EK-RA6M1    |   R7FA6M1AD  |
  | EK-RA4W1    |   R7FA4W1AD  |


* Program Device

  <img src="uploads/794f8d76811a03b6fd17bd4178ab1486/image.png" width=480px>