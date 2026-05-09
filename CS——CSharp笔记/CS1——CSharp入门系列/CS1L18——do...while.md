---
title: CS1L18——do...while
date: 2023-08-11T20:43:09Z
---

# CS1L18——do...while

# do...while

`while` 循环 是先判断条件再执行  
`do...while` 循环是先斩后奏，先至少执行一次循环语句块的逻辑 再判断是否继续

```c#
do
{
    do while循环语句块;
}
while (bool类型的值);
```

如果满足`while`语句条件，则回到`do`代码块开头  
**注意！****`do...while`** **语句存在一个重要的分号**

`if`、`switch`、`while`、`do...while` 都可以相互嵌套  
`continue` 和 `break` 也可以使用

```c#
do
{
    Console.WriteLine("do while 循环语句")
} 
while (false);

int a = 0;
do 
{
    ++a;
} 
while (a < 2);

do
{
    ++a;
    if (a == 0)
    {

    }
} 
while (false);
```
