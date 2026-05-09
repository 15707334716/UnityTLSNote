---
title: UP——Unity性能优化笔记
date: 2025-08-06T12:55:21Z
tags:
  - Unity
  - 性能优化
aliases:
  - UP
  - Unity性能优化
---

# UP——Unity性能优化笔记

> Unity 性能优化专题笔记，系列代号 **UP**，前置知识：C#、Unity 基础、UI 开发。

学习路线为定位问题 --> 分析问题 --> 解决问题。覆盖 Unity Profiler 工具、CPU/GPU 性能优化、内存管理与资源优化等内容。

---

## 一、Unity 性能分析工具

- [[UPL1——Unity 性能分析工具|Unity 性能分析工具]] — 性能优化工具的整体概述与选用指南

### 1.1 Unity Profiler

- [[UPL2——Unity Profiler/UPL2-1——顶部页签|Profiler 顶部页签]] — Profiler 窗口的录制模式、目标设备选择
- [[UPL2——Unity Profiler/UPL2-2——CPU Usage 模块|CPU Usage 模块]] — CPU 各任务耗时分析，定位瓶颈函数
- [[UPL2——Unity Profiler/UPL2-3——GPU Usage 模块|GPU Usage 模块]] — GPU 渲染耗时分析，判断 GPU 瓶颈
- [[UPL2——Unity Profiler/UPL2-4——Rendering 模块|Rendering 模块]] — 渲染统计：DrawCall、三角形数、SetPass 等
- [[UPL2——Unity Profiler/UPL2-5——Memory 模块|Memory 模块]] — 内存分配追踪，分析各类型内存占用
- [[UPL2——Unity Profiler/UPL2-6——Memory Profiler Package|Memory Profiler Package]] — 增强型内存分析工具包使用
- [[UPL2——Unity Profiler/UPL2-7——Audio 模块|Audio 模块]] — 音频资源的 CPU/内存消耗分析
- [[UPL2——Unity Profiler/UPL2-8——Video 模块|Video 模块]] — 视频播放的 CPU/内存消耗分析
- [[UPL2——Unity Profiler/UPL2-9——Physics 模块|Physics 模块]] — 3D 物理引擎的 CPU 耗时分析
- [[UPL2——Unity Profiler/UPL2-10——Physics (2D) 模块|Physics 2D 模块]] — 2D 物理引擎的性能数据分析
- [[UPL2——Unity Profiler/UPL2-11——UI 和 UI Details 模块|UI 和 UI Details 模块]] — UI 重建、Canvas 批处理等 UI 性能分析
- [[UPL2——Unity Profiler/UPL2-12——Realtime GI 模块|Realtime GI 模块]] — 实时全局光照的烘焙与计算开销
- [[UPL2——Unity Profiler/UPL2-13——Virtual Texturing 模块|Virtual Texturing 模块]] — 虚拟纹理的贴图加载性能分析
- [[UPL2——Unity Profiler/UPL2-14——File Access 模块|File Access 模块]] — 文件读写访问的耗时与频率分析
- [[UPL2——Unity Profiler/UPL2-15——Asset Loading 模块|Asset Loading 模块]] — 资源加载耗时、异步加载状态分析

### 1.2 Profiler 脚本控制

- [[UPL3——Unity Profiler 脚本控制|Profiler 脚本控制]] — 通过 `Profiler.BeginSample/EndSample` 代码级性能标记

## 二、CPU 性能优化

### 2.1 Unity 机制相关问题

- [[UPL4——Unity 机制可能带来的问题/UPL4-1——脚本挂载问题|脚本挂载问题]] — 冗余脚本组件对 CPU 的隐性消耗
- [[UPL4——Unity 机制可能带来的问题/UPL4-2——生命周期函数的问题|生命周期函数的问题]] — 空 `Update`/`LateUpdate` 的开销与规避
- [[UPL4——Unity 机制可能带来的问题/UPL4-3——Debug 的性能消耗|Debug 的性能消耗]] — `Debug.Log` 在生产环境的昂贵开销
- [[UPL4——Unity 机制可能带来的问题/UPL4-4——垂直同步带来的等待问题|垂直同步带来的等待问题]] — VSync 导致的帧等待与时序影响
- [[UPL4——Unity 机制可能带来的问题/UPL4-4——排除其他应用程序带来的问题|排除其他应用程序带来的问题]] — 外部程序对 Unity 性能的干扰排查

### 2.2 脚本性能优化

- [[UPL5——脚本性能优化/UPL5-1——计时判断代码执行效率|计时判断代码执行效率]] — `Stopwatch` 等工具精确测量代码执行时间
- [[UPL5——脚本性能优化/UPL5-2——脚本获取相关|脚本获取相关]] — `GetComponent` 缓存的必要性及优化策略
- [[UPL5——脚本性能优化/UPL5-3——Update 相关|Update 相关]] — 降低 `Update` 频率、按需更新的优化手段
- [[UPL5——脚本性能优化/UPL5-4——协程相关|协程相关]] — 协程的 GC 分配与合理使用时机
- [[UPL5——脚本性能优化/UPL5-5——延迟执行函数相关|延迟执行函数相关]] — `Invoke`/`InvokeRepeating` 的性能考量
- [[UPL5——脚本性能优化/UPL5-6——本机-托管的桥接|本机-托管的桥接]] — IL2CPP 下托管代码与本机代码的交互开销
- [[UPL5——脚本性能优化/UPL5-7——GameObject 优化建议|GameObject 优化建议]] — `SetActive`、空引用判断等对象操作优化
- [[UPL5——脚本性能优化/UPL5-8——Transform 相关|Transform 相关]] — `Transform` 频繁修改的优化与缓存
- [[UPL5——脚本性能优化/UPL5-9——容器选择|容器选择]] — `List`/`Dictionary`/`Array` 等容器的性能对比
- [[UPL5——脚本性能优化/UPL5-10——复杂计算结果缓存|复杂计算结果缓存]] — 计算结果的缓存复用，避免重复运算
- [[UPL5——脚本性能优化/UPL5-11——禁用未使用的脚本和对象|禁用未使用的脚本和对象]] — 减少不必要组件的激活开销
- [[UPL5——脚本性能优化/UPL5-12——资源加载（反序列化）优化和预渲染|资源加载优化和预渲染]] — 异步加载和预渲染减少卡顿

### 2.3 图形渲染优化（CPU 侧）

- [[UPL6——图形渲染优化/UPL6-1——DrawCall|DrawCall]] — DrawCall 的概念与 CPU 侧的提交开销
- [[UPL6——图形渲染优化/UPL6-2——动态批处理|动态批处理]] — Dynamic Batching 的条件与限制
- [[UPL6——图形渲染优化/UPL6-3——静态批处理|静态批处理]] — Static Batching 的标记与内存代价
- [[UPL6——图形渲染优化/UPL6-4——GPU Instancing|GPU Instancing]] — 同模型同材质实例化的 GPU 侧合批
- [[UPL6——图形渲染优化/UPL6-5——SRP Batcher|SRP Batcher]] — 可编程渲染管线下的高效批处理
- [[UPL6——图形渲染优化/UPL6-6——DrawCall 优化方案对比|DrawCall 优化方案对比]] — 各合批方案的适用场景与效果对比
- [[UPL6——图形渲染优化/UPL6-7——手动合并网格|手动合并网格]] — `Mesh.CombineMeshes` 手动合并减少 DrawCall

### 2.4 物理引擎优化

- [[UPL7——物理引擎相关/UPL7-1——Physics Debugger|Physics Debugger]] — 可视化物碰撞体辅助分析物理性能
- [[UPL7——物理引擎相关/UPL7-2——时间步长和最大允许时间步长|时间步长和最大允许时间步长]] — `Fixed Timestep` 与 `Maximum Allowed Timestep` 调节
- [[UPL7——物理引擎相关/UPL7-3——碰撞层矩阵|碰撞层矩阵]] — 通过 Layer Collision Matrix 减少不必要的碰撞检测
- [[UPL7——物理引擎相关/UPL7-4——物理系统基础设置|物理系统基础设置]] — `Physics Settings` 中各参数对性能的影响
- [[UPL7——物理引擎相关/UPL7-5——碰撞体缩放，位置，质量|碰撞体缩放/位置/质量]] — 碰撞体属性对物理计算的影响
- [[UPL7——物理引擎相关/UPL7-6——避免复杂碰撞体类型|避免复杂碰撞体类型]] — 优先使用 Box/Sphere/Capsule 而非 MeshCollider
- [[UPL7——物理引擎相关/UPL7-7——刚体相关|刚体相关]] — `Rigidbody` 的休眠、插值等性能参数
- [[UPL7——物理引擎相关/UPL7-8——碰撞检测相关|碰撞检测相关]] — 合理选择 Discrete/Continuous 检测模式

## 三、GPU 性能优化

- [[UPL8——影响 GPU 性能的主要因素|影响 GPU 性能的主要因素]] — 带宽、填充率、Shader 复杂度等 GPU 瓶颈概述

### 3.1 增强渲染性能

- [[UPL9——增强渲染性能/UPL9-1——GPU Skinning|GPU Skinning]] — 将骨骼蒙皮计算从 CPU 移至 GPU
- [[UPL9——增强渲染性能/UPL9-2——降低几何复杂度|降低几何复杂度]] — 减少模型面数、顶点数的优化思路
- [[UPL9——增强渲染性能/UPL9-3——LOD|LOD]] — 多层次细节模型，远处用低模节省性能
- [[UPL9——增强渲染性能/UPL9-4——遮挡剔除|遮挡剔除]] — Occlusion Culling 剔除不可见物体的渲染
- [[UPL9——增强渲染性能/UPL9-5——减少曲面细分|减少曲面细分]] — 控制 Tessellation 的细分强度
- [[UPL9——增强渲染性能/UPL9-6——优化 UI 系统|优化 UI 系统]] — UI Canvas 重建、Raycaster 等 GPU 侧优化
- [[UPL9——增强渲染性能/UPL9-7——优化粒子系统|优化粒子系统]] — 减少粒子数、简化 Shader、控制 Overdraw
- [[UPL9——增强渲染性能/UPL9-8——着色器优化|着色器优化]] — Shader 代码级优化的一般原则
- [[UPL9——增强渲染性能/UPL9-9——降低 Shader 计算量|降低 Shader 计算量]] — 简化数学计算、减少不必要的运算
- [[UPL9——增强渲染性能/UPL9-10——减少 Shader 采样开销|减少 Shader 采样开销]] — 合并纹理、降低采样次数
- [[UPL9——增强渲染性能/UPL9-11——降低 Shader 填充率压力|降低 Shader 填充率压力]] — 减少 Overdraw、控制半透明渲染面积
- [[UPL9——增强渲染性能/UPL9-12——阴影质量|阴影质量]] — 阴影分辨率、距离、级联等设置权衡
- [[UPL9——增强渲染性能/UPL9-13——光照烘焙|光照烘焙]] — 静态光照烘焙为 Lightmap 减少实时光照开销
- [[UPL9——增强渲染性能/UPL9-14——光照探针|光照探针]] — Light Probe 为动态物体提供烘焙光照信息
- [[UPL9——增强渲染性能/UPL9-15——反射探针|反射探针]] — Reflection Probe 优化反射效果的渲染开销
- [[UPL9——增强渲染性能/UPL9-16——善用 GPU 并行特性|善用 GPU 并行特性]] — 理解 GPU 并行架构以优化渲染管线
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-a——多个入口函数|Compute Shader 多入口函数]] — `kernel` 与 `#pragma kernel` 定义多个计算入口
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-b——数据类型|Compute Shader 数据类型]] — 支持的数据类型及与 C# 的对应关系
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-c——数据输入规则|Compute Shader 数据输入规则]] — StructuredBuffer/RWStructuredBuffer 等读写约定
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-d——组内线程数量|组内线程数量]] — `numthreads` 与线程组大小的设置原则
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-e——参数的系统语义|参数的系统语义]] — `SV_DispatchThreadID` 等系统语义的使用
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-f——获取 GPU 数据|获取 GPU 数据]] — `GetData`/`SetData` 在 GPU 与 CPU 间传输数据
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-g——Compute Shader 常用 API|Compute Shader 常用 API]] — `Dispatch`、`SetBuffer` 等核心 API 介绍
- [[UPL9——增强渲染性能/UPL9-17——Compute Shader/UPL9-17-h——应用场景|Compute Shader 应用场景]] — 粒子系统、布料模拟等 GPU 计算实践
- [[UPL9——增强渲染性能/UPL9-18——优化移动端渲染性能|优化移动端渲染性能]] — 移动平台 GPU 的特殊优化策略

## 四、内存优化

### 4.1 资源优化

- [[UPL10——资源优化/UPL10-1——音频资源优化|音频资源优化]] — 压缩格式、加载方式与播放策略优化
- [[UPL10——资源优化/UPL10-2——视频资源优化|视频资源优化]] — 视频编码、分辨率与流式加载策略
- [[UPL10——资源优化/UPL10-3——纹理资源优化|纹理资源优化]] — 尺寸、格式、Mipmap、Read/Write 设置
- [[UPL10——资源优化/UPL10-4——网格与动画资源优化|网格与动画资源优化]] — 顶点数据压缩、动画压缩与剔除
- [[UPL10——资源优化/UPL10-5——材质与Shader资源优化|材质与 Shader 资源优化]] — 材质实例化、Shader 变体管理
- [[UPL10——资源优化/UPL10-6——AB包和Resources资源优化|AB 包和 Resources 资源优化]] — 依赖冗余、Resources 文件夹的内存占用

### 4.2 内存管理

- [[UPL11——内存管理|内存管理]] — GC 触发时机、对象池、引用管理及内存泄漏排查
