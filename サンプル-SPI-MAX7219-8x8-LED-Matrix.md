![image](uploads/02e34735c1ff87d84da07d06bdb75258/image.png)

* MAX7219 8x8 LED MatrixをSPI-チャンネル1(MCUのSPI0) 、CSをP103ピン(Header24)に接続. 予め、ampyなどで、[max7219.py](https://github.com/mcauser/micropython-max7219)モジュールをボードにUploadしておく。
* RA4M1 Clickerの例：

```Python
import pyb
import max7219
from machine import Pin, SPI
spi= SPI(1)
cs= Pin.cpu.P103
cs.init(cs.OUT, True)
display = max7219.Matrix8x8(spi, cs, 1)
# “1”を座標(0,0)でカラー1で描画
display.text("1",0,0,1)
display.show()
# 消去後、”A”を座標(0,0)にカラー1で描画
pyb.delay(1000)
display.fill(0)
display.show()
display.text("A",0,0,1)
display.show()
#消去後、縦線、横線をカラー1で描画
pyb.delay(1000)
display.fill(0)
display.hline(0,4,8,1)
display.vline(4,0,8,1)
display.show()
```


![image](uploads/a53d0802a56d18c08ed9b795331c75a1/image.png)
