![image](uploads/3e0e8431f025a75d3873f9a3fc807523/image.png)

* NeoPixel Ring - 12連フルカラーシリアルLEDを赤、緑、青、白色に点灯します。

![image](uploads/d5090b23239f43d0adcee05ef995796f/image.png)

![image](uploads/bec7818e2b39c67cbc9ff092af6f83a2/image.png)

* NeoPixelのDataInピンをMCUのP101 (SPI-MOSI)ピンと接続、さらに5V, GNDを相互接続、合計3ピン

### NeoPixelドライバの補足

* オリジナルは、https://github.com/JanBednarik/micropython-ws2812 
* SPIの1クロックをNeoPixelのLowパルス、2クロックをHighパルスに割り当て、4クロックで１ビットを表現し、ソフト処理、割り込みで波形が乱れないように、DMAで送信しています。
* 本実装では、DMAは使用せず、エンコード方法を踏襲し、４クロックで１ビットを表現し、SPIの３２ビット転送で１バイトデータを転送しています。

![image](uploads/cece0cb9776fb2222458e79123d32486/image.png)

* 01010101の１バイトデータを送信する際の波形