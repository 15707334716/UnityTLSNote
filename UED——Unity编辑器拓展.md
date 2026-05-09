---
title: UED——Unity编辑器拓展
date: 2024-03-17T22:05:44Z
tags:
  - Unity
  - 编辑器
aliases:
  - UED
  - Unity编辑器拓展
---

# UED——Unity编辑器拓展

> Unity 编辑器拓展系列，系列代号 **UED**，前置知识：C#、Unity 基础、IMGUI、UGUI。

制作开发工具来提升游戏开发效率，涵盖菜单栏拓展、窗口拓展、Inspector 面板重绘、Scene 窗口辅助绘制、资源管理等内容。

---

## 一、基础拓展

- [[UEDL1——自定义菜单栏拓展|自定义菜单栏拓展]] — 通过 `MenuItem` 特性为编辑器菜单栏添加自定义按钮
- [[UEDL2——自定义窗口拓展|自定义窗口拓展]] — 继承 `EditorWindow` 创建独立的编辑器窗口

## 二、EditorGUI 控件

[[UEDL3——EditorGUI相关|EditorGUI相关]] — 编辑器窗口中的各种 UI 控件绘制

- [[UEDL3——EditorGUI相关/UEDL3-1——EditorGUI的文本、层级和标签、颜色|文本、层级和标签、颜色]] — `LabelField`、`PrefixLabel` 和颜色相关控件
- [[UEDL3——EditorGUI相关/UEDL3-2——枚举、选择、按下按钮|枚举、选择、按钮]] — `EnumPopup`、`Popup` 和各种按钮样式
- [[UEDL3——EditorGUI相关/UEDL3-3——对象关联、各类型输入|对象关联、各类型输入]] — `ObjectField`、整型/浮点/字符串输入
- [[UEDL3——EditorGUI相关/UEDL3-4——折叠、折叠组|折叠、折叠组]] — `Foldout` 可展开收起的内容折叠区域
- [[UEDL3——EditorGUI相关/UEDL3-5——开关、开关组|开关、开关组]] — `Toggle` 单选与多选框控件
- [[UEDL3——EditorGUI相关/UEDL3-6——滑动条、双滑块滑动条|滑动条与双滑块]] — `Slider` 和 `MinMaxSlider` 区间选择
- [[UEDL3——EditorGUI相关/UEDL3-7——帮助框、间隔|帮助框、间隔]] — `HelpBox` 提示信息与 `Space` 排版间隔
- [[UEDL3——EditorGUI相关/UEDL3-8——动画曲线、布局|动画曲线、布局]] — `CurveField` 和水平/垂直布局组

## 三、EditorGUIUtility 公共类

[[UEDL4——EditorGUIUtility公共类|EditorGUIUtility公共类]] — 编辑器窗口绘制的辅助工具类

- [[UEDL4——EditorGUIUtility公共类/UEDL4-1——资源加载|资源加载]] — 在编辑器窗口中加载和使用资源
- [[UEDL4——EditorGUIUtility公共类/UEDL4-2——搜索框查询、对象选中提示|搜索框查询、对象选中提示]] — 搜索框与选中对象信息提示
- [[UEDL4——EditorGUIUtility公共类/UEDL4-3——窗口事件传递、坐标转换|窗口事件传递、坐标转换]] — 事件在窗口间的传递与坐标系转换
- [[UEDL4——EditorGUIUtility公共类/UEDL4-4——指定区域使用对应鼠标指针|指定区域鼠标指针]] — 在不同区域切换对应的鼠标光标样式
- [[UEDL4——EditorGUIUtility公共类/UEDL4-5——绘制色板、绘制曲线|绘制色板、绘制曲线]] — 色板与曲线的自定义绘制

## 四、选择与事件

- [[UEDL5——Selection公共类|Selection公共类]] — 获取当前编辑器中所选中的资源对象
- [[UEDL6——Event公共类|Event公共类]] — 获取和检查用户在编辑器中的输入事件

## 五、Inspector 窗口拓展

[[UEDL7——Inspector窗口拓展|Inspector窗口拓展]] — 重写继承 `MonoBehaviour` 的脚本在 Inspector 面板上的显示

## 六、Handles 场景控件

[[UEDL8——Handles公共类|Handles公共类]] — 在 Scene 窗口中绘制编辑手柄和辅助图形

- [[UEDL8——Handles公共类/UEDL8-1——文本、线段、虚线|文本、线段、虚线]] — 在 Scene 窗口绘制文字、线段和虚线
- [[UEDL8——Handles公共类/UEDL8-2——弧线、圆、立方体，几何体|弧线、圆、几何体]] — 弧线、圆形、立方体等几何图形绘制
- [[UEDL8——Handles公共类/UEDL8-3——移动、旋转、缩放|移动、旋转、缩放]] — 三轴位移、旋转、缩放的操作手柄
- [[UEDL8——Handles公共类/UEDL8-4——自由移动、自由旋转|自由移动、自由旋转]] — 不受轴向限制的自由变换手柄
- [[UEDL8——Handles公共类/UEDL8-5——显示GUI|显示GUI]] — 在 Handles 绘制中集成 GUI 控件

## 七、HandleUtility 公共类

[[UEDL9——HandleUtility公共类|HandleUtility公共类]] — 屏幕坐标与世界坐标的相互转换工具

## 八、Gizmos 辅助绘制

[[UEDL10——Gizmos公共类|Gizmos公共类]] — 在 Scene 窗口中绘制调试辅助图形

- [[UEDL10——Gizmos公共类/UEDL10-1——颜色、立方体、视锥|颜色、立方体、视锥]] — 设置颜色、绘制立方体和视锥体
- [[UEDL10——Gizmos公共类/UEDL10-2——贴图、图标|贴图、图标]] — 绘制贴图和自定义图标
- [[UEDL10——Gizmos公共类/UEDL10-3——线段、网格、射线|线段、网格、射线]] — 绘制线段、网格线和射线
- [[UEDL10——Gizmos公共类/UEDL10-4——球体、网格线|球体、网格线]] — 绘制球体与网格线

## 九、EditorUtility 公共类

[[UEDL11——EditorUtility公共类|EditorUtility公共类]] — 编辑器拓展的常用辅助方法集合

- [[UEDL11——EditorUtility公共类/UEDL11-1——编辑器默认窗口相关|编辑器默认窗口]] — 弹出消息窗口、进度条等系统对话框
- [[UEDL11——EditorUtility公共类/UEDL11-2——文件面板相关|文件面板]] — 打开文件/文件夹选择面板，获取保存路径
- [[UEDL11——EditorUtility公共类/UEDL11-3——其他内容|其他内容]] — 压缩纹理、查找对象依赖项等辅助功能

## 十、AssetDatabase 公共类

[[UEDL12——AssetDatabase公共类|AssetDatabase公共类]] — 管理和操作项目中的资源，包括导入、刷新、创建、删除

## 十一、更多编辑器 API

- [[UEDL13——PrefabUtility公共类|PrefabUtility公共类]] — 处理预制体的实例化、创建和修改
- [[UEDL14——EditorApplication公共类|EditorApplication公共类]] — 编辑器生命周期事件监听（播放、暂停等）
- [[UEDL15——CompilationPipeline公共类|CompilationPipeline公共类]] — 监听和处理代码编译相关的事件
- [[UEDL16——AssetImporter 和 AssetPostprocessor|AssetImporter与AssetPostprocessor]] — 资源导入设置、批量配置、导入后处理
