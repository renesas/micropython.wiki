![image](uploads/c2109a17b1cdb16841dc5beaf7a9076c/image.png)

* SD Cardをマウントします

```Python
import pyb
import os

sd = pyb.SDCard()
os.mount(sd, "/sd")
os.listdir("/")
```

* EK-RA6M2の場合、以下のように接続します。

  | SD PIN    |  RA4M1 Cliker PIN |
  |-----------|-------------------|
  | CS        |  P111             |
  | MOSI      |  P101             |
  | MISO      |  P100             |
  | CLK       |  P102             |
  | VCC       |  VCC              |
  | GND       |  GND              |

* RA4M1 Clickerの場合、以下のように接続します。  

  | SD PIN    |  RA4M1 Cliker PIN |
  |-----------|-------------------|
  | CS        |  P103             |
  | MOSI      | P101              |
  | MISO      | P100              |
  | CLK       | P102              |
  | VCC       | VCC               |
  | GND       | GND               |

* 動作確認デバイス： MH-SD Card Module