---
title: UEDL15——CompilationPipeline公共类
date: 2024-04-07T21:15:44Z
---

# UEDL15——CompilationPipeline公共类

## 本章代码关键字

```c#
CompilationPipeline									//用于处理代码编译相关的操作和事件的公共类
CompilationPipeline.assemblyCompilationFinished		//当一个程序集编译结束会主动调用该回调函数
CompilationPipeline.compilationFinished				//当所有程序集编译结束会主动调用该回调函数
```

# CompilationPipeline公共类

它是 Unity 编辑器中的一个公共类，用于处理代码编译相关的操作和事件的  
对于我们来说，我们**最常用的是利用它得知代码是否编译结束**，比如**动态生成脚本时，我们需要在编译结束后才能使用新的脚本**

关于 `CompilationPipeline` 的更多内容：

- [Compilation.CompilationPipeline - Unity 脚本 API](https://docs.unity.cn/cn/2022.3/ScriptReference/Compilation.CompilationPipeline.html)（中文文档，部分翻译缺失）
- [Unity - Scripting API: CompilationPipeline (unity3d.com)](https://docs.unity3d.com/ScriptReference/Compilation.CompilationPipeline.html)（英文文档）

## 常用API

1. `CompilationPipeline.assemblyCompilationFinished`  

    命名空间：`UnityEditor.Compilation;`  
    主要作用：当一个程序集编译结束会主动调用该回调函数

    传入的两个参数分别是：

    - `string arg1`：编译完成的程序集名
    - `CompilerMessage[] arg2`：编译完成后产生的编译消息数组，包括编译警告和错误信息

    ```c#
    private void OnEnable()
    {
        CompilationPipeline.assemblyCompilationFinished += CompilationPipeline_assemblyCompilationFinished;
    }

    private void OnDestroy()
    {
        CompilationPipeline.assemblyCompilationFinished -= CompilationPipeline_assemblyCompilationFinished;
    }

    private void CompilationPipeline_assemblyCompilationFinished(string arg1, CompilerMessage[] arg2) 
    {
        Debug.Log($"程序集名：{arg1}");
        for (int i = 0; i < arg2.Length; i++)
        {
            Debug.Log(arg2[i]);
        }
    }
    ```

    当编译结束时，输出内容：![[assets/image-20240407230109-lsjjte7.png]]
2. `CompilationPipeline.compilationFinished`  

    命名空间：`UnityEditor.Compilation;`  
    主要作用：当所有程序集编译结束会主动调用该回调函数

    参数：

    - `object obj`：`ActiveBuildStatus` 活动生成状态对象

    ```c#
    private void OnEnable()
    {
        CompilationPipeline.compilationFinished += CompilationPipeline_compilationFinished;
    }

    private void OnDestroy()
    {
        CompilationPipeline.compilationFinished -= CompilationPipeline_compilationFinished;
    }

    private void CompilationPipeline_compilationFinished(object obj)
    {
        Debug.Log("所有程序集编译结束" + obj.ToString());
    }
    ```

    当编译结束时，输出内容：![[assets/image-20240407230537-la01ksj.png]]


