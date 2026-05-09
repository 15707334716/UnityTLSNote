---
title: CS1SL3——随机数
date: 2023-08-11T20:55:42Z
---

# CS1SL3——随机数

## 生成随机数对象

```c#
Random r = new Random();
```

## 生成随机数

```c#
int i = r.Next(); //生成一个非负数的随机数
Console.WriteLine(i);

i = r.Next(100);  //生成一个0~99的随机数 左边始终是0 右边是100 遵循左包含右不包含原则
Console.WriteLine(i);

i = r.Next(5,100);  //生成一个5~99的随机数 左边是5 右边是100 遵循左包含右不包含原则
Console.WriteLine(i);
```


