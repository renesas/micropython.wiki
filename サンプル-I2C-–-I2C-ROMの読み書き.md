![image](uploads/33d07f4c7944cb006f4aae506953a15c/image.png)

* pyb モジュールのI2Cを使用。pybモジュールのI2CはRA4M1 MCUには実装されていません。
* I2C ROM (24LC64)の2番地から3バイトデータ(b’abc’)を書き込み、読み出します

![image](uploads/4d22f2fcfe9c07816b1424fd5a080411/image.png)

![image](uploads/6ed2045e81f690290a618caafaca2acf/image.png)

![image](uploads/c6c04b226b9827b9d6b44a66bc121c34/image.png)

![image](uploads/8df67c5c0151bc9cb73569c9659370c6/image.png)

* EK-RA6M2 I2Cチャネル1を使用します。
  * sclにP400, sdaにP401
* SCL, SDA, VCC, GNDの4ピンを接続
