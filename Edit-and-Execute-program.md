# How to use
* Launch Tera Term, select the recognized COM port, select the Setup – Serial port menu, select 115200 for Baud rate, and press Enter. You should see the MicroPython REPL prompt >>.
  * Supports RA4M1 and RA6M2 (RA4W1 and RA6M1 have not been tested).  You can run MicroPython programs from this console.<p>

  <img src="uploads/282dff9eb17cfbb0036ccfd651fb3957/P15.PNG">

# First Sample - LED Blinking
* As a first sample, let's turn on the LED on the target board.
* Input following program.
* Inputting Enter key several times, the program will runs.
* Input Ctrl-C to exit the program.

```Python
import pyb
while True:
  pyb.LED(1).toggle()
  pyb.delay(50)
```

  ![image](uploads/a0e89fdd2388b1b3aad564a211ec81de/image.png)

# Copy and paste in REPL prompt
* When copy and paste an indented program, it is convenient to press Ctrl-E and then Paste.
* Run the program with Ctrl-D.
* Stop the program with Ctrl-C.
* Then press Ctrl-D to reboot the software.

  <img src="uploads/f670575e159d826a4faa6464a0b6691f/P17.PNG">

# Storage
* In the implementation of the target board, the built-in Flash and SD card can be used as storage.
* Built-in flash
  * RA4M1 Clicker 0x00037000 to 36KB, EK-RA6M2 0x000E0000 to 256KB
* At startup, it becomes the default folder of "/flash", and after initialization, two files, boot.py and main.py, are placed.
  * You can run the program at startup by updating main.py.
* To use the SD card, you need to connect the SD card separately. (Details will be explained separately). In that case, the "/sd" folder will be the default folder.

```Python
import os
os.listdir('/')
```

  <img src="uploads/869aa3b9cb695deaf08ccd1232856bd6/image.png">

# <a name="program-editing-with-visual-studio-code-pymakr"></a>Program editing with Visual Studio Code + Pymakr
In addition to TeraTerm, Visual Studio Code and Pymakr extension can also be used to edit MicroPython programs.

  <img src="uploads/f12171e53ac51c4b9867497eb253fa1f/image.png">  
  

## Install Visual Studio Code + Pymakr
* Install Visual Studio Code
  * https://visualstudio.microsoft.com/
* Install Nodejs (16.9.5 or later)  
The latest version is probably fine
  * https://nodejs.org/ 
* Install the Pymakr extension in Visual Studio Code
  * Click the extended menu icon at the left menu and enter Pymakr in the search field for EXTENSIONS: MARKET PLACE to install
* Open Device Manager on Windows and confirm USB-to-Serial Comm port manufacturer name to connect the target board. 
  <img src="uploads/pymakr-device-manager.png">
* Register the manufacturer name in the Pymakr extension file
  * In the "Command Palette..." of View menu, select "Pymakr > Global settings" and insert the manufacturer name to the top of the list for "autoconnect_comport_manufacturers" in the pymakr.json file.
  * For example, if you want to connect the "Prolific" comport in the Device Manager, insert "Prolific" to the top of the list as follows:
   <img src="uploads/pymakr-manufacturers.png">
<!--
* Register the COM port of the target board in the Pymakr plug-in
  * In the View – Command Palette menu, select Pymakr – Global settings and set the COM port to xxxx for “address”: “xxxx” in the pimakr.json file.
-->
  
* Click "Pymakr Console" in Pymakr menu at left-bottom or restart Visual Studio Code, then COM port is automatically searched and connected:  
  <img src="uploads/pymakr-autoconnect.png">

* If you want to connect manually, specify "COM9" for "address" and "false" for "auto_connect", then click "Pymakr Console" in Pymakr menu to connect/disconnect.
  ```
    ...
    "address": "COM9",
    ...
    ...
    "auto_connect": false,
    ...

  ```

<!--
* _Usually you do not need to specify "sync_folder". When "sync_fodler" is not specifed, "/flash" on the target board is treated as the default project folder and the project folder opened in Visual Studio Code on the host PC is treated as the default project folder.  If "/flash" is specified for "sync_folder", you need to create "/flash/flash" folder on the target board and to create /your project folder/flash on the host PC._
-->
* _Please refer to [File operations in MicroPython Library](https://github.com/renesas/micropython/wiki/MicroPython-Library#file-operations) for file operations such as "Donwload" to hostPC and "Upload" from hostPC._  

<!--
* _Pymakr extension often doesn't work with certain versions of Visual Studio, so you need to check, such as google.
For example, pymakr-1.1.6 and Visual Studio 1.52 work, but 1.53 doesn't._

# Pymakr – Global settings

  <img src="uploads/30886249a458ed054adf319f5394d3b2/image.png">
-->

<!--
## Pymakr Tips
* The Pymakr files are located in the following folders.
  * C:\Users\username\\.vscode\extensions\pycom.pymakr-1.1.16
* The Pymakr configuration file is located in the following folder.
  * C:\Users\username\\.AppData\Roaming\Code\User
* If the COM port connection is interrupted in a Windows environment, Comment out 4 lines from the line 186 of C:\Users\username\\.vscode\extensions\pycom.pymakr-1.1.16\lib\connections\pyserial.js. 

  <img src="uploads/ca02f9a4315165a790099426246488f4/image.png">
-->

<!--
* If Upload fails, set upload_batch_size from 512 to 256 in config.js.
-->

# Edit a program in Jupyter Notebook
* Install Jupyter Notebook
  * Windows10
  * Python 3.8.8
    ```
    python -m pip install jupyter
    pip install --upgrade jupyter_client
    pip install jupyter_micropython_kernel
    jupyter kernelspec list
    jupyter notebook
    ```
* The browser will start
* Select “MicroPython – USB” from New at the top right of the page
* Enter the following command in a cell of the new page
  ```
  %serialconnect to –port=COMx –baud=115200
  ```
* MicroPython code can be executed in cells

  <img src="uploads/fe2045329818b12e250c5179e00db775/image.png"><BR>

  <img src="uploads/e1f0c44843b333b0fc225637d31b3c26/image.png">