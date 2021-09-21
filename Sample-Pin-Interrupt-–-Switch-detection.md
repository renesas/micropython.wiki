![image](uploads/e6986f704de1a370dd1e8cb0487006a8/image.png)
* Pressing Button Switch,  print (“intr”) is executed.
* Specify P304 for RA4M1 Clicker, P105 for EK-RA6M2.	
* Example for RA4M1 Clicker:

```Python
from pyb import Pin,ExtInt

callback = lambda e: print("intr")
ext = ExtInt(Pin(Pin.cpu.P304, Pin.IN, Pin.PULL_UP), ExtInt.IRQ_RISING, Pin.PULL_UP, callback)
```

* In order to perform pin interrupt, the pin needs to be assigned as IRQx, and IRQ interrupt must be enabled in MicroPython Firmware.