## RA4M1 Clicker ボードでの使い方
* RA4M1 ClickerボードのP402ピン（UART2_RX）をUSBシリアルの送信ピン(TX)、P401ピン（UART2_TX）をUSBシリアルの受信ピン(RX)、GNDピンを相互に接続し、Window 10 PCのUSBコネクタを接続します。 

  |  RA4M1 Clicker board |  USB-Serial Conversion cable |
  | :-:             | :-: |
  | P402 (for UART2_RX)  | TX  |
  | P401 (for UART2_TX) | RX  |
  | GND             | GND |

* デバイスマネージャのポートでUSBシリアルデバイスとして認識されます。 
* 他のボードではUSBディスクとして認識されるものもありますが、RA4M1 ClickerではUSBディスクの機能は実装されていません。 

![image](uploads/a3b8c099fdb0350de8b90edba2a9e2e5/image.png) 

![image](uploads/46850ee7217b5555fb7bdcc2e7f17038/image.png)

## RA4M1 Clicker ピン情報
![image](uploads/3339db0f48126679ec3aecf62d7d142f/image.png)

|  |  | MIKROBUS1 | MIKROBUS1 |  |  |
| :----: | :----: | :----: | :----: | :----: | :----: |
| MBAN | P000 | AN | PWM | P107 | MBPWM |
| MBRST | P407 | RST | INT | P302 | MBINT |
| MBSSL | P103 | CS | RX | P410 | MBRX0 |
| MBSCK | P102 | SCK | TX | P411 | MBTX0 |
| MBMISO | P100 | MISO | SCL | P205 | MBSCL1 |
| MBMOSI | P101 | MOSI | SDA | P206 | MBSDA1 |
|  | 3.3V | 3.3V | 5V | 5V |  |
|  | GND | GND | GND | NC |  |

|  | HD1 |
| :-: | :-: |
| GND | 1 |
| 3.3V | 2 |
| P402 | 3 |
| P401 | 4 |
| P400 | 5 |
| P502 | 6 |
| P501 | 7 |
| P014 | 8 |
| P013 | 9 |
| P012 | 10 |

|  |  |
| --- | :-: |
| Switch1 | P304 |
| Switch2 | P301 |
| LED1 | P409 |
| LED2 | P408 |

## RA4M1 Clickerボードの機能割り当て表

| 周辺 | チャンネル | MCU情報 | 機能 | MCU Pin |補足  |
| :----: | :----: | :----: | :----: | :----: | ------ |
| UART | 1 | SCI_0 | TX | P411 |  |
| UART | 1 | SCI_0 | RX | P410 |  |
| UART | 1 | SCI_0 | CTS | P103 |  |
| UART | 1 | SCI_0 | RTS | P302 |  |
| UART | 2 | SCI_1 | TX | P401 | REPLのデフォルトチャンネル |
| UART | 2 | SCI_1 | RX | P402 |  |
| SPI | 1 | SPI0 | MOSI | P101 |  |
| SPI | 1 | SPI0 | MISO | P100 |  |
| SPI | 1 | SPI0 | SCK | P102 |  |
| SPI |  |  | CS | P103 | デフォルトのチップセレクト |
| I2C | - | - | SCL | P205 | GPIOとして実装 |
| I2C | - | - | SDA | P206 | GPIOとして実装 |
| 外部割込み | - | IRQ5 | IRQ5 | P302 | MBINTに割り当て |
| 外部割込み | - | IRQ5 | IRQ5 | P401 | MBINTに割り当て |
| 外部割込み | - | IRQ6 | IRQ6 | P301 | スイッチ2に割り当て |
| 外部割込み | - | IRQ9 | IRQ9 | P304 | スイッチ1に割り当て |
| ADC 14,12 bit | - | AN0xx | AN000 | P000 |  |
| ADC 14,12 bit | - | AN0xx | AN007 | P012 |  |
| ADC 14,12 bit | - | AN0xx | AN008 | P013 |  |
| ADC 14,12 bit | - | AN0xx | AN009 | P009 |  |
| ADC 14,12 bit | - | AN0xx | AN022 | P100 |  |
| ADC 14,12 bit | - | AN0xx | AN021 | P101 |  |
| ADC 14,12 bit | - | AN0xx | AN020 | P102 |  |
| ADC 14,12 bit | - | AN0xx | AN019 | P103 |  |
| ADC 14,12 bit | - | AN0xx | AN017 | P501 |  |
| ADC 14,12 bit | - | AN0xx | AN018 | P502 |  |
