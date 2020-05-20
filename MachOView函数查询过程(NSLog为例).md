总体来说，步骤是这样的：

* 先找到四张表`Lazy Symbol Pointer Table`、`Indirect Symbol Table`、`Symbol Table`、`String Table`。
* MachO有个规律：`Lazy Symbol Pointer Table`中第`index`行代表的函数和`Indirect Symbol Table`中第`index`行代表的函数是一样的。
* `Indirect Symbol Table`中`value`值表示`Symbol Table`的`index`。
* 找到`Symbol Table`的中对应`index`的对象，其`data`代表`String Table`的偏移值。
* 用`String Table`的基值，也就是第一行的`pFile`值，加上`Symbol Table`的中取到的偏移值，就能得到`Indirect Symbol Table`中`value`（这个`value`代表函数的偏移值）代表的函数名了。

![lazy symbol pointer table](./resources/MachO_NSLog/1.png)


