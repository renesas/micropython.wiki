![image](uploads/ad67c86e97806b299b523badbb16a10e/image.png)

* EK-RA6M2ボードでは、CPython 3.8 Asyncioサブセット機能が使用できます。
* 3つのインスタンスでそれぞれカウントした値を表示します。

```Python
import uasyncio as asyncio
async def bar(x):
  count = 0
  while True:
    count += 1
    print('Instance: {} count: {}'.format(x, count))
    await asyncio.sleep(1)   # Pause 1s

async def main():
  for x in range(3):
    asyncio.create_task(bar(x))
  await asyncio.sleep(10)

asyncio.run(main())
```

![image](uploads/ad9194985f55927881df30d78f9e09fd/image.png)

* asyncio機能の詳細は、以下のurlを参照ください
  * https://github.com/peterhinch/micropython-async/blob/master/v3/docs/TUTORIAL.md 　

