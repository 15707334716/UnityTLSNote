---
title: CS4L8——Dictionary
date: 2024-09-08T16:22:15Z
---

# CS4L8——Dictionary

## 本章代码关键字

```c#
Dictionary<>					//字典，通过指定类型的键值对存储值
dictionary<>.Add()				//添加键值对
dictionary<>.Remove()			//通过键移除键值对
dictionary<>.Clear()			//清空字典
dictionary<>[]					//通过索引器修改值和获取值
dictionary<>.ContainsKey()		//检测是否存在键
dictionary<>.ContainsValue()	//检测是否存在值
dictionary<>.Count				//字典键值对数量
dictionary<>.Keys 				//字典所有的键
dictionary<>.Values 			//字典所有的值
KeyValuePair<>					//键值对类型
```

# Dictionary\<\>

可以将 `Dictionary<>` 理解为 拥有泛型的 `Hashtable`  
它也是基于键的哈希代码组织起来的 键/值对  
键值对类型从 `Hashtable` 的 `object` 变成了可以自己指定的泛型

使用 `Dictionary<>` 需要引用 `System.Collections.Generic` 这个命名空间

实例化一个 `Dictionary<>` 必须要指明它要装载什么类型的元素

```c#
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        List<int> list = new List<int>();
        List<string> list2 = new List<string>();
        List<bool> list3 = new List<bool>();
    }
}
```

## 增删查改

### 增

> 注意：添加键值对不能重复添加键，如果重复添加键会报错（但可以有相同值）

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Add(3, "222");
//dictionary.Add(1, "123");		//error: System.ArgumentException
```

### 删

只能通过键去删除，删除不存在的键，会没有反应

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Remove(1);
//删除不存在的键，会没有反应
dictionary.Remove(4);
```

#### 清空

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Clear();
```

### 查

索引器通过键获取值，找不到键会直接报错！！！

```c#

Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
Console.WriteLine(dictionary[1]);
Console.WriteLine(dictionary[2]);
//Console.WriteLine(dictionary[4]); //error: System.Collections.Generic.KeyNotFoundException
```

输出：

```c#
123
222
```

#### 检测键是否存在

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
if (dictionary.ContainsKey(1))
{
    Console.WriteLine("存在键为1的键值对");
}
```

输出：

```c#
存在键为1的键值对
```

#### 检测值是否存在

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
if (dictionary.ContainsValue("123"))
{
    Console.WriteLine("存在值为123的键值对");
}
```

输出：

```c#
存在值为123的键值对
```

### 改

通过索引器修改值，只能改键对应的值，无法修改值对应的键

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
Console.WriteLine(dictionary[1]);
dictionary[1] = "555";
Console.WriteLine(dictionary[1]);
```

输出：

```c#
123
555
```

### 遍历

#### 得到键值对对数

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
Console.WriteLine(dictionary.Count);
```

输出：

```c#
2
```

#### foreach 遍历所有键

> 注意！遍历用的临时变量要变成 `Dictionary` 指定的类型，才能用临时变量获取值

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Add(3, "222");
foreach (int key in dictionary.Keys)
{
    //注意键值对顺序没有简单的规定规律！！！
    Console.WriteLine("键：" + key);
    Console.WriteLine("值：" + dictionary[key]);
}
```

输出：

```c#
键：1
值：123
键：2
值：222
键：3
值：222
```

#### 遍历所有值

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Add(3, "222");
foreach (string value in dictionary.Values)
{
    Console.WriteLine("值：" + value);
}
```

输出：

```c#
值：123
值：222
值：222
```

#### 键值对一起遍历

用 `KeyValuePair<键类型, 值类型>` 来作为临时变量类型

```c#
Dictionary<int, string> dictionary = new Dictionary<int, string>();
dictionary.Add(1, "123");
dictionary.Add(2, "222");
dictionary.Add(3, "222");
foreach (KeyValuePair<int, string> item in dictionary)
{
    Console.WriteLine("键：" + item.Key + "，值：" + item.Value);
}
```

输出：

```c#
键：1，值：123
键：2，值：222
键：3，值：222
```
