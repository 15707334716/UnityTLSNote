---
title: UH——Unity热更新笔记
date: 2023-11-21T21:23:38Z
tags:
  - Unity
  - 热更新
aliases:
  - UH
  - Unity热更新
---

# UH——Unity热更新笔记

> Unity 热更新专题笔记，系列代号 **UH**，前置知识：C#、Unity 基础、数据持久化。

涵盖 AssetBundle 资源打包、Lua（xLua / toLua）、ILRuntime、HybridCLR 等主流热更新方案，从资源打包到代码热更的完整链路。

---

## 一、AssetBundle 热更新基础

- [[UH1——AssetBundle/UH1L1——AB包资源打包|AB包资源打包]] — 使用 Unity 编辑器 API 打包 AssetBundle 资源
- [[UH1——AssetBundle/UH1L2——AB包资源加载|AB包资源加载]] — `AssetBundle.LoadFromFile` 等 API 加载 AB 包资源
- [[UH1——AssetBundle/UH1L3——AB包依赖|AB包依赖]] — AB 包之间的依赖关系及依赖加载策略
- [[UH1——AssetBundle/UH1L4——AB包资源管理器|AB包资源管理器]] — 封装统一的 AB 包加载与卸载管理器

## 二、Lua 热更新方案

### 2.1 Lua 基础语法

- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L1——基本语法|Lua 基本语法]] — Lua 程序结构、注释、关键字等基础
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L2——变量|Lua 变量]] — 全局变量、局部变量及 `nil` 类型
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L3——字符串操作|Lua 字符串操作]] — 字符串拼接、格式化与常用处理函数
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L4——运算符|Lua 运算符]] — 算术、关系、逻辑和特殊运算符
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L5——条件分支语句|Lua 条件分支]] — `if-then-elseif-else` 条件判断语句
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L6——循环语句|Lua 循环语句]] — `while`、`repeat-until`、`for` 三种循环
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L7——函数|Lua 函数]] — 函数定义、多返回值、可变参数
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L8——表|Lua 表]] — `table` 的核心概念与数组/字典用法
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L9——多Lua脚本执行|多 Lua 脚本执行]] — `require`、`dofile` 加载执行多个脚本
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L9——特殊用法|Lua 特殊用法]] — 多变量赋值、`and-or` 模拟三目运算符等
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L10——协同程序|Lua 协同程序]] — `coroutine` 创建、挂起与恢复
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L11——元表|Lua 元表]] — `__index`、`__newindex` 等元方法
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L12——Lua的面向对象|Lua 面向对象]] — 用表与元表模拟类、继承与多态
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L13——垃圾回收|Lua 垃圾回收]] — 自动内存管理及 `collectgarbage` 函数
- [[UH2——Lua热更新解决方案/UH2S1——Lua/UH2S1L13——自带库|Lua 自带库]] — 数学、字符串、表、操作系统等标准库

### 2.2 xLua 热更新方案

- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L1——xLua框架导入和AB包相关准备|xLua 框架导入]] — 导入 xLua 插件并配置 AB 包环境
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L2——Lua解析器|Lua 解析器]] — 创建 `LuaEnv` 并执行 Lua 代码
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L3——Lua文件加载重定向|Lua 文件加载重定向]] — CustomLoader 自定义 Lua 文件加载路径
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L4——Lua解析器管理器|Lua 解析器管理器]] — 封装全局统一的 `LuaMgr` 管理器
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L5——全局变量获取|C# 获取 Lua 全局变量]] — `LuaEnv.Global.Get<T>()` 获取变量
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L6——全局函数获取|C# 获取 Lua 全局函数]] — 通过委托映射调用 Lua 函数
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L7——表映射到List和Dictionary|Lua 表映射到 List/Dictionary]] — Lua table 自动映射到 C# 集合
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L8——表映射到类|Lua 表映射到类]] — Lua table 映射到普通 C# 类对象
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L9——表映射到接口|Lua 表映射到接口]] — Lua table 映射到 C# 接口类型
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L10——表映射到LuaTable|表映射到 LuaTable]] — 使用 `LuaTable` 类型接收复杂表结构
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L11——Lua调用C#类|Lua 调用 C# 类]] — Lua 侧实例化并访问 C# 对象
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L12——Lua调用枚举|Lua 调用 C# 枚举]] — Lua 中访问和使用 C# 枚举类型
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L13——Lua调用数组、List和Dictionary|Lua 调用 C# 数组/List/Dictionary]] — Lua 操作 C# 集合类型
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L14——Lua调用拓展方法|Lua 调用 C# 拓展方法]] — Lua 侧调用 C# 类的扩展方法
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L15——Lua调用带out和ref的函数|Lua 调用带 out/ref 的函数]] — Lua 调用含 `out` 和 `ref` 参数的 C# 方法
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L16——Lua调用重载函数|Lua 调用 C# 重载函数]] — Lua 中区分调用同名重载方法
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L17——Lua调用委托和事件|Lua 调用 C# 委托和事件]] — Lua 侧操作 C# 委托与事件
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L18——特殊问题|跨语言特殊问题]] — xLua 交互中的常见坑与解决方案
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L19——Lua调用协程|Lua 调用 C# 协程]] — Lua 侧启动和管理 Unity 协程
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L20——Lua调用泛型函数|Lua 调用 C# 泛型函数]] — Lua 中指定类型参数调用泛型方法
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L21——第一个热补丁|第一个热补丁]] — 用 `Hotfix` 标签替换 C# 方法为 Lua 实现
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L22——多函数替换和构造函数与析构函数替换|多函数/构造/析构函数替换]] — 批量热补丁与特殊函数替换
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L23——协程函数替换|协程函数替换]] — 热补丁替换协程函数的实现方式
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L24——索引器和属性替换|索引器和属性替换]] — 热补丁替换 `this[]` 索引器与属性
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L25——事件加减替换|事件加减替换]] — 热补丁替换事件 `+=` `-=` 操作
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2L26——泛型类替换|泛型类替换]] — 热补丁替换泛型类的成员方法
- [[UH2——Lua热更新解决方案/UH2S2——xLua/UH2S2SL1——VSCode编写Unity代码相关|VSCode 编写 Unity Lua 代码]] — 配置 VSCode 作为 Lua + Unity 编辑器

### 2.3 toLua 热更新方案

- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L1——toLua框架导入和AB包相关准备|toLua 框架导入]] — 导入 toLua 插件并配置 AB 包环境
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L2——toLua解析器|toLua 解析器]] — 创建 `LuaState` 并执行 Lua 代码
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L3——toLua解析器自定义解析方式|toLua 自定义解析方式]] — 自定义 Lua 文件加载路径
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L4——toLua解析器管理器|toLua 解析器管理器]] — 封装全局统一的 `LuaManager` 管理器
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L5——全局变量获取|C# 获取 Lua 全局变量]] — 通过 `LuaState` 获取 Lua 全局变量
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L6——全局函数获取|C# 获取 Lua 全局函数]] — 通过 `LuaFunction` 调用 Lua 函数
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L7——访问Lua中table表现List和Dictionary|Lua 表映射为 List/Dictionary]] — Lua table 映射到 C# 集合
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L8——访问Lua中table|访问 Lua 中的 table]] — C# 读取和操作 Lua table 数据
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L9——使用toLua提供的协程|toLua 协程]] — 使用 toLua 提供的协程操作 API
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L10——Lua调用C#类|Lua 调用 C# 类]] — Lua 侧实例化并操作 C# 对象
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L11——Lua调用数组、List和Dictionary|Lua 调用 C# 数组/List/Dictionary]] — Lua 操作 C# 集合类型
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L12——Lua调用枚举|Lua 调用 C# 枚举]] — Lua 中访问和使用 C# 枚举
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L13——Lua调用函数（拓展方法）|Lua 调用 C# 拓展方法]] — Lua 侧调用扩展方法
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L14——Lua调用函数（ref和out）|Lua 调用 ref/out 函数]] — Lua 调用含 `ref` 和 `out` 参数的 C# 方法
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L15——Lua调用函数（重载）|Lua 调用 C# 重载函数]] — Lua 中区分调用同名重载方法
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L16——Lua调用委托和事件|Lua 调用 C# 委托和事件]] — Lua 操作 C# 事件与委托
- [[UH2——Lua热更新解决方案/UH2S3——toLua/UH2S3L17——Lua调用协程|Lua 调用 C# 协程]] — Lua 侧启动 Unity 协程

## 三、AB 包上传与下载

- [[UH3——AB包的上传与下载/UH3L1——准备AB包资源|准备 AB 包资源]] — 确定需要打包上传的 AB 包资源列表
- [[UH3——AB包的上传与下载/UH3L2——获取AB包文件的MD5码|获取 AB 包 MD5 码]] — 计算 AB 包文件的 MD5 用于版本对比
- [[UH3——AB包的上传与下载/UH3L3——生成AB包资源对比文件|生成 AB 包资源对比文件]] — 生成记录 MD5 的版本对比清单
- [[UH3——AB包的上传与下载/UH3L4——上传AB包和信息文件|上传 AB 包和信息文件]] — 将 AB 包及对比文件上传到服务器
- [[UH3——AB包的上传与下载/UH3L5——创建AB包下载管理器脚本|创建 AB 包下载管理器]] — 编写客户端 AB 包下载管理脚本
- [[UH3——AB包的上传与下载/UH3L6——下载资源对比文件|下载资源对比文件]] — 客户端拉取服务器上的版本对比清单
- [[UH3——AB包的上传与下载/UH3L7——下载AB包|下载 AB 包]] — 对比 MD5 码，增量下载更新的 AB 包
- [[UH3——AB包的上传与下载/UH3L8——编辑器功能—设置默认资源|编辑器功能——设置默认资源]] — 在编辑器中标记默认资源列表
- [[UH3——AB包的上传与下载/UH3L9——游戏功能—默认资源转存问题|游戏功能——默认资源转存问题]] — 首次启动时默认资源转存到可写目录
- [[UH3——AB包的上传与下载/UH3L10——游戏功能—资源更新删除|游戏功能——资源更新删除]] — 热更新后删除不再需要的旧资源
- [[UH3——AB包的上传与下载/UH3L11——编辑器窗口设计|编辑器窗口设计]] — 自定义 EditorWindow 工具界面
- [[UH3——AB包的上传与下载/UH3L12——工具窗口逻辑处理|工具窗口逻辑处理]] — 实现编辑器工具的业务逻辑
- [[UH3——AB包的上传与下载/UH3L13——客户端热更新路径优化|客户端热更新路径优化]] — 优化客户端 AB 包存储路径结构

## 四、ILRuntime 热更新方案

- [[UH4——ILRuntime热更新解决方案/UH4L1——环境搭建和开发方式|ILRuntime 环境搭建]] — 导入 ILRuntime 库并配置开发环境
- [[UH4——ILRuntime热更新解决方案/UH4L2——Unity中启动ILRuntime|Unity 中启动 ILRuntime]] — 在 Unity 中初始化 `ILRuntime.AppDomain`
- [[UH4——ILRuntime热更新解决方案/UH4L3——实例化ILRuntime中对象|实例化热更工程对象]] — `AppDomain.Instantiate` 创建热更程序集对象
- [[UH4——ILRuntime热更新解决方案/UH4L4——调用ILRuntime中类对象属性|调用热更工程属性]] — C# 读取和写入热更工程中类的属性
- [[UH4——ILRuntime热更新解决方案/UH4L5——调用ILRuntime中方法|调用热更工程方法]] — 通过反射方式调用热更程序集的方法
- [[UH4——ILRuntime热更新解决方案/UH4L6——ILRuntime调用Unity|热更工程调用 Unity]] — 热更工程侧访问 Unity 引擎 API
- [[UH4——ILRuntime热更新解决方案/UH4L7——委托调用|委托调用]] — 委托和事件在 ILRuntime 中的使用方式
- [[UH4——ILRuntime热更新解决方案/UH4L8——跨域继承Unity中的类|跨域继承]] — 热更工程中继承 Unity 的 `MonoBehaviour` 等类
- [[UH4——ILRuntime热更新解决方案/UH4L9——CLR重定向和CLR绑定|CLR 重定向和绑定]] — 重定向优化性能，绑定减少跨域调用开销
- [[UH4——ILRuntime热更新解决方案/UH4L10——值类型绑定|值类型绑定]] — 注册值类型的绑定以优化跨域调用
- [[UH4——ILRuntime热更新解决方案/UH4L11——热更新工程使用MonoBehaviour|热更工程使用 MonoBehaviour]] — 在热更程序集中使用 Unity 生命周期
- [[UH4——ILRuntime热更新解决方案/UH4L12——协同程序和异步函数|协程和异步函数]] — 热更工程中使用 `IEnumerator` 和 `async/await`
- [[UH4——ILRuntime热更新解决方案/UH4L13——Unity反射调用ILRuntime|Unity 反射调用 ILRuntime]] — Unity 侧通过反射访问热更工程
- [[UH4——ILRuntime热更新解决方案/UH4L14——序列化库|序列化库]] — ILRuntime 中序列化与反序列化的方案
- [[UH4——ILRuntime热更新解决方案/UH4L15——调试相关|ILRuntime 调试]] — 断点调试热更工程的配置与技巧
- [[UH4——ILRuntime热更新解决方案/UH4L16——寄存器模式|寄存器模式]] — ILRuntime 寄存器模式的原理与使用
- [[UH4——ILRuntime热更新解决方案/UH4L17——性能优化相关|ILRuntime 性能优化]] — 热更工程的性能优化策略
- [[UH4——ILRuntime热更新解决方案/UH4L18——基本原理|ILRuntime 基本原理]] — ILRuntime 解释执行 C# 字节码的底层原理
- [[UH4——ILRuntime热更新解决方案/UH4L19——类型系统|ILRuntime 类型系统]] — CLR 类型与 ILRuntime 类型的映射关系
- [[UH4——ILRuntime热更新解决方案/UH4L20——解释器|ILRuntime 解释器]] — 解释器的核心执行流程与机制
- [[UH4——ILRuntime热更新解决方案/UH4L21——重定向的书写规则|重定向书写规则]] — 编写 CLR 重定向代码的规则与规范

## 五、HybridCLR 热更新解决方案

`UH5——HybridCLR热更新解决方案` 系列正在更新中，敬请期待。

