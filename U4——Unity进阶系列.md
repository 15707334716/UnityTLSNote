---
title: U4——Unity进阶系列
date: 2023-08-22T03:08:16Z
tags:
  - Unity
  - 进阶
aliases:
  - U4
  - Unity进阶
---

# U4——Unity进阶系列

> Unity 四部曲第四部分，系列代号 **U4**，前置要求：学完 U3 核心系列。本系列由多个独立课程组成，每个课程以 **U4S1**、**U4S2**... 编号（S 编号取决于学习顺序）。涵盖输入系统、ScriptableObject、视频播放、Addressables 资源管理、TextMeshPro 文本系统等内容。

> [!warning] 注意
> U4 进阶系列课程繁多且关系并不密切，由多个课程组合而成。目前已完成的内容包括 U4S1-U4S5 五个子系列，更多内容（Timeline、粒子系统、光照系统、地形系统、DoTween、优化等）后续补充。

---

## 一、Input System 输入系统 (U4S1)

- [[U4S1——输入系统 InputSystem|U4S1 概述]] — Unity 提供的新输入系统，替代旧 `Input` 类，支持多平台设备统一管理
- [[U4S1——输入系统 InputSystem/U4S1L1——导入Input System|导入 Input System]] — 通过 Package Manager 安装 InputSystem 包及设置
- [[U4S1——输入系统 InputSystem/U4S1L2——键盘输入|键盘输入]] — `Keyboard` 类监听按键的按下、释放、持续按住状态
- [[U4S1——输入系统 InputSystem/U4S1L3——鼠标输入|鼠标输入]] — `Mouse` 类获取鼠标位置、按键、滚轮等信息
- [[U4S1——输入系统 InputSystem/U4S1L4——触屏输入|触屏输入]] — `Touchscreen` 类处理多点触控、按压、滑动等
- [[U4S1——输入系统 InputSystem/U4S1L5——手柄输入|手柄输入]] — `Gamepad` 类读取摇杆、扳机键、按钮等手柄输入
- [[U4S1——输入系统 InputSystem/U4S1L6——其它输入|其它输入设备]] — 摇杆 `Joystick`、传感器 `Sensor`、笔 `Pen` 等设备类
- [[U4S1——输入系统 InputSystem/U4S1L7——Input Action类|InputAction 类]] — `InputAction` 核心 API：`started` `performed` `canceled` 回调
- [[U4S1——输入系统 InputSystem/U4S1L8——输入配置文件|输入配置文件]] — `InputActionAsset` 在一个文件中管理多个 `InputAction`
- [[U4S1——输入系统 InputSystem/U4S1L9——输入配置文件生成C#代码|配置文件生成 C# 代码]] — 配置文件自动生成 C# 类，方便代码引用输入方案
- [[U4S1——输入系统 InputSystem/U4S1L10——Player Input|PlayerInput 组件]] — `PlayerInput` 组件自动关联输入方案与回调
- [[U4S1——输入系统 InputSystem/U4S1L11——Player Input Manager|PlayerInputManager 组件]] — 多人输入管理器，管理玩家加入/离开
- [[U4S1——输入系统 InputSystem/U4S1L12——UGUI中使用|UGUI 中使用 InputSystem]] — 新输入系统对 UGUI 的支持（不支持 IMGUI）
- [[U4S1——输入系统 InputSystem/U4S1L13——Input Debug|Input Debug 输入调试]] — `InputDebug` 窗口实时查看设备输入状态
- [[U4S1——输入系统 InputSystem/U4S1L14——获取任意键输入的信息|获取任意键输入信息]] — 动态读取任意按键/设备的输入
- [[U4S1——输入系统 InputSystem/U4S1L15——通过Json数据加载配置文件|通过 Json 数据加载配置文件]] — 运行时从 Json 数据动态创建输入配置文件

## 二、ScriptableObject 数据配置 (U4S2)

- [[U4S2——数据配置存储基类 ScriptableObject|U4S2 概述]] — `ScriptableObject` 是 Unity 提供的数据配置存储基类，用于创建可复用数据资产
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2L1——ScriptableObject 数据文件的创建|ScriptableObject 数据文件创建]] — `CreateAssetMenu` 特性、`ScriptableObject.CreateInstance` 创建数据文件
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2L2——ScriptableObject 数据文件的使用|ScriptableObject 数据文件使用]] — 加载 `.asset` 文件，读取配置数据
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2L3——ScriptableObject 非持久数据|ScriptableObject 非持久数据]] — 运行时修改数据不会自动保存的问题
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2L4——ScriptableObject 让其真正意义上的持久化|ScriptableObject 真正持久化]] — 结合 PlayerPrefs/XML/JSON 等方式实现数据持久化
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2SL1——配置数据|配置数据应用]] — ScriptableObject 作为配置文件，数据在发布前定规则，发布后持久化
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2SL2——复用数据|复用数据（避免内存浪费）]] — 对比预设体方案，ScriptableObject 避免只读数据的内存浪费
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2SL3——数据带来的多态行为|数据带来的多态行为]] — 利用策略模式，不同数据驱动不同行为表现
- [[U4S2——数据配置存储基类 ScriptableObject/U4S2SL4——单例模式化的获取数据|单例模式化获取数据]] — 为全局配置文件提供单例访问入口

## 三、Video Player 视频播放 (U4S3)

- [[U4S3——视频播放|U4S3 概述]] — 游戏中播放视频的需求：CG 过场、教学演示、动态贴图等
- [[U4S3——视频播放/U4S3L1——视频格式和编解码器|视频格式和编解码器]] — H.264、VP8 等编解码器对不同平台的影响
- [[U4S3——视频播放/U4S3L2——Unity中的视频兼容性|Unity 中的视频兼容性]] — 各平台（Windows/Android/iOS/WebGL）的视频格式兼容性差异
- [[U4S3——视频播放/U4S3L3——视频剪辑设置相关|视频剪辑设置]] — 导入视频后的 Inspector 设置：转码、质量、分辨率等
- [[U4S3——视频播放/U4S3L4——Video Player 视频播放器|Video Player 视频播放器]] — `VideoPlayer` 组件播放视频、控制播放进度、渲染模式
- [[U4S3——视频播放/U4S3L5——全景视频|全景视频]] — VR 项目全景视频播放与动态天空盒效果

## 四、Addressables 可寻址资源管理 (U4S4)

- [[U4S4——可寻址资源管理系统 Addressables|U4S4 概述]] — Unity 官方资源管理系统，替代 Resources 和 AssetBundle 的现代方案（**前置知识**：委托与事件）
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L1——导入Addressables|导入 Addressables]] — Package Manager 安装 Addressables 包并初始化
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L2——寻址资源设置|寻址资源设置]] — 让资源变为可寻址资源，设置 Address 和 Label
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L3——指定资源加载|指定资源加载]] — `Addressables.LoadAssetAsync<T>(address)` 按地址加载
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L4——Label标签的作用|Label 标签的作用]] — 用标签批量标记和管理资源分组
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L5——动态加载单个资源|动态加载单个资源]] — `LoadAssetAsync<T>` 异步加载单个资源并管理生命周期
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L6——动态加载多个资源|动态加载多个资源]] — `LoadAssetsAsync<T>` 批量异步加载资源
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L7——Profile 概述窗口配置|Profile 概述窗口配置]] — 配置打包加载路径，区分本地/远端服务器
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L8——AddressableAssetSettings 可寻址资源数据设置|AddressableAssetSettings 设置]] — 可寻址资源全局配置文件详解
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L9——Packed Assets 打包资源数据配置|Packed Assets 打包资源配置]] — 确定资源组打包方式：一起打包/分别打包
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L10——Addressables Hosting 可寻址托管窗口配置|Addressables Hosting 托管配置]] — 搭建本地 http 资源服务器用于测试
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L11——资源打包（发布）加载理论|资源打包加载理论]] — 资源打包到 AssetBundle 的原理与流程
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L12——资源打包（发布）加载|资源打包加载实践]] — 本地资源与远端资源的不同加载方式
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L13——资源更新|资源更新]] — 修改远端 AB 包实现热更新，`CheckForCatalogUpdates` 检查更新
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L14——根据资源定位信息加载资源|根据资源定位信息加载]] — `AssetReference` 字段在 Inspector 直接引用可寻址资源
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L15——异步加载的几种使用方式|异步加载使用方式]] — 回调、协程、事件、`async/await` 四种异步方式
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L16——关于Async Operation Handle|AsyncOperationHandle]] — 异步操作句柄的 `Completed` 事件、`Result` 属性
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L17——自定义更新目录和下载AB包|自定义更新目录和下载 AB 包]] — 自定义缓存路径、断点续传
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L18——引用计数规则|引用计数规则]] — Addressables 内部引用计数，`Release` 释放资源
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L19——事件查看窗口|事件查看窗口]] — 监视可寻址资源的内存管理和加载事件
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L20——分析窗口|分析窗口]] — 收集项目可寻址布局信息，帮助优化资源结构
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L21——构建布局报告|构建布局报告]] — 构建打包的详细信息与统计分析
- [[U4S4——可寻址资源管理系统 Addressables/U4S4L22——常见问题总结|常见问题总结]] — 多包/大包策略选择、AB 包数量/大小权衡

## 五、TextMeshPro 文本系统 (U4S5)

- [[U4S5——Text Mesh Pro|U4S5 概述]] — TextMeshPro 是 Unity 高性能文本渲染工具，支持 2D/3D 文本、富文本、SDF 字体
- [[U4S5——Text Mesh Pro/U4S5L1——导入TMP|导入 TMP]] — 导入 TMP 必备资源和示例拓展内容
- [[U4S5——Text Mesh Pro/U4S5L2——初始化TMP的UI文本控件|初始化 TMP UI 文本控件]] — 创建 `TextMeshPro - Text` UI 对象的方式
- [[U4S5——Text Mesh Pro/U4S5L3——输入、字体相关|输入、字体相关参数]] — `Text Input` 文本输入框、`Font Asset` 字体资源的 Inspector 设置
- [[U4S5——Text Mesh Pro/U4S5L4——颜色、间距、对齐相关|颜色、间距、对齐相关]] — `Vertex Color`、`Spacing`、`Alignment` 等参数设置
- [[U4S5——Text Mesh Pro/U4S5L5——包裹溢出、UV映射相关|包裹溢出、UV 映射相关]] — `Wrapping` 换行、`Overflow` 溢出处理、`UV Mapping`
- [[U4S5——Text Mesh Pro/U4S5L6——额外设置相关|额外设置相关]] — `Margins`、`Raycast Target`、`Extra Settings` 等
- [[U4S5——Text Mesh Pro/U4S5L7——脚本控制TMP|脚本控制 TMP]] — 代码修改文本内容、颜色、字体资源、样式等
- [[U4S5——Text Mesh Pro/U4S5L8——3D文本相关|3D 文本相关]] — 3D 文本与 UI 文本的组件、渲染、交互区别
- [[U4S5——Text Mesh Pro/U4S5L9——字体资源创建的基本流程|字体资源创建基本流程]] — 创建 `TMP_FontAsset` 字体资源的步骤
- [[U4S5——Text Mesh Pro/U4S5L10——基本信息设置|字体基本信息设置]] — 字体资源的行高、字号、字符表等基础数据
- [[U4S5——Text Mesh Pro/U4S5L11——生成设置和图集纹理|生成设置和图集纹理]] — 动态生成 vs 静态生成字体纹理图集
- [[U4S5——Text Mesh Pro/U4S5L12——字体粗细|字体粗细]] — 粗体、斜体的渲染外观控制
- [[U4S5——Text Mesh Pro/U4S5L13——其他设置|其他设置（备用字体等）]] — 备用字体资源链、字符回退规则、缺失字处理
- [[U4S5——Text Mesh Pro/U4S5L14——富文本标签|富文本标签]] — `<b>` `<i>` `<color>` `<size>` 等标签格式化文本
- [[U4S5——Text Mesh Pro/U4S5L15——样式表|样式表]] — 配合富文本标签的样式表功能，统一管理文本样式
- [[U4S5——Text Mesh Pro/U4S5L16——颜色渐变预设|颜色渐变预设]] — 创建可复用的颜色渐变预设
- [[U4S5——Text Mesh Pro/U4S5L17——精灵图片资源（图文混排）|精灵图片资源（图文混排）]] — 在 TMP 文本中插入图片，实现图文混排
- [[U4S5——Text Mesh Pro/U4S5L18——TMP基本设置|TMP 全局基本设置]] — Project Settings 中 TextMeshPro 的全局配置
- [[U4S5——Text Mesh Pro/U4S5L19——SDF 材质球和参数设置|SDF 材质球和参数设置]] — 有符号距离场原理，SDF 材质球参数调节渲染效果
- [[U4S5——Text Mesh Pro/U4S5L20——TMP_TextEventHandler|TMP_TextEventHandler]] — 文本事件处理：链接点击、文本选择等
- [[U4S5——Text Mesh Pro/U4S5L21——TMP_TextUtilities|TMP_TextUtilities]] — 文本工具类，获取光标位置、字符索引等
- [[U4S5——Text Mesh Pro/U4S5L22——其他工具类|TMP 其他工具类]] — 其他辅助工具类的介绍与用法

---

> **后续待补充内容**（当前未收录笔记，预计未来添加）：
> Timeline、粒子系统、光照系统（进阶）、地形系统、DoTween 插件、Animation Curve、WWW/UnityWebRequest、优化相关（性能检测、静态/动态批处理、网格合并等）
