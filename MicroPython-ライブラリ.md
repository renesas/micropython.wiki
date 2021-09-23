## MicroPython ライブラリ
* MicroPython に組み込まれているモジュール(関数とクラスのライブラリ)は大きく２つあります
  * 標準Pythonの機能のサブセットを実装したもの
    * 標準Python(CPythonと呼んでいる)のモジュール名とモジュール名の先頭に’u’をつけたモジュール名(例. osとuos)
    * ユーザーがPythonコードで拡張できるもの、できないもの
  * 特定の MicroPython ポート に固有のモジュール
    * MCU毎にモジュール名、使い方(API)が異なります。 - RA MCUでは、pybモジュールとrabモジュールは同じもの
    * ターゲットボードに固有のモジュール(例 pyb, rab, esp32…)とターゲットボードに共通のモジュール(例. machine)
  * ボードで使用できるモジュールは、help(“module”)で確認できます。
  * RA4M1 ClickerボードとEK-RA6M2ボードでは使用できるモジュールが異なります。
    * Flash容量の制限でRA4M1 Clickerボードに実装されているモジュールは制限されています。

    ![image](uploads/e28a03436b67a58349948d3d9d9039b7/p25.png)

  * MicroPython に組み込まれているモジュールの詳細は、以下のurlを参照ください
    * https://micropython-docs-ja.readthedocs.io/ja/latest/library/index.html

 ## RA MCUに固有のモジュール
| Pybモジュールクラス | Rabモジュールクラス | 概要 |
| ------ | ------ | ------ |
| Accel | 未実装 | 加速度センサー |
| ADC   | ADC    | AD変換 |
| CAN   | 未実装 | CAN(controller area network communication bus) |
| DAC   | 未実装    | DA変換 |
| Extlnt | Extlnt | I/Oピンによる外部割込み |
| I2C   | I2C    |  I2C (a two-wire serial protocol) |
| LCD   | 未実装 | LCD制御 |
| LED   | LED    | LEDオブジェクト |
| Pin   | Pin    | I/Oピン |
| PinAF | 未実装    | ピン周辺機能 |
| RTC   | RTC    | リアルタイマー |
| Servo | 未実装 | サーボ(PWM) |
| SPI   | SPI    | SPI (a master-driven serial protocol) |
| Switch | Switch | スイッチ |
| Timer  | Timer  | タイマー |
| TimerChannel | 同等機能なし | タイマー向けチャネル設定 |
| UART   | UART    | シリアル通信 |
| USB_HID | 未実装    | USB Human Interface Device (HID) |
| USB_VCP | 未実装    | USB仮想COMポート |

## MicroPython ライブラリの補足
* ソフトウェアTimer: 定義は、1msのSystickをもとに1ms毎に登録したタスクを実行するかどうかを決定する機能
* ハードウェアTimer: RA MCUのAGTの２チャンネルで、周期タイマーで登録したタスクを実行する機能

* ソフトウェアI2C/SPI: 定義は、GPIOピンのbitbang機能で実装したI2C/SPI機能
* ハードウェアI2C/SPI: MCUの周辺モジュール機能で実装したI2C/SPI機能

* ソフトウェアI2C/SPI/Timer: machineモジュールから呼び出します
* ハードウェアI2C/SPI/Timer: 一般にMCU固有のモジュール(例. pyb/rab)から呼び出します

* RA4M1 Clickerでは、ソフトウェアTimerとソフトウェアI2Cのみ。SPIはソフトウェア、ハードウェアを利用できます。
* EK-RA6M2では、ソフトウェアI2C/SPI/TimerとハードウェアI2C/SPI/Timerの両方が利用できます。

## ファイル操作
* 別ファイルのPythonのモジュールを利用する場合には、Pythonのモジュールファイルをあらかじめターゲットボードにコピーしておく必要がある。その場合は、ampyコマンドやVisial Studio CodeのPyMakrなどを利用する

* ホストからampyコマンドを使用する

  ```
  ampy -p COM6 get main.py
  ```

  ![image](uploads/a3502ab0173c1c5dda3a83082e240709/p28.png)  

* ampyコマンドをホストにインストールする

  ```
  pip install adafruit-ampy 
  ```

* ホストからVisual Studio CodeのPyMakrでファイルをUpload/Downloadする

  ![image](uploads/fbdb6fddb0c823bd1ebf149de4a1e3ed/p28_2.png)

* MicroPythonのコンソールからosモジュールを使用する

  ```Python
  import os
  os.listdir()
  os.listdir('/flash')
  ```

  ![image](uploads/ca2064190b8505bd8869959c10d882f8/p28_3.png)
