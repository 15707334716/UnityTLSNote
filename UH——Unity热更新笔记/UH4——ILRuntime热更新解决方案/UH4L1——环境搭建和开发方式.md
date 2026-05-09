---
title: UH4L1——环境搭建和开发方式
date: 2024-04-23T21:14:08Z
---

# UH4L1——环境搭建和开发方式

# ILRuntime环境搭建

想要正常使用 ILRuntime 的注意事项：

1. 修改 `manifest.json` 文件中的配置
2. 启用 `Allow 'unsafe' Code` 选项
3. 通过 HotFix_Project 工程生成用于热更的 dll 和 pdb 文件

ILRuntime 的基本原理就是利用 Mono.Cecil 库，去解释执行热更工程编译出来的 dll 文件中的代码

## 环境搭建具体步骤

1. 修改工程文件夹下 Packages 文件夹中的 `manifest.json` 文件，在 `dependencies` 字段前加上：

    ![[assets/image-20240423211850-1umjve6.png]]

    ```json
    "scopedRegistries": [
      {
        "name": "ILRuntime",
        "url": "https://registry.npmjs.org",
        "scopes": [
              "com.ourpalm"
        ]
      }
    ],
    ```

    保存后就会弹出该窗口

    ![[assets/image-20240423212125-dlh1x4q.png]]

    或者在 ProjectSetting 中的 Package Manager 添加对应信息

    ```
    Name: ILRuntime
    Url: https://registry.npmjs.org
    Scopes: com.ourpalm
    ```

    ![[assets/image-20240423212319-94g0287.png]]
2. 在 Unity 工具栏中的 Window 中打开 Package Manager  
    左上角的 Packages 选择My Registries选项，选择其中的 ILRuntime 并安装，安装完成后 再导入其示例工程

    ![[assets/image-20240423212350-af1ec6u.png]]

    不要忘记导入这个示例

    ![[assets/image-20240423212518-m6k5a4u.png]]
3. 这时会出现报错，因为 ILRuntime 中会用到C#中的`unsafe`关键字，  
    我们需要在工具栏的 Edit 中选择 Project Settings，在 Other Setting 中 勾选 Allow 'unsafe' Code 的选项

    ![[assets/image-20240423212614-gd1ny3i.png]]
4. 执行完上述操作后，可以在工具栏看到 ILRuntime 的选项

    ![[assets/image-20240423212636-mfo4ysw.png]]

## ILRuntime 的开发方式

上一步导入 ILRuntime 的工具后，我们可以在 工程目录下的 `Samples\ILRuntime\2.1.0\Demo` 文件夹中  
看到一个 HotFix\_Project 的文件夹，该文件夹在编辑器中无法看到，需要在文件浏览器中查看，该工程就是我们的热更工程

处于 Assets 文件夹下的文件夹，如果文件夹名字的最后一个字符为 `~`，则该文件夹不会在 Project 窗口内显示

![[assets/image-20240423212945-ea4qrch.png]]

ILRuntime 的开发方式分成了两个部分

1. 直接在 Unity 工程中进行非热更部分的开发（和以前写 C# 一样）
2. 在热更工程中开发需要热更新的部分（同样使用 C#）

导入 ILRuntime 过后我们需要在两个工程之间切换开发，两个工程之间可以相互访问调用，这就是在开发 ILRuntime 热更项目时的工作方式

## 什么是 ILRuntime 中的跨域访问

ILRuntime 中的跨域访问就是指：在原始的 Unity 工程之间 和 热更工程 之间的相互访问调用

比如：

- 在 Unity 工程中使用热更工程中声明的内容（类、委托、函数等）
- 在热更工程中使用 Unity 工程中声明的内容（类、委托、函数等）

## 执行我们的第一个ILRuntime热更程序

1. 通过文件浏览器打开 HotFix_Project 工程（如果报错，请修改工程的目标框架）

    ![[assets/image-20240423213809-7srzw3s.png]]
2. 生成成功后，可以在 Unity 工程的 StreamingAssets 文件夹中看到 HotFix_Project 的两个文件，一个是 dll 文件、一个是 pdb 文件

    ![[assets/image-20240423213928-ply0nml.png]]

    它的原理是设置了输出路径到本工程下的 Assets 文件夹下的 StreamingAssets 文件夹（在相对路径中 `..\` 相对于上级目录）

    ![[assets/image-20240423214157-q07rl2e.png]]
3. 打开示例工程 HelloWorld，运行。成功后可以在 Console 窗口看到打印信息

    ![[assets/image-20240423214450-hthzx5v.png]]

## ILRuntime的基本原理

关键点：`Mono.Cecil` 库，它是一个专门用于读取 C# 编译的 DLL 的开源第三方库，通过它我们可以获取到

1. DLL 中的类型和方法原信息
2. 读取方法体的 IL 汇编指令（何为IL：C# 编译出来的中间语言，详见：CS5L1——.NET相关知识）
3. 可以读取 PDB 调试符号表文件，用于断点调试等等
4. 可以修改 DLL 中的元信息和方法体内容并写回 DLL

ILRuntime 通过该库，在运行时通过读取解释 DLL 文件中的内容来执行我们热更的代码


