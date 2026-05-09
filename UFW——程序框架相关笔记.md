---
title: UFW——程序框架相关笔记
date: 2024-02-01T20:54:09Z
tags:
  - Unity
  - 框架
aliases:
  - UFW
  - 程序框架
---

# UFW——程序框架相关笔记

> Unity 程序框架系列，系列代号 **UFW**，前置知识：C#、Unity 基础。

游戏框架为开发提供基本结构和通用功能，涵盖公共模块封装、MVC 架构思想、UGUI 框架设计，帮助提升开发效率和代码可维护性。

---

## 一、程序基础小框架

[[UF——程序基础小框架系列|UF——程序基础小框架系列]] — 游戏开发中通用的工具模块集合，可直接复用于各项目

- [[UF——程序基础小框架系列/UFL1——单例模式基类|单例模式基类]] — 不继承与继承 `MonoBehaviour` 的单例基类实现
- [[UF——程序基础小框架系列/UFL2——公共Mono模块|公共Mono模块]] — 全局常驻 `MonoBehaviour`，供其他模块依赖生命周期
- [[UF——程序基础小框架系列/UFL3——缓存池（对象池）模块|缓存池（对象池）模块]] — 对象复用池，减少频繁创建销毁的性能开销
- [[UF——程序基础小框架系列/UFL4——事件中心模块|事件中心模块]] — 解耦的事件订阅与广播机制
- [[UF——程序基础小框架系列/UFL5——资源加载模块|资源加载模块]] — `Resources`、`AssetBundle`、`Editor` 多种加载方式封装
- [[UF——程序基础小框架系列/UFL6——音效管理模块|音效管理模块]] — 统一的背景音乐和音效播放管理
- [[UF——程序基础小框架系列/UFL7——UI管理模块|UI管理模块]] — UI 面板基类与管理器，支持异步加载
- [[UF——程序基础小框架系列/UFL8——场景切换模块|场景切换模块]] — 场景异步加载与切换控制
- [[UF——程序基础小框架系列/UFL9——输入控制模块|输入控制模块]] — 输入管理封装，支持改键功能
- [[UF——程序基础小框架系列/UFL10——计时器模块|计时器模块]] — 统一的时间管理，支持延迟和定时任务
- [[UF——程序基础小框架系列/UFL11——加密工具模块|加密工具模块]] — 常用加密工具方法封装
- [[UF——程序基础小框架系列/UFL12——文本工具模块|文本工具模块]] — 字符串拆分、数字转字符串、时间格式化
- [[UF——程序基础小框架系列/UFL13——数学计算工具模块|数学计算工具模块]] — 距离判断、扇形范围、射线检测等工具方法

[[UF——程序基础小框架系列/UF_OLD——旧版程序小框架笔记系列|旧版程序小框架]] — 课程重置前的过时笔记，不建议使用

## 二、Unity 的 MVC 思想

[[UMVC——Unity的MVC思想|UMVC——Unity的MVC思想]] — MVC/MVP/MVVM 架构思想在 Unity UI 开发中的应用

### MVC 基础

- [[UMVC——Unity的MVC思想/UMVCL1——MVC基本概念|MVC基本概念]] — Model、View、Controller 三层架构的核心思想
- [[UMVC——Unity的MVC思想/UMVCL2——不使用MVC思想制作UI逻辑|不使用MVC的UI开发]] — 传统方式编写 UI 逻辑及其问题
- [[UMVC——Unity的MVC思想/UMVCL3——使用MVC思想制作UI逻辑|使用MVC的UI开发]] — 应用 MVC 思想重构 UI 逻辑
- [[UMVC——Unity的MVC思想/UMVCL4——使用MVC前后的对比|MVC前后对比]] — 对比分析 MVC 带来的变化

### MVX 衍生模式

- [[UMVC——Unity的MVC思想/UMVCL5——MVX|MVX概述]] — MVX 架构思想的整体介绍
- [[UMVC——Unity的MVC思想/UMVCL6——MVX 之 MVP|MVP模式]] — Model-View-Presenter 的概念与应用
- [[UMVC——Unity的MVC思想/UMVCL7——MVP基本实例|MVP基本实例]] — MVP 在 Unity 中的实践案例
- [[UMVC——Unity的MVC思想/UMVCL8——MVX 之 MVVM|MVVM模式]] — Model-View-ViewModel 的概念与应用
- [[UMVC——Unity的MVC思想/UMVCL9——MP(MVVM)基本实例|MVVM基本实例]] — MVVM 在 Unity 中的实践案例
- [[UMVC——Unity的MVC思想/UMVCL10——MVX 之 MVE|MVE模式]] — Model-View-Entity 模式的概念
- [[UMVC——Unity的MVC思想/UMVCL11——MVE基本实例|MVE基本实例]] — MVE 在 Unity 中的实践案例

### PureMVC 框架

- [[UMVC——Unity的MVC思想/UMVCSL1——PureMVC|PureMVC概述]] — PureMVC 框架的基本概念与架构
- [[UMVC——Unity的MVC思想/UMVCSL2——框架导入和通知名类|框架导入和通知名类]] — PureMVC 的导入与通知名常量管理
- [[UMVC——Unity的MVC思想/UMVCSL3——Model和Proxy|Model和Proxy]] — 数据层 Model 与代理 Proxy 的使用
- [[UMVC——Unity的MVC思想/UMVCSL4——主面板View和Mediator|主面板View和Mediator]] — 主界面 View 和中介者 Mediator 的实现
- [[UMVC——Unity的MVC思想/UMVCSL5——角色面板View和Mediator|角色面板View和Mediator]] — 角色面板的 View 和 Mediator 实现
- [[UMVC——Unity的MVC思想/UMVCSL6——Facade和Command|Facade和Command]] — 外观模式 Facade 与命令模式 Command
- [[UMVC——Unity的MVC思想/UMVCSL7——PureMVC框架UI实例|PureMVC完整实例]] — PureMVC 框架的 UI 综合案例

## 三、ZMUI UGUI 框架

[[ZMUI——UGUI框架ZMUIFrameWork|ZMUI——UGUI框架ZMUIFrameWork]] — 全自动化、高性能的 UGUI 框架解决方案

- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL1——UI管理系统|UI管理系统]] — 界面的生成、销毁、交互及生命周期管理
- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL2——遮罩系统|遮罩系统]] — 单遮罩与叠遮两种模式的弹出遮罩管理
- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL3——层级系统|层级系统]] — 防止界面-模型-特效间穿插的层级管理
- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL4——自动化系统|自动化系统]] — 脚本、方法、属性、组件绑定的全自动生成
- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL5——堆栈系统|堆栈系统]] — 按优先级有序弹出多个界面
- [[ZMUI——UGUI框架ZMUIFrameWork/ZMUIL6——高性能系统|高性能系统]] — 从框架底层彻底解决 UI 性能问题
