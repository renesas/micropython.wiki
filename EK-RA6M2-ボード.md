## EK-RA6M2 ボードでの使い方 
* EK-RA6M2ボードのP410ピン(J2-RXD0 for UART1_RX)をUSBシリアルの送信ピン(TX)、P411ピン(J2-CTTS7 for UART1_TX)をUSBシリアルの受信ピン(RX)、GNDピンを相互に接続し、Window 10 PCのUSBコネクタを接続します。

  |  EK-RA6M2 board |  USB-Serial Conversion cable |
  | :-:             | :-: |
  | P410 (J2-RXD0 for UART_RX)  | TX  |
  | P411 (J2-CTTS7 for UART_TX) | RX  |
  | GND             | GND |
  
* デバイスマネージャのポートでUSBシリアルデバイスとして認識されます。
* 他のボードではUSBディスクとして認識されるものもありますが、EK-RA6M2ではUSBディスクの機能は実装されていません。

![image](uploads/8404fbed0df354b19080946018e55112/image.png)


![p11_fig_jp.png](uploads/p11_fig_jp.png)


## EK-RA6M2ボードの機能割り当て表1 – URAT/SPI/I2C

| 周辺 | チャンネル | MCU情報 | 機能 | MCU Pin | 補足 | 
| :-: | :-: | :-: | :-: | :-: | --- |
| UART | 1 | SCI0 | TX  | P411 | REPLのデフォルトチャンネル |
| UART | 1 | SCI0 | RX  | P410 | REPLのデフォルトチャンネル |
| UART | 1 | SCI0 | CTS | P103 | REPLのデフォルトチャンネル |
| UART | 1 | SCI0 | RTS | P302 | REPLのデフォルトチャンネル |
| UART | 2 | SCI1 | TX  | P213 | XTAL接続(ジャンパ接続必要) |
| UART | 2 | SCI1 | RX  | P212 | EXTAL接続(ジャンパ接続必要) |
| UART | 3 | SCI2 | TX  | P302 |  |
| UART | 3 | SCI2 | RX  | P301 |  |
| UART | 4 | SCI3 | TX  | P310 |  |
| UART | 4 | SCI3 | RX  | P309 |  |
| UART | 5 | SCI4 | TX  | P205 |  |
| UART | 5 | SCI4 | RX  | P206 |  |
| UART | 6 | SCI5 | TX  | P501 |  |
| UART | 6 | SCI5 | RX  | P502 |  |
| UART | 7 | SCI6 | TX  | P305 |  |
| UART | 7 | SCI6 | RX  | P304 |  |
| UART | 8 | SCI7 | TX  | P401 |  |
| UART | 8 | SCI7 | RX  | P402 |  |
| UART | 8 | SCI7 | CTS | P400 |  |
| UART | 8 | SCI7 | RTS | P403 |  |
| UART | 9 | SCI8 | TX  | P105 | スイッチ1と競合  |
| UART | 9 | SCI8 | RX  | P104 |  |
| UART | 10 | SCI9 | TX  | P602 |  |
| UART | 10 | SCI9 | RX  | P601 |  |

| 周辺 | チャンネル | MCU情報 | 機能 | MCU Pin | 補足 | 
| :-: | :-: | :-: | :-: | :-: | --- |
| SPI | 1 or X | SPI0 | MOSI | P101 |  |
| SPI | 1 or X | SPI0 | MISO | P100 |  |
| SPI | 1 or X | SPI0 | SCK  | P102 |  |
| SPI | 1 or X |      | CS   | P103 | デフォルトのチップセレクト  |
| SPI | 1 or X | SPI1 | MOSI | P203 |  |
| SPI | 1 or X | SPI1 | MISO | P202 |  |
| SPI | 1 or X | SPI1 | SCK  | P204 |  |
| SPI | 1 or X |      | CS   | P205 | デフォルトのチップセレクト  |
| I2C | 1 or X | IIC0 | SCL | P400 | UARTと排他 |
| I2C | 1 or X | IIC0 | SDA | P400 | UARTと排他 |
| I2C | 2 or Y | IIC1 | SCL | P100 | SPIと排他 |
| I2C | 2 or Y | IIC1 | SDA | P206 |  |

## EK-RA6M2ボードの機能割り当て表2 - 外部割込み

| 周辺 | チャンネル | MCU情報 | 機能 | MCU Pin | 補足 | 
| :-: | :-: | :-: | :-: | :-: | --- |
| 外部割込み | - | IRQ0  | IRQ0  | P105 |  |
| 外部割込み | - | IRQ0  | IRQ0  | P206 |  |
| 外部割込み | - | IRQ0  | IRQ0  | P400 |  |
| 外部割込み | - | IRQ1  | IRQ1  | P101 |  |
| 外部割込み | - | IRQ1  | IRQ1  | P104 |  |
| 外部割込み | - | IRQ1  | IRQ1  | P205 |  |
| 外部割込み | - | IRQ2  | IRQ2  | P100 |  |
| 外部割込み | - | IRQ2  | IRQ2  | P203 |  |
| 外部割込み | - | IRQ3  | IRQ3  | P110 |  |
| 外部割込み | - | IRQ3  | IRQ3  | P212 |  |
| 外部割込み | - | IRQ4  | IRQ4  | P111 |  |
| 外部割込み | - | IRQ4  | IRQ4  | P402 |  |
| 外部割込み | - | IRQ4  | IRQ4  | P411 |  |
| 外部割込み | - | IRQ5  | IRQ5  | P302 |  |
| 外部割込み | - | IRQ5  | IRQ5  | P410 |  |
| 外部割込み | - | IRQ5  | IRQ5  | P401 |  |
| 外部割込み | - | IRQ6  | IRQ6  | P000 |  |
| 外部割込み | - | IRQ6  | IRQ6  | P301 |  |
| 外部割込み | - | IRQ6  | IRQ6  | P409 |  |
| 外部割込み | - | IRQ7  | IRQ7  | P001 |  |
| 外部割込み | - | IRQ7  | IRQ7  | P408 |  |
| 外部割込み | - | IRQ8  | IRQ8  | P302 |  |
| 外部割込み | - | IRQ8  | IRQ8  | P410 |  |
| 外部割込み | - | IRQ8  | IRQ8  | P401 |  |
| 外部割込み | - | IRQ9  | IRQ9  | P000 |  |
| 外部割込み | - | IRQ9  | IRQ9  | P301 |  |
| 外部割込み | - | IRQ9  | IRQ9  | P409 |  |
| 外部割込み | - | IRQ10 | IRQ10 | P709 |  |
| 外部割込み | - | IRQ11 | IRQ11 | P006 |  |
| 外部割込み | - | IRQ11 | IRQ11 | P501 |  |
| 外部割込み | - | IRQ11 | IRQ11 | P708 |  |
| 外部割込み | - | IRQ12 | IRQ12 | P008 |  |
| 外部割込み | - | IRQ12 | IRQ12 | P502 |  |
| 外部割込み | - | IRQ13 | IRQ13 | P015 |  |
| 外部割込み | - | IRQ14 | IRQ14 | P505 |  |
| 外部割込み | - | IRQ14 | IRQ14 | P512 |  |
| 外部割込み | - | IRQ15 | IRQ15 | P506 |  |
| 外部割込み | - | IRQ15 | IRQ15 | P511 |  |
