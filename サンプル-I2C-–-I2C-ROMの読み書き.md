![image](uploads/33d07f4c7944cb006f4aae506953a15c/image.png)

* pyb モジュールのI2Cを使用します。pybモジュールのI2CはRA4M1 MCUには実装されていません。
* I2C ROM (24LC64)の2番地から3バイトデータ(b’abc’)を書き込み、読み出します。
* EK-RA6M2の例：

```Python
from pyb import I2C
import time

i2c = I2C(1)
i2c.init(baudrate=100000)
#i2c.scan()

i2c.mem_write("abc", 0x50, 2, timeout=1000, addr_size=16)
data = i2c.mem_read(3, 0x50, 2, timeout=1000, addr_size=16)
print(data)
```

![image](uploads/6ed2045e81f690290a618caafaca2acf/image.png)

![image](uploads/c6c04b226b9827b9d6b44a66bc121c34/image.png)

![image](uploads/8df67c5c0151bc9cb73569c9659370c6/image.png)

* EK-RA6M2のI2Cチャネル1を使用します。
* sclにP400, sdaにP401, VCC, GNDの4ピンを接続します。
