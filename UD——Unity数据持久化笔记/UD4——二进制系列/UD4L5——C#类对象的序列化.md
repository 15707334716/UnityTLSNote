---
title: UD4L5——C#类对象的序列化
date: 2023-11-09T16:37:36Z
---

# UD4L5——C#类对象的序列化

## 本章代码关键字

```c#
BinaryFormatter                 //二进制序列化类
binaryFormatter.Serialize()     //将对象序列化为二进制字节数组，并传入到流内
MemoryStream                    //内存流
memoryStream.GetBuffer()        //获取内存流的缓存
memoryStream.ToArray()			//使用字节数组获取内存流内数据
```

## 申明类对象

注意：如果要使用C#自带的序列化2进制方法，申明类时需要添加`[System.Serializable]`特性  
**注意，如果类里有另外一个类或者结构体的成员，这些类或者结构体也必须要加上**`[System.Serializable]`**特性！！！** 

```c#
[System.Serializable]
public class Person
{
    public int age = 1;
    public string name = "唐老狮";
    public int[] ints = new int[] { 1, 2, 3, 4 };
    public List<int> list = new List<int>() { 1, 2, 3, 4, 5 };
    public Dictionary<int, string> dic = new Dictionary<int, string>() { { 1, "123" }, { 2, "1223" }, { 3, "435345" } };
    public StructTest st = new StructTest(2, "123");
    public ClassTest ct = new ClassTest();
}
//如果某个需要序列化的类里包括了这个结构体类型的成员，则该结构体也需要添加该特效
[System.Serializable]
public struct StructTest
{
    public int i;
    public string s;

    public StructTest(int i, string s)
    {
        this.i = i;
        this.s = s;
    }
}
//如果某个需要序列化的类里包括了这个类的类型的成员，则该类也需要添加该特效
[System.Serializable]
public class ClassTest
{
    public int i = 1;
}
```

## 将对象进行2进制序列化

C#提供的类对象2进制序列化主要类是`BinaryFormatter`  
通过其中的序列化方法即可进行序列化生成字节数组

> ### 警告！
>
> [BinaryFormatter](https://learn.microsoft.com/zh-cn/dotnet/api/system.runtime.serialization.formatters.binary.binaryformatter) 类型会带来风险，不建议将其用于数据处理。
>
> 即使应用程序认为自己正在处理的数据是可信的，也应尽快停止使用 `BinaryFormatter`。 `BinaryFormatter` 不安全，无法确保安全。
>
> 最新的.NET版本已将 `BinaryFormatter` 标为过时的（.NET 9 已经默认废弃其实现，直接调用会抛出错误），不过当前版本Unity并没有将其标注为过时
>
> 详见：[使用 BinaryFormatter 和相关类型时的反序列化风险 - .NET | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/standard/serialization/binaryformatter-security-guide)
>
> 这里为了学习仍然使用 `BinaryFormatter`，学习序列化及反序列化的思路，但实际开发不建议使用

- 方法一：使用内存流得到2进制字节数组  
  主要用于**得到字节数组，可以用于网络传输**  
  新知识点

  1. ### 内存流对象

      类名：`MemoryStream`  
      命名空间：`System.IO`
  2. ### 2进制格式化对象

      类名：`BinaryFormatter`  
      命名空间：`System.Runtime.Serialization.Formatters.Binary`  
      主要方法：序列化方法 `Serialize()`

  ```c#
  Person p = new Person();
  using (MemoryStream memoryStream = new MemoryStream())
  {
      //实例化一个二进制序列化对象，并使用其序列化方法，传入内存流对象，和要序列化的对象
      BinaryFormatter binaryFormatter = new BinaryFormatter();
      binaryFormatter.Serialize(memoryStream, p);
      //从内存流对象获取缓冲，得到字节数组
      byte[] bytes = memoryStream.GetBuffer();
      //存储字节
      File.WriteAllBytes(Application.dataPath + "/Lesson5.person", bytes);
      //关闭内存流
      memoryStream.Close();
  }
  ```
- 方法二：使用文件流进行存储  
  主要用于**存储到文件中**

  ```c#
  Person p = new Person();
  using (FileStream fileStream = new FileStream(Application.dataPath + "/Lesson5_2.person",
                                                FileMode.OpenOrCreate,
                                                FileAccess.Write))
  {
      //实例化一个二进制序列化对象，并使用其序列化方法，传入文件流对象，和要序列化的对象，直接写入到文件流内
      BinaryFormatter binaryFormatter = new BinaryFormatter();
      binaryFormatter.Serialize(fileStream, p);
      //将字节写入到文件里，并关闭文件流
      fileStream.Flush();
      fileStream.Close();
  }
  ```

## 补充：从内存流内获取字节数组

内存流内若有数据，则可以从内存流内通过字节数组的形式获取数据

```c#
byte[] bytes = memoryStream.ToArray();
```
