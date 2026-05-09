---
title: US——Unity Shader开发入门
date: 2024-03-21T15:25:21Z
tags:
  - Unity
  - Shader
aliases:
  - US
  - Unity Shader
---

# US——Unity Shader开发入门

> Unity Shader 开发专题笔记，系列代号 **US**，前置知识：C#、Unity 基础。

本课程基于 Unity 内置渲染管线，从渲染管线概念讲起，涵盖线性代数基础、ShaderLab/CG 语法、光照与纹理、屏幕后处理、实践效果与进阶知识。

---

## 一、Shader 必备概念

- [[US1——Shader必备概念/US1L1——渲染管线概述|渲染管线概述]] — 图形渲染管线的整体流程与各阶段职责
- [[US1——Shader必备概念/US1L2——渲染管线-应用阶段|渲染管线——应用阶段]] — CPU 侧的数据准备：剔除、渲染队列、DrawCall 提交
- [[US1——Shader必备概念/US1L3——渲染管线-几何阶段|渲染管线——几何阶段]] — 顶点着色器、曲面细分、几何着色器等处理
- [[US1——Shader必备概念/US1L4——渲染管线-光栅化阶段|渲染管线——光栅化阶段]] — 三角形设置、遍历、片元着色器与逐片元操作
- [[US1——Shader必备概念/US1L5——何为Shader开发|何为 Shader 开发]] — Shader 的本质：控制渲染管线中可编程阶段
- [[US1——Shader必备概念/US1L6——如何进行Shader开发|如何进行 Shader 开发]] — Shader 开发的工具链、编写流程与调试思路
- [[US1——Shader必备概念/US1L7——必备的图形程序接口概念|图形程序接口概念]] — OpenGL、DirectX、Vulkan 等图形 API 的关系
- [[US1——Shader必备概念/US1L8——其他相关必备概念|其他相关必备概念]] — HLSL、GLSL、CG 等着色语言概述

## 二、Shader 必备基础

### 2.1 线性代数及坐标空间变换

- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L1——矩阵的基本概念|矩阵的基本概念]] — 矩阵的定义、维度与基本表示方法
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L2——矩阵乘法|矩阵乘法]] — 矩阵相乘的规则、几何意义与不满足交换律
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L3——特殊矩阵|特殊矩阵]] — 单位矩阵、对角矩阵、转置矩阵、逆矩阵
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L4——矩阵的几何意义|矩阵的几何意义]] — 矩阵可表示平移、旋转、缩放等空间变换
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L5——齐次坐标|齐次坐标]] — 用四维向量表示三维空间点的变换技巧
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L6——平移矩阵|平移矩阵]] — 平移变换的齐次矩阵表示
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L7——旋转矩阵|旋转矩阵]] — 绕 X/Y/Z 轴的旋转矩阵推导
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L8——缩放矩阵|缩放矩阵]] — 缩放变换矩阵及等比例与非等比例缩放
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L9——复合运算|复合运算]] — 变换矩阵的复合：先缩放、再旋转、再平移
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L10——坐标空间的变换|坐标空间的变换]] — 从一个坐标空间变换到另一个坐标空间
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L11——坐标空间的变换规则|坐标空间的变换规则]] — 子空间到父空间、父空间到子空间的变换
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L12——模型空间变换|模型空间变换]] — 从模型空间变换到世界空间
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L13——观察空间变换|观察空间变换]] — 从世界空间变换到观察（相机）空间
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L14——齐次裁剪空间和NDC空间|裁剪空间和 NDC 空间]] — 从观察空间到裁剪空间再到 NDC
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L15——视锥体的投影方式和相似三角形|视锥体投影方式]] — 透视投影与正交投影的概念与视锥体定义
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L16——正交投影变换|正交投影变换]] — 正交投影矩阵的推导与作用
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L17——透视投影变换|透视投影变换]] — 透视投影矩阵的推导与作用
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L18——裁剪空间变换的意义|裁剪空间变换的意义]] — 投影变换将视锥体映射到标准立方体
- [[US2——Shader必备基础/US2S1——线性代数及坐标空间变换/US2S1L19——屏幕空间变换|屏幕空间变换]] — 从 NDC 空间映射到屏幕像素坐标

### 2.2 ShaderLab 语法

- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L1——材质与Shader|材质与 Shader]] — 材质是 Shader 的实例，设置参数供 Shader 计算
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L2——ShaderLab的基本结构|ShaderLab 基本结构]] — `Shader` 代码块的整体层级结构
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L3——Shader的名字|Shader 的名字]] — 路径命名规则与材质面板中的显示
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L4——Shader的属性|Shader 的属性]] — `Properties` 块定义材质检视面板中的可调参数
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L5——Shader的子着色器/US2S2L5-1——Tags-渲染标签|Tags 渲染标签]] — `RenderType`、`Queue` 等渲染标签配置
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L5——Shader的子着色器/US2S2L5-2——States-渲染状态|States 渲染状态]] — `Cull`、`ZTest`、`ZWrite`、`Blend` 等状态设置
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L5——Shader的子着色器/US2S2L5-3——Pass-渲染通道|Pass 渲染通道]] — 每个 Pass 完成一次渲染，多 Pass 实现多效果叠加
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L6——Shader的备用着色器|Shader 的备用着色器]] — `Fallback` 指定降级 Shader 的处理
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L7——Shader的编写形式/US2S2L7-1——表面着色器|表面着色器]] — Unity 封装的简化 Shader 编写形式
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L7——Shader的编写形式/US2S2L7-2——顶点-片元着色器|顶点-片元着色器]] — 直接控制顶点和片元阶段的 Shader 形式
- [[US2——Shader必备基础/US2S2——ShaderLab语法/US2S2L7——Shader的编写形式/US2S2L7-3——固定函数着色器|固定函数着色器]] — 旧版固定管线的 Shader 编写形式

### 2.3 CG 语法

- [[US2——Shader必备基础/US2S3——CG语法/US2S3L1——CG语句书写位置及指定着色器函数|CG 书写位置与着色器函数]] — `CGPROGRAM...ENDCG` 块与 `#pragma vertex/fragment`
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L2——基础数据类型|CG 基础数据类型]] — `float`、`half`、`fixed` 三种精度的选择
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L3——特殊数据类型|CG 特殊数据类型]] — `float2/3/4` 向量、矩阵与数组
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L4——Swizzle操作符|Swizzle 操作符]] — `.xyzw` / `.rgba` 灵活重组向量分量
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L5——运算符相关|CG 运算符]] — 算术、比较、逻辑运算符及向量运算
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L6——流程控制语句|CG 流程控制]] — `if-else`、`for`、`while` 在 Shader 中的使用
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L7——函数|CG 函数]] — 函数定义、参数传递与内联优化
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L8——顶点-片元着色器基本结构|顶点-片元着色器基本结构]] — 顶点输入输出结构体与片元输出的完整模板
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L9——语义|CG 语义]] — `POSITION`、`TEXCOORD0`、`SV_POSITION` 等语义绑定
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L10——顶点-片元着色器传递更多参数|顶点-片元传递更多参数]] — 使用结构体和语义在顶点与片元间传递数据
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L11——ShaderLab属性类型和CG变量类型的匹配关系|属性类型与 CG 变量类型匹配]] — `Color` 对应 `float4`、`Range` 对应 `float` 等
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L12——CG内置函数|CG 内置函数]] — `normalize`、`dot`、`reflect`、`tex2D` 等常用函数
- [[US2——Shader必备基础/US2S3——CG语法/US2S3L13——CG内置文件|CG 内置文件]] — `UnityCG.cginc` 等头文件引入与宏定义

## 三、Shader 开发知识

### 3.1 Shader 入门——光照效果

- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L1——逐顶点光照和逐片元光照|逐顶点光照与逐片元光照]] — 两种光照计算粒度的概念与效果对比
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L2——兰伯特光照模型/US3S1L2-1——兰伯特光照模型的逐顶点光照|兰伯特光照——逐顶点]] — 兰伯特漫反射在顶点着色器中计算
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L2——兰伯特光照模型/US3S1L2-2——兰伯特光照模型的逐片元光照|兰伯特光照——逐片元]] — 兰伯特漫反射在片元着色器中计算
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L3——半兰伯特光照模型/US3S1L3-1——半兰伯特光照模型的逐顶点光照|半兰伯特光照——逐顶点]] — 半兰伯特模型改善暗面过黑问题（顶点）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L3——半兰伯特光照模型/US3S1L3-2——半兰伯特光照模型的逐片元光照|半兰伯特光照——逐片元]] — 半兰伯特模型改善暗面过黑问题（片元）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L4——Phong式高光反射光照模型/US3S1L4-1——Phong式高光反射光照模型的逐顶点光照|Phong 高光反射——逐顶点]] — Phong 高光模型的顶点着色器实现
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L4——Phong式高光反射光照模型/US3S1L4-2——Phong式高光反射光照模型的逐片元光照|Phong 高光反射——逐片元]] — Phong 高光模型的片元着色器实现
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L5——Phong光照模型/US3S1L5-1——Phong光照模型的逐顶点光照|Phong 光照模型——逐顶点]] — Phong = 兰伯特漫反射 + Phong 高光（顶点）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L5——Phong光照模型/US3S1L5-2——Phong光照模型的逐片元光照|Phong 光照模型——逐片元]] — Phong = 兰伯特漫反射 + Phong 高光（片元）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L6——Blinn-Phong式高光反射光照模型/US3S1L6-1——Blinn-Phong式高光反射光照模型的逐顶点光照|Blinn-Phong 高光反射——逐顶点]] — Blinn-Phong 高光的顶点着色器实现
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L6——Blinn-Phong式高光反射光照模型/US3S1L6-2——Blinn-Phong式高光反射光照模型的逐片元光照|Blinn-Phong 高光反射——逐片元]] — Blinn-Phong 高光的片元着色器实现
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L7——Blinn-Phong光照模型/US3S1L7-1——Blinn-Phong光照模型的逐顶点光照|Blinn-Phong 光照模型——逐顶点]] — Blinn-Phong = 兰伯特漫反射 + Blinn-Phong 高光（顶点）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L7——Blinn-Phong光照模型/US3S1L7-2——Blinn-Phong光照模型的逐片元光照|Blinn-Phong 光照模型——逐片元]] — Blinn-Phong = 兰伯特漫反射 + Blinn-Phong 高光（片元）
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L8——逐片元比逐顶点更光滑的原因|逐片元比逐顶点更光滑的原因]] — 插值精度差异导致的光滑度区别
- [[US3——Shader开发知识/US3S1——Shader入门-光照效果/US3S1L9——Unity内置光照计算相关函数|Unity 内置光照计算函数]] — `UnityCG.cginc` 中光照相关内置函数的用法

### 3.2 Shader 入门——纹理效果

- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L1——纹理颜色采样|纹理颜色采样]] — `tex2D` 函数采样纹理颜色
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L2——纹理相关设置|纹理相关设置]] — Wrap Mode、Filter Mode、MipMap 等纹理导入设置
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L3——纹理结合光照模型|纹理结合光照模型]] — 纹理颜色与光照计算结果混合
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L4——凹凸纹理基本概念|凹凸纹理基本概念]] — 高度纹理与法线纹理的区别与原理
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L5——法线贴图的计算方式|法线贴图的计算方式]] — 从 RGB 值反推法线方向的规则
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L6——切线空间下计算法线纹理贴图|切线空间下计算法线纹理]] — 在切线空间中使用法线贴图
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L7——世界空间下计算法线纹理贴图|世界空间下计算法线纹理]] — 在世界空间中计算法线纹理贴图
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L8——渐变纹理基本概念|渐变纹理基本概念]] — 使用渐变纹理替代漫反射计算
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L9——渐变纹理基础实现|渐变纹理基础实现]] — 渐变纹理的 Shader 基本实现
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L10——渐变纹理综合实现|渐变纹理综合实现]] — 渐变纹理结合高光的完整实现
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L11——遮罩纹理基本概念|遮罩纹理基本概念]] — 遮罩纹理控制不同区域的高光强度等属性
- [[US3——Shader开发知识/US3S2——Shader入门-纹理效果/US3S2L12——高光纹理综合实现|高光纹理综合实现]] — 遮罩纹理结合光照的完整 Shader 实现

### 3.3 Shader 入门——透明效果

- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L1——渲染顺序的重要性|渲染顺序的重要性]] — 不透明物体与半透明物体的渲染顺序规则
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L2——设置深度写入和渲染队列|深度写入与渲染队列]] — `ZWrite` 与 `Queue` 标签控制渲染顺序
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L3——设置混合命令|设置混合命令]] — `Blend` 命令控制颜色混合公式
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L4——透明度测试|透明度测试]] — `clip` 函数实现完全透明部分不渲染
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L5——透明度混合|透明度混合]] — `Blend SrcAlpha OneMinusSrcAlpha` 实现半透明混合
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L6——开启深度写入的半透明|开启深度写入的半透明]] — 解决半透明渲染深度顺序错误的问题
- [[US3——Shader开发知识/US3S3——Shader入门-透明效果/US3S3L7——双面渲染|双面渲染]] — `Cull Off` 关闭背面剔除实现双面透明确

### 3.4 渲染路径

- [[US3——Shader开发知识/US3S4——渲染路径/US3S4L1——渲染管线概述|渲染路径概述]] — 渲染路径决定光照计算的策略与流程
- [[US3——Shader开发知识/US3S4——渲染路径/US3S4L2——前向渲染路径|前向渲染路径]] — Forward Rendering 的原理与多光源处理
- [[US3——Shader开发知识/US3S4——渲染路径/US3S4L3——顶点照明渲染路径|顶点照明渲染路径]] — Vertex Lit 的简化光照计算方式
- [[US3——Shader开发知识/US3S4——渲染路径/US3S4L4——延迟渲染路径|延迟渲染路径]] — Deferred Rendering 的 G-Buffer 存储机制
- [[US3——Shader开发知识/US3S4——渲染路径/US3S4L5——渲染路径对比|渲染路径对比]] — 前向 vs 延迟渲染的优劣与适用场景

### 3.5 多种光源处理

- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L1——多种光源|多种光源]] — 平行光、点光源、聚光灯的类型与区别
- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L2——在Shader中判断光源类型|在 Shader 中判断光源类型]] — `_WorldSpaceLightPos0.w` 等判断技巧
- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L3——光照衰减|光照衰减]] — 点光源和聚光灯的衰减纹理采样
- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L4——点光源衰减计算|点光源衰减计算]] — 点光源距离衰减的计算方法
- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L5——聚光灯衰减计算|聚光灯衰减计算]] — 聚光灯角度与距离衰减的双重计算
- [[US3——Shader开发知识/US3S5——多种光源处理/US3S5L6——多种光源综合实现|多种光源综合实现]] — 在单一 Shader 中同时处理多种光源

### 3.6 阴影

- [[US3——Shader开发知识/US3S6——阴影/US3S6L1——阴影的基本原理|阴影的基本原理]] — Shadow Map 技术：从光源视角渲染深度
- [[US3——Shader开发知识/US3S6——阴影/US3S6L2——Unity中阴影的实现原理|Unity 中阴影的实现原理]] — 屏幕空间阴影映射与级联阴影映射
- [[US3——Shader开发知识/US3S6——阴影/US3S6L3——让物体投射阴影|让物体投射阴影]] — `ShadowCaster` Pass 实现阴影投射
- [[US3——Shader开发知识/US3S6——阴影/US3S6L4——让物体接收阴影|让物体接收阴影]] — `SHADOW_COORDS` / `TRANSFER_SHADOW` 接收阴影
- [[US3——Shader开发知识/US3S6——阴影/US3S6L6——光照衰减和阴影|光照衰减和阴影]] — `UNITY_LIGHT_ATTENUATION` 统一处理衰减与阴影
- [[US3——Shader开发知识/US3S6——阴影/US3S6L7——透明度测试物体阴影实现|透明度测试物体阴影]] — 带 `clip` 的物体正确投射阴影
- [[US3——Shader开发知识/US3S6——阴影/US3S6L8——透明度混合物体阴影实现|透明度混合物体阴影]] — 半透明物体强制投射不透明阴影

### 3.7 标准光照着色器

- [[US3——Shader开发知识/US3S7——标准光照着色器/US3S7L1——标准漫反射Shader|标准漫反射 Shader]] — 整合光照、阴影、衰减的完整漫反射 Shader
- [[US3——Shader开发知识/US3S7——标准光照着色器/US3S7L2——标准高光反射Shader|标准高光反射 Shader]] — 整合高光反射、阴影、衰减的完整 Shader

### 3.8 高级纹理

- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L1——立方体纹理|立方体纹理]] — Cubemap 的六面采样原理
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L2——天空盒|天空盒]] — 使用 Cubemap 实现天空盒效果
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L3——动态生成立方体纹理|动态生成立方体纹理]] — 运行时创建 Cubemap 实现动态反射
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L4——反射效果|反射效果]] — `reflect` 函数实现环境反射
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L5——折射效果|折射效果]] — `refract` 函数实现玻璃等折射效果
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L6——菲涅尔反射|菲涅尔反射]] — 菲涅尔效应：视角越平行反射越强
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L7——渲染目标纹理|渲染目标纹理]] — RenderTexture 将渲染结果存入纹理
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L8——镜面效果|镜面效果]] — RenderTexture 实现镜子效果
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L9——玻璃效果|玻璃效果]] — GrabPass 抓取屏幕图像实现玻璃折射
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L10——程序纹理|程序纹理]] — 用代码动态生成纹理而非使用贴图
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L10——CSharp代码动态生成程序纹理|C# 动态生成程序纹理]] — C# 脚本中 `Texture2D.SetPixel` 生成纹理
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L11——Shader代码动态生成程序纹理|Shader 动态生成程序纹理]] — Shader 中通过数学计算生成纹理
- [[US3——Shader开发知识/US3S8——高级纹理/US3S8L12——程序材质|程序材质]] — `Substance` 程序材质的使用

### 3.9 动态效果

- [[US3——Shader开发知识/US3S9——动态效果/US3S9L1——如何制作动态效果|如何制作动态效果]] — Shader 中利用时间变量驱动动画
- [[US3——Shader开发知识/US3S9——动态效果/US3S9L2——序列帧动画|序列帧动画]] — 随时间切换纹理 UV 实现序列帧播放
- [[US3——Shader开发知识/US3S9——动态效果/US3S9L3——滚动的背景|滚动的背景]] — UV 偏移实现背景循环滚动
- [[US3——Shader开发知识/US3S9——动态效果/US3S9L4——顶点波动效果——流动的河流|流动的河流]] — 顶点位移实现水流波动效果
- [[US3——Shader开发知识/US3S9——动态效果/US3S9L5——顶点根据摄像机位置移动-广告牌效果|广告牌效果]] — 顶点始终面向摄像机（Billboarding）
- [[US3——Shader开发知识/US3S9——动态效果/US3S9L6——顶点动画的注意事项|顶点动画的注意事项]] — 顶点动画对阴影、批处理的影响

### 3.10 屏幕后期处理效果

- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L1——网格、网格渲染器、材质、着色器等之间的关系|渲染组件之间的关系]] — Mesh-MeshRenderer-Material-Shader 的关联
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L2——C#代码修改材质参数|C# 修改材质参数]] — 脚本中动态修改 Shader 属性
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L3——屏幕后处理基本实现原理|屏幕后处理基本实现原理]] — `OnRenderImage` + `Graphics.Blit` 的模板流程
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L4——屏幕后处理基类|屏幕后处理基类]] — 继承 `PostEffectsBase` 实现后处理脚本模板
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L5——亮度、饱和度、对比度|亮度和饱和度与对比度]] — 调整屏幕颜色三要素的后处理 Shader
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L6——边缘检测|边缘检测]] — 用卷积核检测图像边缘
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L7——高斯模糊|高斯模糊]] — 高斯核卷积实现模糊效果
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L8——Bloom效果|Bloom 效果]] — 提取亮区 + 高斯模糊 + 叠加实现泛光
- [[US3——Shader开发知识/US3S10——屏幕后期处理效果/US3S10L9——基于累积缓存的运动模糊|运动模糊]] — 混合多帧累积缓存实现运动模糊

### 3.11 深度和法线纹理

- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L1——屏幕深度和法线纹理的使用|屏幕深度和法线纹理的使用]] — `_CameraDepthTexture` / `_CameraDepthNormalsTexture` 获取
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L2——深度和法线纹理背后的原理|深度和法线纹理背后的原理]] — 深度纹理存储 `Z` 值的原理
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L3——查看深度和法线纹理|查看深度和法线纹理]] — Frame Debugger 中查看深度纹理
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L4——利用深度纹理实现运动模糊效果|深度纹理实现运动模糊]] — 利用深度计算速度矢量实现运动模糊
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L5——Unity自带全局雾效|Unity 自带全局雾效]] — Unity 内置雾效的使用与参数
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3S11L6——深度纹理实现全局雾效|深度纹理实现全局雾效]] — 自己用深度纹理实现全局雾效果
- [[US3——Shader开发知识/US3S11——深度和法线纹理/US3L11L7——利用深度法线纹理实现边缘检测效果|深度法线纹理边缘检测]] — Roberts 算子 + 深度法线纹理优化边缘检测

## 四、Shader 实践知识

- [[US4——Shader实践知识/US4L1——流光效果|流光效果]] — UV 随时间偏移实现高光条纹流动
- [[US4——Shader实践知识/US4L2——模型描边效果|模型描边效果]] — 顶点法线外扩实现轮廓描边
- [[US4——Shader实践知识/US4L3——遮挡半透明效果|遮挡半透明效果]] — 被遮挡时角色变为半透明
- [[US4——Shader实践知识/US4L4——物体切割效果|物体切割效果]] — `clip` 裁剪实现物体切割显示
- [[US4——Shader实践知识/US4L5——翻页效果|翻页效果]] — 顶点变换实现书页翻动动画
- [[US4——Shader实践知识/US4L6——卡通风格渲染|卡通风格渲染]] — 色阶化漫反射 + 描边实现卡通效果
- [[US4——Shader实践知识/US4L7——素描风格渲染|素描风格渲染]] — 使用多张笔触纹理叠加实现素描风格
- [[US4——Shader实践知识/US4L8——噪声相关效果/US4L8-1——Photoshop生成噪声、渐变纹理|Photoshop 生成噪声/渐变纹理]] — 用 PS 制作噪声和渐变贴图
- [[US4——Shader实践知识/US4L8——噪声相关效果/US4L8-2——柏林噪声纹理生成工具实现|柏林噪声纹理生成工具]] — 代码生成 Perlin Noise 纹理
- [[US4——Shader实践知识/US4L8——噪声相关效果/US4L8-3——消融效果|消融效果]] — 噪声纹理控制 `clip` 实现物体消融
- [[US4——Shader实践知识/US4L8——噪声相关效果/US4L8-4——水波效果|水波效果]] — 噪声纹理扰动法线实现水面波纹
- [[US4——Shader实践知识/US4L8——噪声相关效果/US4L8-5——噪声雾效|噪声雾效]] — 噪声纹理驱动的不均匀雾效果

## 五、Shader 进阶知识

### 5.1 自定义材质面板

- [[US5——Shader进阶知识/US5L1——ShaderGUI类|ShaderGUI 类]] — 自定义材质检视面板的基类
- [[US5——Shader进阶知识/US5L2——MaterialPropertyDrawer类|MaterialPropertyDrawer 类]] — 自定义属性绘制器的编写
- [[US5——Shader进阶知识/US5L3——Shader变体和关键字|Shader 变体和关键字]] — `#pragma multi_compile` / `shader_feature` 生成变体
- [[US5——Shader进阶知识/US5L4——ToggleDrawer|ToggleDrawer]] — `[Toggle]` 属性绘制器实现开关
- [[US5——Shader进阶知识/US5L5——EnumDrawer和KeywordEnumDrawer|EnumDrawer 和 KeywordEnumDrawer]] — `[Enum]` 枚举下拉选择器
- [[US5——Shader进阶知识/US5L6——PowerSliderDrawer和IntRangeDrawer|PowerSliderDrawer 和 IntRangeDrawer]] — 非线性滑块与整数范围控件
- [[US5——Shader进阶知识/US5L7——属性的特性|属性的特性]] — `[HideInInspector]` `[NoScaleOffset]` 等特性

### 5.2 帧调试器

- [[US5——Shader进阶知识/US5L8——帧调试器 Frame Debugger|帧调试器]] — Frame Debugger 逐 DrawCall 分析渲染流程

### 5.3 表面着色器

- [[US5——Shader进阶知识/US5L9——表面着色器|表面着色器概述]] — `#pragma surface` 简化 Shader 编写的原理
- [[US5——Shader进阶知识/US5L10——表面着色器编译指令|表面着色器编译指令]] — `Standard` / `Lambert` / `BlinnPhong` 等光照模型指令
- [[US5——Shader进阶知识/US5L11——表面着色器结构体|表面着色器结构体]] — `Input` / `SurfaceOutput` / `SurfaceOutputStandard` 结构体
- [[US5——Shader进阶知识/US5L12——表面着色器使用法线贴图|表面着色器使用法线贴图]] — `Input` 中声明法线纹理字段
- [[US5——Shader进阶知识/US5L13——表面着色器实现顶点膨胀|表面着色器实现顶点膨胀]] — `vertex:vert` 修改顶点实现膨胀效果
- [[US5——Shader进阶知识/US5L14——表面着色器实现动态液体|表面着色器实现动态液体]] — 顶点动画实现液面波动
