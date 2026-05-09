---
title: UD4L6——C#类对象的反序列化
date: 2023-11-09T17:13:23Z
---

# UD4L6——C#类对象的反序列化

## 本章代码关键字

```c#
binaryFormatter.Deserialize()        //二进制反序列化方法，传入流，返回object对象
```

# 二进制反序列化方法

主要类：  
`BinaryFormatter` 2进制格式化类  
主要方法：  
`Deserizlize()`

参数：流，可以是文件流或是内存流（这个流存在字节数组）  
返回值：反序列化出的`object`对象

## 反序列化文件中数据

主要类：  
`FileStream`文件流类  
`BinaryFormatter` 2进制格式化类  
主要方法：  
`Deserizlize()`  

通过文件流打开指定的2进制数据文件

```c#
//通过文件流打开指定的二进制数据文件
using (FileStream fileStream = File.Open(Application.dataPath + "/Lesson5_2.person",
                                         FileMode.Open,
                                         FileAccess.Read)) 
{
    BinaryFormatter binaryFormatter = new BinaryFormatter();
    //传入流，将流内的字节数组反序列化为原来的类
    Person p = binaryFormatter.Deserialize(fileStream) as Person;
    fileStream.Close();
}
```

## 反序列化网络传输过来的2进制数据

主要类：  
`FileStream`文件流类  
`BinaryFormatter` 2进制格式化类  
主要方法：  
`Deserizlize()`

目前没有网络传输 我们还是直接从文件中获取

```c#
//申明内存流对象，一开始就把字节数组传输进去
using (MemoryStream memoryStream = new MemoryStream(bytes))
{
    BinaryFormatter binaryFormatter = new BinaryFormatter();
    //传入流，将流内的字节数组反序列化为原来的类
    Person p = binaryFormatter.Deserialize(memoryStream) as Person;
    memoryStream.Close();
}
```
