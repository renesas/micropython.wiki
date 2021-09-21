![image](uploads/9f24d1ba251a2ca678919971ac6d9485/image.png)

* Mount SD Card

```Python
import pyb
import os

sd = pyb.SDCard()
os.mount(sd, "/sd")
os.listdir("/")
```

* For EK-RA6M2: Connect SD-CS to P111, SD-MOSI to P101, SD-MISO to P100, SD-CLK to P102, SD-VCC to VCC, and SD-GND to GND.
* For RA4M1 Clicker: Connect SD-CS to P103, SD-MOSI to P101, SD-MISO to P100, SD-CLK to P102, SD-VCC to VCC, and SD-GND to GND.

* Confirmed device: MH-SD Card Module