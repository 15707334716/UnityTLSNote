---
title: UG1SL1——编辑器模式下执行脚本
date: 2024-02-08T23:04:06Z
---

# UG1SL1——编辑器模式下执行脚本

## 本章代码关键字

```c#
[ExecuteAlways]		//该特性会使脚本即使是编辑模式下（即使没有运行场景）也能执行
```

## 始终执行特性

`[ExecuteAlways]`这个特性可以让当前脚本即使是编辑模式下（即使没有运行场景）也能执行

```c#
[ExecuteAlways]		//这个特性可以让当前脚本即使是编辑模式下（即使没有运行场景）也能执行
public class Lesson_ExecuteAlways : MonoBehaviour
{

    private void OnGUI()
    {
        print("OnGUI");
    }
}
```
