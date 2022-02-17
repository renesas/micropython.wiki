![image](uploads/a169e2323744e9b2a5a6dc050e28d155/image.png)

* I2Cバスをスキャンして、接続されているデバイスのアドレスを表示します。

* RA4M1 Clickerの例： scl(P205), sda(P206), VCC, GND の4ピンを接続します。

```Python
import machine

i2c = machine.I2C(scl=machine.Pin.cpu.P205, sda=machine.Pin.cpu.P206)

print('Scan i2c bus...')
devices = i2c.scan()

if len(devices) == 0:
  print("No i2c device !")
else:
  print('i2c devices found: ', len(devices))

for device in devices:
  print("Decimal address: ", device, " | Hexa address: ", hex(device))
```

  ![image](uploads/i2c_scan.png)


* EK-RA6M2の例： scl(P100), sda(P206), VCC, GND の4ピンを接続します。

```Python
import machine

i2c = machine.I2C(scl=machine.Pin.cpu.P100, sda=machine.Pin.cpu.P206)

print('Scan i2c bus...')
devices = i2c.scan()

if len(devices) == 0:
  print("No i2c device !")
else:
  print('i2c devices found: ', len(devices))

for device in devices:
  print("Decimal address: ", device, " | Hexa address: ", hex(device))
```

  ![image](uploads/i2c_scan.png)

* ソフトウェアI2Cなので、別のピンでも接続できます。
