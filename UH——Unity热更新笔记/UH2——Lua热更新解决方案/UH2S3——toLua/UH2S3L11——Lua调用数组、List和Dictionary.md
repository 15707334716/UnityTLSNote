---
title: UH2S3L11——Lua调用数组、List和Dictionary
date: 2024-03-01T14:06:20Z
---

# UH2S3L11——Lua调用数组、List和Dictionary

## 本章代码关键字

```lua
System.Array.CreateInstance()								--创建数组
System.Collections.Generic.List_泛型参数()					--创建列表，需要先在CustomSetting中去添加对应类型
System.Collections.Generic.Dictionary_键泛型参数_值泛型参数()	--创建字典，需要先在CustomSetting中去添加对应类型
字典:TryGetValue()											--尝试获取值，以字符串为键的的字典只能通过该方法获取值
```

## Lua调用C#数组

假设我们要调用下面这个数组

```c#
public class Lesson3
{
    public int[] array = new int[5] { 1, 2, 3, 4, 5 };
}
```

- 访问数组的长度，直接使用`Length`即可

  ```lua
  -- 自定义类，需要在CustomSetting中去添加并生成
  local obj = Lesson3()
  print(obj.array.Length)
  ```

  ![[assets/image-20240301142019-ec8upqw.png]]
- 访问数组的元素，直接使用中括号，**注意！C#的数组还是从0开始的！** 

  ```lua
  print(obj.array[0])
  ```

  ![[assets/image-20240301142030-108u27f.png]]
- 查找元素位置

  ```lua
  print("查找元素位置：" .. obj.array:IndexOf(2))
  ```

  ![[assets/image-20240301142039-m3xy2ms.png]]
- 遍历数组

  **注意！C#的数组还是从0开始的！** 

  ```lua
  for i = 1, obj.array.Length - 1 do
      print("Array" .. obj.array[i])
  end
  ```

  ![[assets/image-20240301142507-iv5eoue.png]]

  toLua比xLua多了几种遍历方式

  - 迭代器遍历

    ```lua
    local iter = obj.array:GetEnumerator()
    while iter:MoveNext() do
        print("iter: " .. iter.Current)
    end
    ```

    ![[assets/image-20240301142520-9ze7dm5.png]]
  - 数组转table遍历

    注意！将数组转为table后，就要按照lua的方式遍历，索引也从1开始

    ```lua
    local t = obj.array:ToTable()
    for i = 1, [[t]] do
        print("table: " .. t[i])
    end
    ```

    ![[assets/image-20240301142627-i0g1sv6.png]]
- 创建数组

  > 在 Unity 2021 及以上版本中，我们不能在 Unity 2021 中直接用 toLua 去创建 `int` 数组  
  > ToLua 在生成 `System.Int32` 相关的代码会报错，而在不改动当前 toLua 的代码的情况下，此问题无解
  >

  ```lua
  local array2 = System.Array.CreateInstance(typeof(System.Int32), 10)
  print(array2.Length)
  print(array2[0])
  print(array2[1])
  array2[0] = 99
  print(array2[0])
  ```

  其中，`System.Int32`需要在CustomSettings.cs中添加，并生成代码 **（Unity2021生成会报错）**

## Lua调用C#List

假设我们要调用下面这个列表

```c#
public class Lesson3
{
    public List<int> list = new List<int>();
}
```

- 列表调用增删查成员方法，不要忘记用冒号！！！

  获取列表中的值正常传入索引即可

  ```lua
  obj.list:Add(1)
  obj.list:Add(10)
  obj.list:Add(15)

  print(obj.list[2])
  ```

  ![[assets/image-20240302134216-hcc3g7t.png]]
- 获取列表长度

  ```lua
  print("长度：" .. obj.list.Count)
  ```

  ![[assets/image-20240302134336-sivfjmd.png]]
- 遍历列表，索引从1开始！！！

  ```lua
  for i = 0, obj.list.Count - 1 do
      print("遍历：" .. obj.list[i])
  end
  ```

  ![[assets/image-20240302134501-z893vrf.png]]
- 创建列表

  toLua中对泛型的支持比较糟糕，想要用**什么泛型类型的对象，都需要在****`CustomSetting`****中去添加对应类型才能使用**

  例如要创建`List<string>`，就必须要到`CustomSetting`的`customTypeList`添加，再重新生成代码

  ```c#
  public static class CustomSettings
  {
  	//...
      public static BindType[] customTypeList =
      {
  		//...
          _GT(typeof(List<string>)),
  		//...
  	}
  	//...
  }
  ```

  完成上述步骤后，引用命名空间`System.Collections.Generic`，使用固定写法`List_string`来创建列表

  ```lua
  local list2 = System.Collections.Generic.List_string()
  list2:Add("123")
  print(list2[0])
  ```

  ![[assets/image-20240302135041-35dgdf3.png]]

## Lua调用C#Dictionary

假设我们要调用下面这个字典

```c#
public class Lesson3
{
    public Dictionary<int, string> dic = new Dictionary<int, string>();
}
```

- 获取字典中的值正常传入键即可

  ```lua
  obj.dic:Add(1, "123")
  obj.dic:Add(2, "234")
  obj.dic:Add(3, "345")
  print(obj.dic[1])
  ```

  ![[assets/image-20240302135344-x11akj7.png]]
- 遍历字典，toLua不能使用pairs去遍历字典，toLua中要用迭代器来进行遍历

  ```lua
  local iter = obj.dic:GetEnumerator()
  while iter:MoveNext() do
      local v = iter.Current
      print(v.Key .. "_" .. v.Value)
  end
  ```

  ![[assets/image-20240302135613-opwou21.png]]

  也可以单独遍历键或者值

  ```lua
  -- 遍历键
  local keyIter = obj.dic.Keys:GetEnumerator()
  while keyIter:MoveNext() do
      print("键：" .. keyIter.Current)
  end

  -- 遍历值
  local valueIter = obj.dic.Values:GetEnumerator()
  while valueIter:MoveNext() do
      print("值：" .. valueIter.Current)
  end
  ```

  ![[assets/image-20240302140040-mp8o00o.png]]
- 字典的创建

  toLua中对泛型的支持比较糟糕，想要用**什么泛型类型的对象，都需要在****`CustomSetting`****中去添加对应类型才能使用**

  例如要创建`List<string>`，就必须要到`CustomSetting`的`customTypeList`添加，再重新生成代码

  ```c#
  public static class CustomSettings
  {
  	//...
      public static BindType[] customTypeList =
      {
  		//...
          _GT(typeof(Dictionary<int, string>)),
          _GT(typeof(Dictionary<string, int>)),
  		//...
  	}
  	//...
  }
  ```

  完成上述步骤后，引用命名空间`System.Collections.Generic`，使用固定写法`Dictionary_int_string`来创建列表

  ```lua
  print("创建Dic")
  local dic2 = System.Collections.Generic.Dictionary_int_string()
  dic2:Add(10, "123")
  print(dic2[10])
  ```

  ![[assets/image-20240302140537-7gvquvk.png]]

  注意！toLua使用Dictionary不能直接通过字符串作为键来访问值，否则会报错  
  需要调用`TryGetValue()`这种方法

  ```lua
  local dic3 = System.Collections.Generic.Dictionary_string_int()
  dic3:Add("123", 88888)
  -- print(dic3["123"])       --会报错
  local b, v = dic:TryGetValue("123", nil)
  print(v)
  ```

  ![[assets/image-20240302140844-igbbgie.png]]


