* There are two types of modules (function and class libraries) built into MicroPython.
  * An implementation of a subset of standard Python functionality
    * Standard Python (called CPython) module names and module names with ‘u’ at the beginning (eg os and uos)
    * What the user can and cannot extend with Python code.
  * Modules specific to a particular MicroPython port
    * The module name and usage (API) are different for each MCU. --In RA MCU, the pyb module and the rab module are the same
    * Modules specific to the target board (eg pyb, rab, esp32…) and modules common to the target board (eg machine)
* You can check the modules available on the board with help (“module”).
* The modules that can be used differ between the RA4M1 Clicker board and the EK-RA6M2 board.
  * Due to the Flash capacity limit, the modules installed on the RA4M1 Clicker board are limited.

  <img src="uploads/4649a95a2571ccc92fb3cb6ff4309388/image.png">

  <img src="uploads/1e4e58fe73d27b596b1fcaf58fc9986d/image.png">

* For more information on the modules built into MicroPython, see the url below
  * https://micropython-docs-ja.readthedocs.io/ja/latest/library/index.html 

# Module specific to RA MCU (“rab” module – alias of “pyb”)
| Pyb module | Rab module | description |
| - | - | - |
| Accel | Not implemented | Accelerometer |
| ADC | ADC | AD converter |
| CAN | Not implemented | CAN (controller area network communication bus) |
| DAC | Not implemented | DA converter |
| ExtInt | ExtInt | External interrupt by I / O pin |
| I2C | I2C | I2C (a two-wire serial protocol) |
| LCD | Not implemented | LCD control |
| LED | LED | LED object |
| Pin | Pin | I/O pin |
| PinAF | Not implemented | Pin peripheral function |
| RTC | RTC | Real Time Controller |
| Servo | Not implemented | Servo (PWM) |
| SPI | SPI | SPI (a master-driven serial protocol) |
| Switch | Switch | Switch |
| Timer | Timer | Timer |
| TimerChannel | No functionality | Channel settings for timers |
| UART | UART | Serial Communication |
| USB_HID | Not implemented | USB Human Interface Device (HID) |
| USB_VCP | Not implemented | USB Virtual COM port |

# Supplement to the MicroPython library.
* Software Timer: Definition is a function that decides whether to execute the registered task every 1ms based on the 1ms Systick.
* Hardware Timer: A function to execute the task registered by the periodic timer on 2 channels of AGT of RA MCU.
* Software I2C / SPI: The definition is the I2C / SPI function implemented by the bitbang function of the GPIO pin.Hardware I2C / SPI: I2C / SPI function implemented by the peripheral module function of the MCU
* Software I2C / SPI / Timer: Called from “machine” module
* Hardware I2C / SPI / Timer: Generally called from an MCU-specific module (eg “pyb” / “rab”)
* Only Software Timer and Software I2C can be used on RA4M1 clicker board. SPI can use software and hardware.
* Both software I2C / SPI / Timer and hardware I2C / SPI / Timer are available on the EK-RA6M2.

# File operations
* When using a Python module in a separate file, it is necessary to copy the Python module file to the target board in advance. In that case, use the “ampy” command or PyMakr of Visial Studio Code.

* Use the ampy command from the host

  ```
  ampy -p COM6 get main.py
  ```

  <img src="uploads/ab6be089b8c4efd9153cb245d114242b/image.png"><BR>

  <img src="uploads/0d96673d2aa0b9e387ba2db6a92a2955/image.png"><BR>

* Install the ampy command on the host PC

  ```
  pip install adafruit-ampy 
  ```

* Upload / Download files from the host with PyMakr in Visual Studio Code

  <img src="uploads/89589b7a0aab741db7f630c9d642ff38/image.png">

* Use the os module from the MicroPython console

  ```Python
  import os
  os.listdir()
  os.listdir('/flash')
  ```

  <img src="uploads/c246a6a2eea92c8827edaa6b9347fc42/image.png"><BR>

  <img src="uploads/0380f4b5977976f028bece0dcb9c6300/image.png">

