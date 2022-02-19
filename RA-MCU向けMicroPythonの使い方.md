* MicroPythonの実装をRenesas RA MCUに移植したものです。
  * [RA4M1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra4m1-32-bit-microcontrollers-48mhz-arm-cortex-m4-and-lcd-controller-and-cap-touch-hmi)
  (48MHz Arm Cortex-M4)
  および
  [RA6M2](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra6m2-32-bit-microcontrollers-120mhz-medium-size-memory-integration-and-ethernet)
  (120MHz Arm Cortex-M4)
  をサポートしています。
  * 対象のボードは、
  [RA4M1_Clicker](https://www.mikroe.com/ra4m1-clicker)ボード、
  [EK-RA6M2](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m2-ra6m2-mcu-group-evaluation-board)ボードです。
  * [RA4W1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra4w1-low-energy-single-chip-32-bit-microcontrollers-48mhz-bluetooth-50)
  (48MHz Arm Cortex-M4)
  の[EK-RA4W1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra4w1-evaluation-kit-ra4w1-mcu-group)ボード
  および
  [RA6M1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ra6m1-32-bit-microcontrollers-120mhz-optimized-entry-point-ra6-series)
  (120MHz Arm Cortex-M4)
  の
  [EK-RA6M1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/ek-ra6m1-evaluation-kit-ra6m1-mcu-group)
  ボードにも移植してありますが、未テストです。
* 移植した機能は pyboard の一部です。
  * 使い方の詳細については、リリースページの[HTMLドキュメント](https://github.com/renesas/micropython/releases/download/v1.18-ra-1.0.0/html-v1.18-ra-1.0.0.zip)を参照ください
  * RA board用のrabモジュールはpybモジュールの別名として定義されています。
  * ただし、Hardware Timer, PWM(Servo), USB, CAN, WDT...は未実装です。
  * Pyboardの一部のモジュールのパラメータが実装できていないものがあります。
  * MicroPythonのその他のMCU向けの実装とはモジュールが異なります。

## 用意するもの
* Windows 10が動作するPC 
  * ターミナルソフトウェア_ここではTera_Termを使用します。
* 対象のボード  

  <img src="uploads/ef6379d36c0aecea3684727193465796/image.png"> 　あるいは　<img src="uploads/6b7aea16653fe9cef94b5f17f1286c07/image.png">

* USBシリアル変換_ケーブル  

  <img src="uploads/4f57d3353a97645bb3f18cb3baf6bbb1/image.png">
  
<!--
あるいは　<img src="uploads/4f327eb6ff1dbfa7c45c1c540b05dbba/image.png"> <img src="uploads/e4810868b0d20251c5b15d0d2813875e/image.png">
-->

* その他ガジェット  
  * MAX7129_8x8_LED_Matrixボード  
  * NeoPixel_Ring_12個  
  * ...  

## ファームウェアの書き込み方法
* [リリースページ](https://github.com/renesas/micropython/releases/tag/v1.18-ra-1.0.0)から[プリビルドされたイメージファイル（Hexファイル）](https://github.com/renesas/micropython/releases/download/v1.18-ra-1.0.0/prebuild-images-v1.18-ra-1.0.0.zip)をダウンロードします。

* [J-Link Software and Documentation pack](https://www.segger.com/downloads/jlink/)をダウンロードして_PCにインストールします。

  <img src="uploads/2442764ac192ec18592399e34fd48ebe/image.png" width=480px>

* J-Flash-Liteプログラムを実行します。

  <img src="uploads/8d46c8e2b0aeb5f535d3e8be9ff57c8e/image.png"><BR>

  <img src="uploads/2c2e273d70f18241f32a8034ae04c40e/image.png" width=480px>

* ターゲットのデバイスを選択して ターゲットボード用のHEXファイル（firmware.hex）を指定します。


  |     BOARD   |    DEVICE    |
  |-------------|--------------|
  |RA4M1 Clicker|   R7FA4M1AB  |
  | EK-RA6M2    |   R7FA6M2AF  |
  | EK-RA4M1    |   R7FA4M1AB  |
  | EK-RA6M1    |   R7FA6M1AD  |
  | EK-RA4W1    |   R7FA4W1AD2CNG  |


* Program_Device のボタンを押して HEXファイルをターゲットデバイスに書き込みます。

  <img src="uploads/8f4a3cd59b2e62d80657a887c24f1a3c/image.png" width=480px>

