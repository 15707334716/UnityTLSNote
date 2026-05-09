---
title: UD4L7——C#类对象二进制数据加密
date: 2023-11-09T17:29:04Z
---

# UD4L7——C#类对象二进制数据加密

## 何时加密？何时解密？

当我们将类对象转换为2进制数据时进行加密  
当我们将2进制数据转换为类对象时进行解密

这样如果第三方获取到我们的2进制数据，当他们不知道加密规则和解密秘钥时就无法获取正确的数据  
起到保证数据安全的作用

## 加密是否是100%安全？

一定记住加密只是提高破解门槛，没有100%保密的数据，通过各种尝试始终是可以破解加密规则的，只是时间问题  
加密只能起到提升一定的安全性

## 常用加密算法

- MD5算法
- SHA1算法
- HMAC算法
- AES/DES/3DES算法
- 等等等

有很多的别人写好的第三发加密算法库，可以直接获取用于在程序中对数据进行加密  
这里我们不深究，感兴趣的同学可以自己去了解

## 用简单的异或加密感受加密的作用

```c#
Person p = new Person();
byte key = 199;             //密钥
//序列化存储
using (MemoryStream memoryStream = new MemoryStream())
{
    BinaryFormatter binaryFormatter = new BinaryFormatter();
    binaryFormatter.Serialize(memoryStream, p);
    byte[] bytes = memoryStream.GetBuffer();
    //异或加密
    for (int i = 0; i < bytes.Length; i++)
    {
        bytes[i] ^= key;
    }
    File.WriteAllBytes(Application.dataPath + "/Lesson7.person", bytes);
}

//反序列化读取
byte[] dataBytes = File.ReadAllBytes(Application.dataPath + "/Lesson7.person");
//异或解密
for (int i = 0; i < dataBytes.Length; i++)
{
    dataBytes[i] ^= key;
}
using (MemoryStream memoryStream = new MemoryStream(dataBytes))
{
    BinaryFormatter binaryFormatter = new BinaryFormatter();
    Person p2 = binaryFormatter.Deserialize(memoryStream) as Person;
    memoryStream.Close();
}
```
