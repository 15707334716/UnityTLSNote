---
title: UD2L4——C#读取XML文件
date: 2023-07-15T18:59:55Z
---

# UD2L4——C#读取XML文件

## 本章代码关键字

```c#
XmlDocument                                    //xml文档类，可以装载xml文件
xmlDocument.LoadXml()                          //直接传入xml字符串内容来加载xml文件
xmlDocument.Load()                             //通过xml文件的路径去进行加载
XmlNode                                        //xml单个节点信息类
XmlNodeList                                    //xml节点信息列表类
xmlDocument.SelectSingleNode()                 //获取xml文档里的单个节点
xmlNode.SelectSingleNode()                     //获取节点的子节点
xmlNode.InnerText                              //获取元素节点包裹的内容
xmlNode.Attributes[].Value                     //获取元素节点的属性
nodeItem.Attributes.GetNamedItem().Value       //另一种获取元素节点的属性
xmlNode.SelectNodes()                          //获取节点下的重名的多个节点，返回一个XmlNodeList类变量
```

## C#读取XML的方法有几种

1. `XmlDocument`：把数据加载到内存中，方便读取
2. `XmlTextReader`：以流形式加载，内存占用更少，但是是单向只读，使用不是特别方便，除非有特殊需求，否则不会使用
3. `Linq`：待讲到 Linq 再讲

使用 `XmlDocument` 类读取是较方便最容易理解和操作的方法

## 读取xml文件信息

通过 `XmlDocument` 读取xml文件 有两个API：

`XmlDocument xml = new XmlDocument();`

- 读取文本方式1：`xml.LoadXml(传入xml文本字符串)`
- 读取文本方式2：`xml.Load(传入路径)`

### 直接根据xml字符串内容来加载xml文件

存放在Resources文件夹下的xml文件加载处理，然后翻译字符串为xml对象

```c#
//存放在Resources文件夹下的xml文件加载处理
TextAsset asset = Resources.Load<TextAsset>("TestXml");
print(asset.text);
//通过这个方法 就能够翻译字符串为xml对象
xml.LoadXml(asset.text);
```

### 通过xml文件的路径去进行加载

```c#
xml.Load(Application.streamingAssetsPath + "/TestXml.xml");
```

## 读取元素和属性信息

- 节点信息类 `XmlNode` 单个节点信息类
- 节点列表信息 `XmlNodeList` 多个节点信息类
- 获取单个节点：`XmlNode node = xml.SelectSingleNode(节点名)`
- 获取多个节点：`XmlNodeList nodeList = xml.SelectNodes(节点名)`
- 获取节点元素内容：`node.InnerText`
- 获取节点元素属性：

  1. `item.Attributes["属性名"].Value`
  2. `item.Attributes.GetNamedItem("属性名").Value`

### 读取单个节点

获取xml中的根节点

```c#
XmlNode node = xml.SelectSingleNode("Root");
```

#### 获取子节点

再通过根节点 去获取下面的子节点

```c#
XmlNode nodeName = root.SelectSingleNode("name");
```

可以用一种简便写法 通过/来区分父子关系

```c#
node = newXml.SelectSingleNode("root/atk");
```

#### 获取节点包裹的元素信息

如果想要获取节点包裹的元素信息 直接.InnerText

```c#
print(nodeName.InnerText);
```

### 读取属性

```c#
//读取属性
XmlNode nodeItem = root.SelectSingleNode("Item");
//第一种方式 直接 中括号获取信息
print(nodeItem.Attributes["id"].Value);
print(nodeItem.Attributes["num"].Value);
//第二种方式
print(nodeItem.Attributes.GetNamedItem("id").Value);
print(nodeItem.Attributes.GetNamedItem("num").Value);
```

### 读取多个重名节点

当有重名的元素节点时，只用单个节点信息读取只能读到第一个  
下面的语句可以获取一个节点下的同名节点的方法

```c#
XmlNodeList friendList = root.SelectNodes("Friend");
```

遍历方式1：迭代器

```c#
foreach (XmlNode friendNode in friendList)
{
    print(friendNode.SelectSingleNode("name").InnerText);
    print(friendNode.SelectSingleNode("age").InnerText);
}
```

遍历方式2：for循环

```c#
for (int i = 0; i < friendList.Count; i++)
{
    print(friendList[i].SelectSingleNode("name").InnerText);
    print(friendList[i].SelectSingleNode("age").InnerText);
}
```


