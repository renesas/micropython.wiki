![image](uploads/980df737f69abd2bad734b8d03cf50a9/image.png)
* The software timer function calls print (2) every 2 seconds.

```Python
from machine import Timer

tim = Timer(-1)
tim.init(period=2000, mode=Timer.PERIODIC, callback=lambda t:print(2))
```

![image](uploads/98a2774ac7c67b3ea4fa2677d6db5190/image.png)