![image](uploads/04968d00a0e75d3408578e3c34f30a00/image.png)

* For the EK-RA6M2 board, Arm Thumb-2 inline assembly capabilities can be used.

```Python
@micropython.asm_thumb
def asm_add(r0, r1):
    add(r0, r0, r1)

asm_add(1, 2)
```

![image](uploads/3598a0a6ec96e96ca5937f086cc32480/image.png)

* For details on the inline assembly function, refer to the following url.
  * https://micropython-docs-ja.readthedocs.io/ja/latest/pyboard/tutorial/assembler.html 