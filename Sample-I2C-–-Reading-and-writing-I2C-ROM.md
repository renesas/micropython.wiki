* Use I2C of pyb module. The pyb module I2C is not implemented on the RA4M1 MCU.

![image](uploads/e7908bb03f5aa00a9b7a0a09c459fdfa/image.png)

* Writes and reads 3-byte data (b'abc') from address 2 of the I2C ROM (24LC64).

![image](uploads/a32353f4b7baa42a893fe977d7b17085/image.png)
![image](uploads/876f7ea4b66a0b2564d5f47d98c5271d/image.png)
![image](uploads/ee29d16f47e1bd1d075b33d2e3acc853/image.png)
![image](uploads/7db20a23959837b679aa0ea566bd3d12/image.png)

  * EK-RA6M2 Use I2C channel 1.P400 for scl, P401 for sda
  * Connect 4 pins of SCL, SDA, VCC and GND

