---
title: UG——UI系统笔记
date: 2024-02-08T13:32:04Z
tags:
  - Unity
  - UI
aliases:
  - UG
  - UnityGUI
---

# UG——UI系统笔记

> Unity UI 系统四部曲，系列代号 **UG**，前置知识：C#、Unity 基础。

UI 是游戏开发中最重要的部分，几乎所有游戏功能都涉及 UI。涵盖 IMGUI、NGUI、UGUI、FairyGUI 四种 UI 方案，从调试工具到商业级游戏 UI 开发。

---

## 一、IMGUI

[[UG1——IMGUI系列|UG1——IMGUI系列]] — 即时模式 UI，代码驱动，适合调试和编辑器拓展界面

- [[UG1——IMGUI系列/UG1L1——工作原理和主要作用|工作原理和主要作用]] — IMGUI 的即时模式原理与适用场景
- [[UG1——IMGUI系列/UG1L2——文本和按钮控件|文本和按钮控件]] — `Label`、`Button`、`RepeatButton` 等基础控件
- [[UG1——IMGUI系列/UG1L3——多选框和单选框|多选框和单选框]] — `Toggle` 复选框与单选框
- [[UG1——IMGUI系列/UG1L4——输入框和拖动条|输入框和拖动条]] — `TextField` 和 `HorizontalSlider` / `VerticalSlider`
- [[UG1——IMGUI系列/UG1L5——图片绘制和框|图片绘制和框]] — `Box` 框和 `DrawTexture` 贴图绘制
- [[UG1——IMGUI系列/UG1L6——工具栏和选择网格|工具栏和选择网格]] — `Toolbar` 和 `SelectionGrid` 复合控件
- [[UG1——IMGUI系列/UG1L7——滚动视图和分组|滚动视图和分组]] — `ScrollView` 和 `BeginGroup` / `EndGroup`
- [[UG1——IMGUI系列/UG1L8——窗口相关|窗口相关]] — `BeginWindow` / `EndWindow` 可拖拽窗口
- [[UG1——IMGUI系列/UG1L9——GUISkin|GUISkin]] — 自定义整体 UI 样式皮肤
- [[UG1——IMGUI系列/UG1L10——GUILayout|GUILayout]] — 自动布局模式，无需手动设置控件位置
- [[UG1——IMGUI系列/UG1SL1——编辑器模式下执行脚本|编辑器模式执行脚本]] — 使用 `ExecuteInEditMode` 在编辑器中运行脚本

## 二、NGUI

[[UG2——NGUI系列|UG2——NGUI系列]] — 第三方付费 UI 插件，适合维护旧项目的 UI 系统

### 基础组件与控件

- [[UG2——NGUI系列/UG2L1——三大基础组件|三大基础组件]] — `Root`（分辨率自适应）、`Panel`（控件显示）、`EventSystem`（输入事件）
- [[UG2——NGUI系列/UG2L2——图集制作|图集制作]] — 将多个散图合并为一张图集，减少 DrawCall
- [[UG2——NGUI系列/UG2L3——Sprite图片|Sprite精灵图片]] — 从图集中选取图片显示
- [[UG2——NGUI系列/UG2L4——Label文本控件|Label文本控件]] — 文本显示控件，支持字体和效果
- [[UG2——NGUI系列/UG2L5——Texture大图控件|Texture大图控件]] — 不依赖图集的独立大图显示
- [[UG2——NGUI系列/UG2L6——Button按钮控件|Button按钮控件]] — 可交互的按钮控件
- [[UG2——NGUI系列/UG2L7——Toggle单选多选框控件|Toggle选择框]] — 单选复选框控件
- [[UG2——NGUI系列/UG2L8——Input输入框控件|Input输入框]] — 文本输入控件
- [[UG2——NGUI系列/UG2L9——PopupList下拉列表控件|PopupList下拉列表]] — 下拉列表选择控件
- [[UG2——NGUI系列/UG2L10——Slider滑动条控件|Slider滑动条]] — 滑动条控件
- [[UG2——NGUI系列/UG2L11——Scrollbar滚动条和Progressbar进度条控件|滚动条和进度条]] — `Scrollbar` 和 `Progressbar` 控件
- [[UG2——NGUI系列/UG2L12——Scrollview滚动视图控件|Scrollview滚动视图]] — 可滚动的视图区域
- [[UG2——NGUI系列/UG2L13——Anchor锚点组件|Anchor锚点组件]] — 控件相对位置的锚定

### 进阶内容

- [[UG2——NGUI系列/UG2L14——Eventlistener和Eventtrigger|事件监听与触发]] — 拖拽、悬停等特殊事件的监听
- [[UG2——NGUI系列/UG2L15——Drawcall|DrawCall]] — 理解 DrawCall 及其对 UI 性能的影响
- [[UG2——NGUI系列/UG2L16——NGUI字体|NGUI字体]] — 字体的使用与配置
- [[UG2——NGUI系列/UG2L17——NGUI缓动|NGUI缓动]] — `Tween` 动画缓动效果
- [[UG2——NGUI系列/UG2L18——NGUI中显示3D模型和粒子特效|显示3D模型和粒子特效]] — 在 UI 中嵌入 3D 模型与粒子
- [[UG2——NGUI系列/UG2L19——其它内容|其它内容]] — NGUI 的补充知识点

## 三、UGUI

[[UG3——UGUI系列|UG3——UGUI系列]] — Unity 内置 UI 系统，当前商业游戏开发的主流方案

### 基础组件与控件

- [[UG3——UGUI系列/UG3L1——六大基础组件|六大基础组件]] — `Canvas`、`Canvas Scaler`、`Graphic Raycaster`、`EventSystem`、`RectTransform` 等
- [[UG3——UGUI系列/UG3L2——三大基础控件|三大基础控件]] — `Image`（图片）、`Text`（文本）、`RawImage`（原始图像）
- [[UG3——UGUI系列/UG3L3——Button 按钮|Button按钮]] — 可交互的按钮控件
- [[UG3——UGUI系列/UG3L4——Toggle 单选框|Toggle单选框]] — 单选/多选框控件
- [[UG3——UGUI系列/UG3L5——InputField 文本输入|InputField文本输入]] — 文本输入框控件
- [[UG3——UGUI系列/UG3L6——Slider 滑动条|Slider滑动条]] — 滑动条控件
- [[UG3——UGUI系列/UG3L7——ScrollBar 滚动条|ScrollBar滚动条]] — 滚动条控件
- [[UG3——UGUI系列/UG3L8——ScrollView 滚动视图|ScrollView滚动视图]] — 可滚动内容区域
- [[UG3——UGUI系列/UG3L9——Dropdown 下拉列表|Dropdown下拉列表]] — 下拉列表选择控件
- [[UG3——UGUI系列/UG3L10——图集制作|图集制作]] — 使用 `Sprite Atlas` 合并图集减少 DrawCall

### 进阶内容

- [[UG3——UGUI系列/UG3L11——UI事件监听接口|UI事件监听接口]] — 实现 `IPointerClick` 等接口监听事件
- [[UG3——UGUI系列/UG3L12——EventTrigger 事件触发器|EventTrigger事件触发器]] — 通过组件可视化绑定事件
- [[UG3——UGUI系列/UG3L13——屏幕坐标转UI相对坐标|屏幕坐标转UI坐标]] — 将屏幕像素坐标转换为 UI 相对坐标
- [[UG3——UGUI系列/UG3L14——Mask 遮罩|Mask遮罩]] — 限制子元素的显示区域
- [[UG3——UGUI系列/UG3L15——模型和粒子显示在UI之前|模型和粒子显示在UI前]] — 3D 模型与粒子特效的 UI 遮挡处理
- [[UG3——UGUI系列/UG3L16——异形按钮|异形按钮]] — 不规则形状按钮的实现
- [[UG3——UGUI系列/UG3L17——自动布局组件|自动布局组件]] — `HorizontalLayout`、`VerticalLayout`、`AspectRatioFitter`
- [[UG3——UGUI系列/UG3L18——Canvas Group 画布组|Canvas Group画布组]] — 批量控制子 UI 的透明度和交互

## 四、FairyGUI

[[UG4——FairyGUI系列|UG4——FairyGUI系列]] — 跨引擎开源 UI 方案，编辑器与运行库分离

### 基础入门

- [[UG4——FairyGUI系列/UG4L1——FairyGUI编辑器下载和UnitySDK下载|编辑器与SDK下载]] — FairyGUI 编辑器与 Unity SDK 的获取
- [[UG4——FairyGUI系列/UG4L2——编辑器基础使用|编辑器基础使用]] — FairyGUI 编辑器的基本操作
- [[UG4——FairyGUI系列/UG4L3——项目设置|项目设置]] — 编辑器项目的配置选项
- [[UG4——FairyGUI系列/UG4L4——包的概念|包的概念]] — UI 资源的打包管理单元
- [[UG4——FairyGUI系列/UG4L5——组件|组件]] — FairyGUI 中组件的概念与用法
- [[UG4——FairyGUI系列/UG4L6——发布UI|发布UI]] — 将编辑器做的 UI 导出为资源
- [[UG4——FairyGUI系列/UG4L7——使用发布的UI|使用发布的UI]] — Unity 中加载和使用发布的 UI 资源

### 基础元件与控件

- [[UG4——FairyGUI系列/UG4L8——FairyGUI中的基础元件|基础元件]] — 元件、图片、图形、动画、装载器等核心元件
- [[UG4——FairyGUI系列/UG4L9——FairyGUI中的控件|常用控件]] — 文本、按钮、进度条、列表、下拉框等控件

### Unity 中的使用

- [[UG4——FairyGUI系列/UG4L10——组件拓展类|组件拓展类]] — 通过拓展类将 UI 组件与代码关联
- [[UG4——FairyGUI系列/UG4L11——分辨率自适应|分辨率自适应]] — `GRoot` 相关 API 和关联系统
- [[UG4——FairyGUI系列/UG4L12——坐标系统|坐标系统]] — FairyGUI 中的坐标体系
- [[UG4——FairyGUI系列/UG4L13——输入处理|输入处理]] — 输入事件的处理机制
- [[UG4——FairyGUI系列/UG4L14——事件机制|事件机制]] — FairyGUI 的事件系统
- [[UG4——FairyGUI系列/UG4L15——拖拽相关|拖拽相关]] — 拖拽功能的实现
- [[UG4——FairyGUI系列/UG4L16——插入模型、粒子、Canvas|插入模型和粒子]] — UI 中嵌入 3D 模型、粒子和 Canvas
- [[UG4——FairyGUI系列/UG4L17——DrawCall优化|DrawCall优化]] — FairyGUI 中的合批与性能优化

### 进阶功能

- [[UG4——FairyGUI系列/UG4L18——分支|分支]] — 按条件切换 UI 显示内容
- [[UG4——FairyGUI系列/UG4L19——多国语言|多国语言]] — 多语言本地化支持
- [[UG4——FairyGUI系列/UG4L20——树|树]] — 树形结构的 UI 控件
- [[UG4——FairyGUI系列/UG4L21——窗口|窗口]] — 窗口的基础与高级使用
- [[UG4——FairyGUI系列/UG4L22——弹出功能|弹出功能]] — 弹出菜单和对话框
- [[UG4——FairyGUI系列/UG4L23——曲面UI|曲面UI]] — 在弯曲表面上显示 UI
- [[UG4——FairyGUI系列/UG4L24——动效|动效]] — UI 动画效果的实现
- [[UG4——FairyGUI系列/UG4L25——其它功能|其它功能]] — FairyGUI 的补充知识点
