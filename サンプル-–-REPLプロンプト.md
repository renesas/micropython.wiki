![image](uploads/d94eb204a05f80ece4d2b1fb90fae666/image.png)

* REPL(Read Evaluate Print Loop )プロンプトからノンブロッキングでキー入力し、それを表示します。

```Python
from sys import stdin, stdout
from select import poll, POLLIN

poller = poll()
poller.register(stdin, POLLIN)

while True:
    for k, ev in poller.poll(10):
        c = stdin.read(1)
        n = stdout.write(c)
        if c == "\r":
            stdout.write("\n")
```

![image](uploads/c872da03cbdc21f40a97b1c8719168a2/image.png)
