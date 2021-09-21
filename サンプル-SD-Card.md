![image](uploads/c2109a17b1cdb16841dc5beaf7a9076c/image.png)

* SD Cardをマウントします

```Python
import pyb
import os

sd = pyb.SDCard()
os.mount(sd, "/sd")
os.listdir("/")
```

* EK-RA6M2の場合: SD-CSをP111, SD-MOSIをP101、SD-MISOをP100、SD-CLKをP102、SD-VCCをVCC、SD-GNDをGNDに接続します。

* RA4M1 Clickerの場合: SD-CSをP103, SD-MOSIをP101、SD-MISOをP100、SD-CLKをP102、SD-VCCをVCC、SD-GNDをGNDに接続します。

* 動作確認デバイス： MH-SD Card Module