## Welcome to the MicroPython for RA MCU!
( [English](https://github.com/renesas/micropython/wiki) )
( [日本語](https://github.com/renesas/micropython/wiki/%E3%83%9B%E3%83%BC%E3%83%A0) )

## Announcement (Update 24rd Feb. 2022)
* _As of Feb. 24rd 2022, the latest code for RA is "ra-development-v1.14" branch. Please clone ra-development-v1.14 and build._
  *  The port name changed to `renesas-ra`.
  * pyb module is replaced with machine module. Please use machine module instead of pyb module.
* Added [[How to debug]] page.
  * If you want to debug MicroPython executable file (ELF), please refer to this page.

## Outline
* MicroPython runs on Renesas RA Family microcontroller boards.
* MicroPython supports Python Programming Language and MicroPython library which is a small subset of the Python standard library.
* You can control the peripherals of RA Family and connected sensors by Python Programing Language.

## Contents
* [[How to use MicroPython for RA MCU]]
  * What to prepare
  * How to program firmware on a target board
* [[RA4M1 Clicker Board]]
* [[EK-RA6M2 Board]]
* [[Edit and Execute program]]
* [[MicroPython Library]]
* Sample Programs
  * [[Sample File Access]]
  * [[Sample SD Card]]
  * [[Sample Pin Interrupt – Switch detection]]
  * [[Sample Timer – Function called by Timer]]
  * [[Sample I2C – Device Scan]]
  * [[Sample I2C – Reading and writing I2C ROM]]
  * [[Sample SPI MAX7219 8x8 LED Matrix]]
  * [[Sample – NeoPixel]]
  * [[Sample Assembler]]
  * [[Sample Asyncio]]
  * [[Sample – REPL Prompt]]
* [[Limitations]]
* [[How to build]]
* [[How to debug]]

