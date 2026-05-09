---
title: UD2L5——C#存储XML文件
date: 2023-07-15T21:18:13Z
---

# UD2L5——C#存储XML文件

## 本章代码关键字

```c#
XmlDeclaration                        //用于添加版本信息
xmlDocument.CreateXmlDeclaration()    //创建版本固定信息
xmlDocument.AppendChild()             //向文档添加节点
XmlElement                            //节点类
xmlDocument.CreateElement()           //创建节点
xmlElement.SetAttribute()             //添加属性，如果第二个值填null，就是移除该属性
xmlDocument.Save()                    //保存文件
File.Exists()                         //检测文件是否存在
xmlNode.RemoveChild()                 //移除节点的子节点
xmlNode.AppendChild()                 //向节点添加子节点
```

## 决定存储在哪个文件夹下

注意！存储xml文件 在Unity中一定是使用各平台可读可写可找到的路径

1. `Resources`                                            可读 不可写 打包后找不到 x
2. `Application.streamingAssentsPath`    可读 PC端可写 找得到 x
3. `Application.dataPath`                         打包后找不到 x
4. `Application.persistentDataPath`        可读可写找得到 √

## 存储xml文件

- 关键类 `XmlDocument` 用于创建节点 存储文件
- 关键类 `XmlDeclaration` 用于添加版本信息
- 关键类 `XmlElement` 节点类

存储分为以下几步：

1. 创建XML文本对象

    ```c#
    XmlDocument xml = new XmlDocument();
    ```
2. 添加XML固定版本信息

    ```c#
    //这句代码就相当于创建了<?xml version="1.0" encoding="UTF-8"?>这句内容
    XmlDeclaration xmlDec = xml.CreateXmlDeclaration("1.0", "UTF-8", "");
    ```
3. 将XML固定版本消息要添加进入XML文本对象中

    ```c#
    xml.AppendChild(xmlDec);
    ```
4. 添加根节点

    ```c#
    XmlElement root = xml.CreateElement("root");
    xml.AppendChild(root);
    ```
5. 为根节点添加子节点

    添加属性是xmlElement.SetAttribute()，若第二个参数填null，则把第一个参数对应的属性去除掉

    ```c#
    //加了一个name子节点
    XmlElement name = xml.CreateElement("name");
    name.InnerText = "SevenL";
    root.AppendChild(name);
    //加了一个atk子节点
    XmlElement atk = xml.CreateElement("atk");
    atk.InnerText = "10";
    root.AppendChild(atk);
    //加了一个listInt子节点，同时向listInt增加了若干个子节点
    XmlElement listInt = xml.CreateElement("listInt");
    for (int i = 1; i <= 3; i++)
    {
        XmlElement childNode = xml.CreateElement("int");
        childNode.InnerText = i.ToString();
        listInt.AppendChild(childNode);
    }
    root.AppendChild(listInt);

    XmlElement itemList = xml.CreateElement("itemList");
    for (int i = 1; i <= 3; i++)
    {
        XmlElement childNode = xml.CreateElement("Item");
        //添加属性
        childNode.SetAttribute("id", i.ToString());
        childNode.SetAttribute("num", (i * 10).ToString());
        itemList.AppendChild(childNode);
    }
    root.AppendChild(itemList);
    ```
6. 保存XML文件

    ```c#
    string path = Application.persistentDataPath + "/PlayerInfo2.xml";
    xml.Save(path);
    ```

得到存储结果

```xml
<!--存储结果-->
<?xml version="1.0" encoding="UTF-8"?>
<root>
  <name>SevenL</name>
  <atk>10</atk>
  <listInt>
    <int>1</int>
    <int>2</int>
    <int>3</int>
  </listInt>
  <itemList>
    <Item id="1" num="10" />
    <Item id="2" num="20" />
    <Item id="3" num="30" />
  </itemList>
</root>
```

## 修改xml文件

1. 先判断是否存在文件
2. 加载文件，读取节点
3. 移除节点，添加节点

```c#
if (File.Exists(path))
{
    //加载后 直接添加节点 移除节点即可
    XmlDocument newXml = new XmlDocument();
    newXml.Load(path);
    //修改就是在原有基础上 去移除 或者添加
    //移除
    XmlNode node; // = newXml.SelectSingleNode("root").SelectSingleNode("atk");
    //这也是一种简便写法 通过/来区分父子关系
    node = newXml.SelectSingleNode("root/atk");
    //得到自己的父节点
    XmlNode root2 = newXml.SelectSingleNode("root");
    //移除子节点方法
    root2.RemoveChild(node);

    //添加节点
    XmlElement speed = newXml.CreateElement("moveSpeed");
    speed.InnerText = "20";
    root2.AppendChild(speed);

    //改了记得存储
    newXml.Save(path);
}
```

### 向节点移除子节点

```c#
root2.RemoveChild(node);
```

### 向节点添加子节点

```c#
root2.AppendChild(speed);
```


