---
title: UD3L5——JsonUtility和LitJson对比
date: 2023-08-11T16:35:01Z
---

# UD3L5——JsonUtility和LitJson对比

## JsonUtlity和LitJson相同点

1. 他们都是用于Json的序列化反序列化
2. Json文档编码格式必须是UTF-8
3. 都是通过静态类进行方法调用

## JsonUtlity和LitJson不同点

1. JsonUtlity 是 Unity 自带，LitJson 是第三方需要引用命名空间
2. JsonUtlity **使用时自定义类需要加特性**,LitJson不需要
3. JsonUtlity 支持私有变量(加特性),LitJson不支持
4. JsonUtlity 不支持字典,LitJson支持 **(但是键只能是字符串)**
5. JsonUtlity 不能直接将数据反序列化为数据集合(数组字典),LitJson可以
6. JsonUtlity 对自定义类不要求有无参构造，**LitJson需要**
7. JsonUtlity **存储空对象时会存储默认值而不是null**，LitJson会存null

## 如何选择两者

根据实际需求，**建议使用LitJson**  
原因：LitJson 不用加特性，支持字典，支持直接反序列化为数据集合，存储null更准确


