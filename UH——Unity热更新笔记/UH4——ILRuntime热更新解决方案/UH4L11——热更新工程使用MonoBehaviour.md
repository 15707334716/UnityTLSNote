---
title: UH4L11——热更新工程使用MonoBehaviour
date: 2024-04-27T15:53:19Z
---

# UH4L11——热更新工程使用MonoBehaviour

# 热更新工程使用MonoBehaviour

ILRuntime中虽然支持跨域继承`MonoBehaviour`，但是作者并不建议大家这样做  
我们可以通过类似Lua热更中那样，在主工程中实现用于派发生命周期函数的的公共脚本  
通过委托或事件达到生命周期函数的调用

## ILRuntime不推荐直接使用MonoBehaviour

ILRuntime中支持在热更工程中跨域继承`MonoBehaviour`

1. 注册跨域继承适配器
2. 对泛型方法`AddComponent`进行重定向（较为复杂）

但是，ILRuntime并不推荐通过跨域继承直接使用`MonoBehaviour`  
推荐大家类似Lua中一样使用`MonoBehaviour`  
在主工程中通过委托或事件的形式派发生命周期函数 到 热更中

主要原因：  
`MonoBehaviour`是一个很特殊的类，很多底层逻辑是在C++中处理的  
比如其中`public`字段的序列化，在Inspector窗口中显示的功能，  
如果在热更工程中去写，底层C++逻辑无法获取到热更工程中C#相关的信息

## 派发生命周期函数的形式使用MonoBehaviour

在主工程中实现一个脚本，该脚本的主要目的就是派发`MonoBehaviour`的声明周期函数供热更工程中使用

```c#
using System;
using UnityEngine;

public class ILRuntimeMono : MonoBehaviour
{
    public event Action awakeEvent;
    public event Action startEvent;
    public event Action updateEvent;

    void Awake()
    {
        awakeEvent?.Invoke();
    }

    void Start()
    {
        startEvent?.Invoke();
    }

    void Update()
    {
        updateEvent?.Invoke();
    }
}
```

热更新工程内：

```c#
public class ILRuntimeMain
{
    public static void Main()
    {
        GameObject obj = new GameObject();
        ILRuntimeMono mono = obj.AddComponent<ILRuntimeMono>();
        mono.awakeEvent += () =>
        {
            Debug.Log("Awake");
        };
        mono.startEvent += () =>
        {
            Debug.Log("Start");
        };
        mono.updateEvent += () =>
        {
            Debug.Log("Update");
        };
    }
}
```

值得一提的是，`Awake`是一个相对特殊的生命周期函数，它类似于构造函数，在脚本添加的时候就会自动执行  
因此在挂载了脚本后，再向脚本对象添加`Awake`要执行的委托，然后执行是做不到的

输出：![[assets/image-20240427162820-ho8grbh.png]]

如果想要模拟`Awake`的效果，在挂载了脚本以后直接执行初始化逻辑即可，不需要额外声明事件并添加

```c#
public static void Main()
{
    GameObject obj = new GameObject();
    ILRuntimeMono mono = obj.AddComponent<ILRuntimeMono>();
    Debug.Log("Awake");
    //mono.awakeEvent += () =>
    //{
    //    Debug.Log("Awake");
    //};
    mono.startEvent += () =>
    {
        Debug.Log("Start");
    };
    mono.updateEvent += () =>
    {
        Debug.Log("Update");
    };
}
```

输出：![[assets/image-20240427163449-tf5fd8s.png]]
