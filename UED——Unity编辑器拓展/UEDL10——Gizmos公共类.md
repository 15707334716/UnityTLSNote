---
title: UEDL10——Gizmos公共类
date: 2024-04-06T00:12:23Z
---

# UEDL10——Gizmos公共类

## 本章代码关键字

# Gizmos类

`Gizmos` 和 `Handles` 一样，是用来让我们拓展Scene窗口的  
而 `Gizmos` 相对 `Handles` 来说，**它主要专注于绘制辅助线、图标、形状等**  
而 `Handles` **主要用来绘制编辑器控制手柄**等

关于`Gizmos`类更多具体消息：

- [Gizmos - Unity 脚本 API](https://docs.unity.cn/cn/2022.3/ScriptReference/Gizmos.html)（中文文档，翻译缺失较多）
- [Unity - Scripting API: Gizmos (unity3d.com)](https://docs.unity3d.com/ScriptReference/Gizmos.html)（英文文档）

## Gizmos响应函数

在继承 `MonoBehaviour` 的脚本中实现以下函数，便可以在其中使用Gizmos来进行图形图像的绘制（因此，脚本不能放到Editor文件夹内）

1. `OnDrawGizmos()`：在每帧调用，绘制的内容随时可以在Scene窗口中看见
2. `OnDrawGizmosSelected()`：仅当脚本依附的`GameObject`被选中时才会每帧调用绘制相关内容

```c#
public class Lesson33 : MonoBehaviour
{
    private void OnDrawGizmos()
    {
        //这里的逻辑会随时执行，绘制的内容随时可以在Scene窗口中看见
    }

    private void OnDrawGizmosSelected()
    {
        //仅当脚本依附的GameObject被选中时才会每帧调用绘制相关内容
    }
}
```

它们的执行类似生命周期函数，Unity会帮助我们自动执行

## Gizmos类的具体使用

- 颜色、立方体、视锥
- 贴图、图标
- 线段、网格、射线
- 球体、网格线


