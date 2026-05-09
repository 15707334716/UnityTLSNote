---
title: CS4L2——Stack
date: 2024-09-06T15:49:22Z
---

# CS4L2——Stack

## 本章代码关键字

```c#
Stack				//栈类，使用object存储所有值
stack.Push()		//向栈压入值
stack.Pop()			//从栈弹出值
stack.Peek()		//查看栈顶部值，不弹出
stack.Contains()	//栈是否存在某个元素
stack.Clear()		//清空栈
stack.Count			//栈的数量
stack.ToArray()		//栈转换为数组
```

# Stack

`Stack`（栈）是一个C#为我们封装好的类，它的本质是 `object[]` 数组，只是封装了特殊的存储规则

`Stack` 是栈存储容器，栈是一种先进后出的数据结构  
先存入的数据后获取，后存入的数据先获取，栈是先进后出

![[assets/image-20240906155229-nz2ay2q.png]]

使用 `Stack` 需要引用 `System.Collections` 这个命名空间

```c#
using System.Collections;

class Program
{
    static void Main(string[] args)
    {
        Stack stack = new Stack();
    }
}
```

## 压取查改

### 压

向栈增加元素通常被称为压栈，因为它类似于向弹匣压入子弹，可以放任意类型，但只能一个一个放

```c#
class Test { }

using System.Collections;

class Program
{
    static void Main(string[] args)
    {
        Stack stack = new Stack();
        stack.Push(1);
        stack.Push("123");
        stack.Push(true);
        stack.Push(1.2f);
        stack.Push(new Test());
    }
}
```

### 取（弹）

栈不存在删除的概念，只有取的概念，即弹栈，类似于弹匣弹出子弹

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);
stack.Push(1.2f);

object v = stack.Pop();
Console.WriteLine(v);
```

输出：

```c#
1.2
```

### 查

栈无法查看指定位置的元素，只能查看栈顶的内容

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

object? v = stack.Peek();
Console.WriteLine(v);
```

输出：

```c#
True
```

#### 查看元素是否存在与栈中

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

//查看元素是否存在与栈中
if (stack.Contains("123"))
{
    Console.WriteLine("存在");
}
```

输出：

```c#
存在
```

### 改

栈无法改变其中元素，只能压和取，实在要改，只能清空

#### 清空

```c#
stack.Clear();
```

### 遍历

#### 栈元素数量

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

Console.WriteLine(stack.Count);
```

输出：

```c#
3
```

#### foreach 迭代器循环

`Stack` 不能用 `for` 循环，因为 `Stack` 没有索引器，只能通过 迭代器 `foreach` 遍历

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

foreach (var item in stack)
{
    Console.WriteLine(item);
}
```

输出：

```c#
True
123
1
```

#### 转换为数组

还有一种遍历 `stack`的方式，将栈转换为 `object` 的数组，遍历出来的顺序也是从栈顶到栈底

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

object[] array = stack.ToArray();

for (int i = 0; i < array.Length; i++)
{
    Console.WriteLine(array[i]);
}
```

输出：

```c#
True
123
1
```

#### 循环弹栈

```c#
Stack stack = new Stack();
stack.Push(1);
stack.Push("123");
stack.Push(true);

Console.WriteLine("stack.Count: " + stack.Count);
while (stack.Count > 0)
{
    object o = stack.Pop();
    Console.WriteLine(o);
}
Console.WriteLine("stack.Count: " + stack.Count);
```

输出：

```c#
stack.Count: 3
True
123
1
stack.Count: 0
```

## 装箱拆箱

由于用万物之父 `object` 来存储数据，自然存在装箱拆箱，  
当往其中进行值类型存储时就是在装箱，将值类型对象取出来转换使用时，就是在拆箱


