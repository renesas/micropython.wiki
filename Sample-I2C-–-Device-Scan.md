![image](uploads/4c6ac7e91ea225734f3eb7a2db5949ff/image.png)

* Scan I2C bus and list connected devices.

* Example for RA4M1 Clicker: Connect scl(P205), sda(P206), VCC and GND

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


* Example for EK-RA6M2: Connect scl(P100), sda(P206), VCC and GND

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


  * Other pin can be used because this feature is supported by software I2C.