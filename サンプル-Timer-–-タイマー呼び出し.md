![image](uploads/ffc5b7f37939d7c047854057ea0ee35f/image.png)

* ソフトウェアタイマ機能で、２秒ごとに、print(2)を呼び出します。

```Python
from machine import Timer

tim = Timer(-1)
tim.init(period=2000, mode=Timer.PERIODIC, callback=lambda t:print(2))
```

![image](uploads/c2c26425bb67a2dc1919a982fab4aec5/image.png)
