总体来说，步骤是这样的：

* 先找到四张表`Lazy Symbol Pointer Table`、`Indirect Symbol Table`、`Symbol Table`、`String Table`。
* MachO有个规律：`Lazy Symbol Pointer Table`中第`index`行代表的函数和`Indirect Symbol Table`中第`index`行代表的函数是一样的。
* `Indirect Symbol Table`中`value`值表示`Symbol Table`的`index`。
* 找到`Symbol Table`的中对应`index`的对象，其`data`代表`String Table`的偏移值。
* 用`String Table`的基值，也就是第一行的`pFile`值，加上`Symbol Table`的中取到的偏移值，就能得到`Indirect Symbol Table`中`value`（这个`value`代表函数的偏移值）代表的函数名了。

![Lazy Symbol Pointer Table](https://github.com/binzi56/iOSSmallKnowledgePool/blob/master/整理的小知识点/resources/MachO_NSLog/1.png)

懒加载表与动态表`index`是一一对应, 所以找到动态表`NSLog`位置;

![Indirect Symbol Table](https://github.com/binzi56/iOSSmallKnowledgePool/tree/master/整理的小知识点/resources/MachO_NSLog/2.png)


![Symbol Table](https://github.com/binzi56/iOSSmallKnowledgePool/tree/master/整理的小知识点/resources/MachO_NSLog/3.png)

动态表的`data`值对应符号表的下标(`0x76`), 符号表初始offset(0x64D0);

![Symbol Table](https://github.com/binzi56/iOSSmallKnowledgePool/tree/master/整理的小知识点/resources/MachO_NSLog/4.png)

实际下标位置为初始0ffset(`0x64D0`)+`0x10`*下标(`0x76`)=当前offset(`0x6c30`)
这里下标所对应的`data`值(`0xce`)即为字符串表的偏移量;

![String Table](https://github.com/binzi56/iOSSmallKnowledgePool/tree/master/整理的小知识点/resources/MachO_NSLog/5.png)

pFile初始值(`0x6DF4`)+偏移量(`0xce`)=函数名位置(`0x6ec2`);
在表中查得字符串以“_”开头，以“.”结尾。所得的字符串就是外部函数地址所对应的函数名。
