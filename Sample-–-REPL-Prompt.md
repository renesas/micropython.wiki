![image](uploads/b0de35640ec6d517354759d2c1b2ec1c/image.png)

* Key in non-blocking from the REPL (Read Evaluate Print Loop) prompt to display it.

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

![image](uploads/47d40e4028bff796833dc68002fcb494/image.png)