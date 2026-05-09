---
title: UM——Unity移动平台相关
date: 2024-03-21T15:24:28Z
tags:
  - Unity
  - 移动平台
  - Android
aliases:
  - UM
  - Unity移动开发
---

# UM——Unity移动平台相关

> Unity 移动平台开发专题，系列代号 **UM**，前置知识：C#、Unity 前三部曲、UI 四部曲、数据持久化。

覆盖 Android 打包与调试、Java 语法基础、Unity 与 Android 交互、第三方 SDK 接入等移动开发必备技能。

---

## 一、Android 开发基础

- [[UM1——Android开发基础/UM1L1——新版Unity打包安卓应用程序|新版 Unity 打包安卓应用]] — 新版 Unity Hub 环境下的 Android 打包流程
- [[UM1——Android开发基础/UM1L2——旧版Unity打包安卓应用程序|旧版 Unity 打包安卓应用]] — 旧版 Unity 环境的 Android 打包方式
- [[UM1——Android开发基础/UM1L3——Build Settings 打包安卓应用程序相关设置|Build Settings 打包设置]] — `Build Settings` 面板中各选项的含义
- [[UM1——Android开发基础/UM1L4——Player Settings 打包安卓应用程序相关设置|Player Settings 打包设置]] — `Player Settings` 中 Android 平台配置详解
- [[UM1——Android开发基础/UM1L5——Android Studio打包安卓应用|Android Studio 打包应用]] — 使用 Android Studio 导出 APK/AAB 包
- [[UM1——Android开发基础/UM1L6——Unity内调试安卓应用程序|Unity 内调试安卓应用]] — 通过 Unity 编辑器连接真机进行调试
- [[UM1——Android开发基础/UM1L7——Unity Remote|Unity Remote]] — 使用 Unity Remote 工具实时预览移动端效果
- [[UM1——Android开发基础/UM1L8——Android Logcat|Android Logcat]] — 使用 Logcat 查看 Android 设备运行日志
- [[UM1——Android开发基础/UM1L9——Android Studio内调试安卓程序|Android Studio 内调试]] — 在 Android Studio 中调试 Unity 导出的工程

## 二、Java 语法入门

- [[UM2——Java/UM2L1——IDEA的语言设置、字体设置以及Java注释|IDEA 环境配置与 Java 注释]] — IDEA 语言字体设置及 Java 注释规范
- [[UM2——Java/UM2L2——变量与常量|变量与常量]] — Java 基本数据类型、变量声明与 `final` 常量
- [[UM2——Java/UM2L3——运算符|运算符]] — 算术、关系、逻辑、位运算符及优先级
- [[UM2——Java/UM2L4——条件分支语句|条件分支语句]] — `if-else`、`switch-case` 条件判断
- [[UM2——Java/UM2L5——循环语句|循环语句]] — `for`、`while`、`do-while` 三种循环
- [[UM2——Java/UM2L6——数组和Arrays类|数组和 Arrays 类]] — 数组声明遍历及 `Arrays` 工具类常用方法
- [[UM2——Java/UM2L7——函数|函数]] — 方法定义、重载、可变参数
- [[UM2——Java/UM2L8——面向对象|面向对象]] — 类与对象、封装、继承、多态
- [[UM2——Java/UM2L9——包|包]] — `package` 与 `import` 的组织与使用
- [[UM2——Java/UM2L10——内部类|内部类]] — 成员内部类、局部内部类、匿名内部类
- [[UM2——Java/UM2L11——String|String]] — 字符串的不可变性、常用方法与池化机制
- [[UM2——Java/UM2L12——StringBuilder|StringBuilder]] — 可变字符串的高效拼接与操作
- [[UM2——Java/UM2L13——Java泛型|Java 泛型]] — 泛型类、泛型方法、通配符与类型擦除
- [[UM2——Java/UM2L14——集合类|集合类]] — `List`、`Set`、`Map` 等常用集合框架
- [[UM2——Java/UM2L15——异常处理|异常处理]] — `try-catch-finally`、`throw`、自定义异常
- [[UM2——Java/UM2L16——lambda表达式|Lambda 表达式]] — 函数式接口与 Lambda 语法简化代码
- [[UM2——Java/UM2L17——方法的引用和Function接口|方法引用和 Function 接口]] — `::` 方法引用与 `Function` 函数式接口
- [[UM2——Java/UM2L18——常用类库|常用类库]] — `Math`、`System`、`Date` 等 JDK 常用类

## 三、Unity 和 Android 交互

- [[UM3——Unity 和 Android 交互/UM3L1——交互项目创建|交互项目创建]] — 创建 Unity 与 Android 交互的基础工程
- [[UM3——Unity 和 Android 交互/UM3L2——Unity中调用Android内容|Unity 调用 Android 内容]] — `AndroidJavaObject` 调用 Java 方法
- [[UM3——Unity 和 Android 交互/UM3L3——Android中调用Unity内容|Android 调用 Unity 内容]] — `UnityPlayer.UnitySendMessage` 回调 Unity
- [[UM3——Unity 和 Android 交互/UM3L4——Android开发必备原理|Android 开发必备原理]] — Activity、Intent、生命周期等核心概念
- [[UM3——Unity 和 Android 交互/UM3L5——Unity中嵌入Android内容|Unity 中嵌入 Android 内容]] — Unity 界面上叠加 Android 原生 UI
- [[UM3——Unity 和 Android 交互/UM3L6——Android中嵌入Unity内容|Android 中嵌入 Unity 内容]] — Android 原生页面中嵌入 Unity 渲染窗口

## 四、Android SDK 接入（以百度定位 SDK 为例）

- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L1——交互项目创建|SDK 接入项目创建]] — 创建 SDK 接入的基础工程
- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L2——接入所有第三方SDK的套路|接入第三方 SDK 通用套路]] — 接入任意第三方 SDK 的通用流程
- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L3——获取SDK完成准备工作|获取 SDK 并完成准备]] — 下载 SDK 并配置应用密钥等前置工作
- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L4——配置修改、权限修改|配置修改与权限修改]] — 修改 `AndroidManifest.xml` 及 Gradle 配置
- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L5——Unity 调用对应 API|Unity 调用 SDK API]] — 将 SDK 功能封装为 Unity 可调用的接口
- [[UM4——Android SDK 接入（以百度定位SDK为例）/UM4L6——打包测试|打包测试]] — 接入完成后打包到真机验证 SDK 功能
