---
title: U3——Unity核心系列
date: 2023-07-26T01:07:30Z
tags:
  - Unity
  - 核心
aliases:
  - U3
  - Unity核心
---

# U3——Unity核心系列

> Unity 四部曲第三部分，系列代号 **U3**，前置要求：学完 U2 基础系列。本系列学习 2D 开发（Sprite、2D 物理、SpriteShape、Tilemap）、动画系统（Animation/Animator/2D 骨骼/3D 动画）、模型导入、角色控制器和导航寻路等内容。

---

## 一、模型制作与图片导入

- [[U3L1——认识模型的制作流程|认识模型的制作流程]] — 建模、贴图、绑定骨骼动画等美术工种的制作流程
- [[U3L2——图片导入概述|图片导入概述]] — Unity 支持的图片格式与导入基础设置
- [[U3L2——图片导入概述/U3L2-1——参数设置—纹理类型|纹理类型设置]] — `Texture Type` 设置：Default、Normal Map、Sprite、Cursor 等
- [[U3L2——图片导入概述/U3L2-2——参数设置—纹理形状|纹理形状设置]] — `Texture Shape` 设置：2D、Cube、3D 等
- [[U3L2——图片导入概述/U3L2-3——参数设置—高级设置|高级设置]] — 纹理尺寸规则、读写规则、MipMap 相关设置
- [[U3L2——图片导入概述/U3L2-4——参数设置—平铺拉伸|平铺拉伸设置]] — `Wrap Mode`（Repeat/Clamp）和 `Filter Mode` 设置
- [[U3L2——图片导入概述/U3L2-5——参数设置—平台设置|平台设置]] — 不同平台纹理打包时的尺寸、格式、压缩方式（**非常重要**）

## 二、Sprite 精灵

- [[U3L3——Sprite Editor|Sprite Editor 概述]] — 精灵图片编辑器，切割精灵图集
- [[U3L3——Sprite Editor/U3L3-1——Single图片编辑|Single 图片编辑]] — 单张图片的精灵边框、中心点、名称编辑
- [[U3L3——Sprite Editor/U3L3-2——Multiple图集元素分割|Multiple 图集元素分割]] — 自动/手动分割图集为多个精灵元素
- [[U3L3——Sprite Editor/U3L3-3——Polygon多边形编辑|Polygon 多边形编辑]] — 多边形精灵的轮廓编辑与调试
- [[U3L4——Sprite Renderer|Sprite Renderer]] — `Sprite Renderer` 组件渲染 Sprite 精灵，设置颜色、材质、排序层
- [[U3L5——Sprite Creator|Sprite Creator]] — 在 Unity 中快速创建简单的占位精灵图形
- [[U3L6——Sprite Mask|Sprite Mask]] — `Sprite Mask` 遮罩精灵实现可见区域裁剪效果
- [[U3L7——Sorting Group|Sorting Group]] — `Sorting Group` 对多个精灵分组排序，统一控制渲染顺序
- [[U3L8——Sprite Atlas 精灵图集制作|Sprite Atlas 精灵图集制作]] — `Sprite Atlas` 将多个精灵打包为图集，减少 Draw Call

## 三、2D 物理系统

- [[U3L9——2D物理系统|2D 物理系统概述]] — 与 3D 物理系统对比，学习 2D 物理基础知识
- [[U3L9——2D物理系统/U3L9-1——2D物理系统之刚体|2D 物理系统之刚体]] — `Rigidbody2D` 组件的重力、质量、模拟物理效果
- [[U3L9——2D物理系统/U3L9-2——2D物理系统之碰撞器|2D 物理系统之碰撞器]] — `Collider2D` 各种 2D 碰撞器形状与参数
- [[U3L9——2D物理系统/U3L9-3——2D物理系统之物理材质|2D 物理系统之物理材质]] — `PhysicsMaterial2D` 设置摩擦力与弹力
- [[U3L9——2D物理系统/U3L9-4——2D物理系统之恒定力|2D 物理系统之恒定力]] — `ConstantForce2D` 施加持续力到 2D 物体
- [[U3L9——2D物理系统/U3L9-5——2D物理系统之效应器|2D 物理系统之效应器]] — 各种 `Effector2D` 产生浮力、吸引力、传送带等特殊物理效果

## 四、SpriteShape 与 Tilemap

### SpriteShape

- [[U3L10——Sprite Shape Profile 精灵形状概述文件|Sprite Shape Profile]] — 精灵形状概述文件，定义 SpriteShape 使用的精灵和填充规则
- [[U3L11——Sprite Shape Renderer & Sprite Shape Controller|Sprite Shape 渲染器与控制器]] — 控制材质、颜色、碰撞、编辑样条曲线

### Tilemap 瓦片地图

- [[U3L12——Tilemap瓦片地图|Tilemap 瓦片地图概述]] — Unity 2017 新增的功能，用于快速构建 2D 关卡地形
- [[U3L12——Tilemap瓦片地图/U3L12-1——瓦片资源|瓦片资源]] — 从 PackageManager 引入 Tilemap 包，创建瓦片资源
- [[U3L12——Tilemap瓦片地图/U3L12-2——Tile Palette瓦片调色器窗口使用|Tile Palette 调色器窗口]] — `Tile Palette` 窗口创建瓦片调色板、选择笔刷绘制地图
- [[U3L12——Tilemap瓦片地图/U3L12-3——瓦片地图关键脚本和碰撞器|瓦片地图关键脚本和碰撞器]] — `Grid` `Tilemap` `TilemapRenderer` 和瓦片碰撞器配置
- [[U3L12——Tilemap瓦片地图/U3L12-4——官方拓展包导入|官方拓展包导入]] — 从 GitHub 下载 2d-extras 拓展包
- [[U3L12——Tilemap瓦片地图/U3L12-5——官方拓展包—新增瓦片类型|官方拓展包—新增瓦片类型]] — 动画瓦片、规则瓦片、随机瓦片、管道瓦片等
- [[U3L12——Tilemap瓦片地图/U3L12-6——官方拓展包—新增笔刷类型|官方拓展包—新增笔刷类型]] — 预制体笔刷、随机笔刷、坐标笔刷等新笔刷
- [[U3L12——Tilemap瓦片地图/U3L12-7——Tilemap代码控制相关|Tilemap 代码控制相关]] — 脚本创建/修改/删除瓦片，获取瓦片信息等

## 五、动画基础

- [[U3L13——Animation动画窗口|Animation 动画窗口概述]] — `Animation` 窗口录制关键帧动画
- [[U3L13——Animation动画窗口/U3L13-2——创建编辑Animation动画|创建编辑 Animation 动画]] — 选中对象创建动画剪辑、添加属性关键帧、编辑动画曲线
- [[U3L13——Animation动画窗口/U3L13-1——代码控制动画（老动画系统）|代码控制动画（老动画系统）]] — `Animation.Play()` `Animation.Stop()` 等老动画系统脚本控制
- [[U3L14——Animator动画状态机|Animator 动画状态机概述]] — 有限状态机概念与 `Animator` 组件
- [[U3L14——Animator动画状态机/U3L14-1——有限状态机|有限状态机]] — FSM 概念：状态、条件、转移，动画状态机的理论基础
- [[U3L14——Animator动画状态机/U3L14-2——Animator Controller动画控制器（状态机）|Animator Controller 动画控制器]] — 创建状态机，添加状态、设置过渡条件、状态行为脚本
- [[U3L14——Animator动画状态机/U3L14-3——代码控制动画状态机切换|代码控制动画状态机切换]] — `Animator` 组件 `SetFloat` `SetBool` `SetTrigger` 控制状态切换

## 六、2D 动画

- [[U3L15——2D序列帧动画|2D 序列帧动画]] — 序列帧图片循环播放实现 2D 手绘动画效果
- [[U3L16——2D骨骼动画|2D 骨骼动画概述]] — 对比序列帧动画，2D 骨骼动画通过骨骼绑定实现动画
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation|2D Animation 概述]] — Unity 官方 2D 骨骼动画工具，导入与基本使用
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation/U3L16-1-a——2D Animation单张图片编辑|2D Animation 单张图片编辑]] — Skinning Editor 面板，骨骼创建、权重绘制
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation/U3L16-1-b——2D Animation图集骨骼编辑|2D Animation 图集骨骼编辑]] — 图集模式下设置骨骼，各部分独立绑定
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation/U3L16-1-c——2D Animation Psb图集编辑|2D Animation Psb 图集编辑]] — PSB 文件（Photoshop Big）的导入、骨骼编辑与动画制作
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation/U3L16-1-d——2D Animation 反向动力学IK|2D Animation 反向动力学 IK]] — IK 原理，子骨骼控制父骨骼，实现角色随目标移动
- [[U3L16——2D骨骼动画/U3L16-1——2D Animation/U3L16-1-e——2D Animation 换装|2D Animation 换装]] — 同一文件/不同文件两种换装方案，Sprite Library 资源管理
- [[U3L16——2D骨骼动画/U3L16-2——Spine|Spine 概述]] — 收费的跨平台 2D 骨骼动画制作工具
- [[U3L16——2D骨骼动画/U3L16-2——Spine/U3L16-2-a——Spine骨骼动画使用|Spine 骨骼动画使用]] — Spine 导出 .json、.atlas、.png 三个文件导入 Unity 使用
- [[U3L16——2D骨骼动画/U3L16-2——Spine/U3L16-2-b——Spine骨骼动画参数相关|Spine 骨骼动画参数相关]] — 骨骼数据文件、动画切换参数设置
- [[U3L16——2D骨骼动画/U3L16-2——Spine/U3L16-2-c——Spine骨骼动画代码相关|Spine 骨骼动画代码相关]] — 脚本控制 Spine 动画播放、切换、混合

## 七、模型导入设置

- [[U3L17——模型导入相关设置|模型导入相关设置概述]] — Unity 支持的模型格式：.fbx .obj .dae .3ds .dxf 等
- [[U3L17——模型导入相关设置/U3L17-1——Model模型页签|Model 模型页签]] — 模型比例、网格压缩、法线/切线导入、摄像机和光源设置
- [[U3L17——模型导入相关设置/U3L17-2——Rig操纵页签|Rig 操纵（骨骼）页签]] — Animation Type 设置：Generic、Humanoid、Legacy
- [[U3L17——模型导入相关设置/U3L17-3——Animation动画页签|Animation 动画页签概述]]
- [[U3L17——模型导入相关设置/U3L17-3——Animation动画页签/U3L17-3-a——基础信息设置|动画切片基础信息设置]] — 包含动画与不含动画的模型的基础设置差异
- [[U3L17——模型导入相关设置/U3L17-3——Animation动画页签/U3L17-3-b——动画剪辑属性基本设置|动画剪辑属性基本设置]] — 动画剪辑的循环、速度、起始帧等基础属性
- [[U3L17——模型导入相关设置/U3L17-3——Animation动画页签/U3L17-3-c——动画剪辑属性其它设置|动画剪辑属性其它设置]] — Curves 曲线、Events 事件、Mask 遮罩、Motion 运动等
- [[U3L17——模型导入相关设置/U3L17-3——Animation动画页签/U3L17-3-d——预览窗口|动画预览窗口]] — 预览动画播放、切换动画剪辑、控制播放速度
- [[U3L17——模型导入相关设置/U3L17-4——Materials材质纹理页签|Materials 材质纹理页签]] — Material Creation Mode 材质创建模式、纹理搜索与提取

## 八、3D 动画

- [[U3L18——3D动画相关|3D 动画相关概述]] — 大量涉及 `Animator`，需先掌握 U3L14 动画状态机
- [[U3L18——3D动画相关/U3L18-1——3D动画的使用|3D 动画的使用]] — 模型拖入场景，配置 `Animator` 组件与 Controller
- [[U3L18——3D动画相关/U3L18-2——动画分层和遮罩|动画分层和遮罩]] — `Animation Layers` 分层播放，`Avatar Mask` 遮罩限制骨骼影响
- [[U3L18——3D动画相关/U3L18-3——动画1D混合|动画 1D 混合]] — `Blend Tree` 用一个参数在两个动画间混合过渡
- [[U3L18——3D动画相关/U3L18-4——动画2D混合|动画 2D 混合]] — 用两个参数在多个动画间二维平面混合过渡
- [[U3L18——3D动画相关/U3L18-5——动画子状态机|动画子状态机]] — 在一个状态机内部嵌套另一个状态机，用于组织复杂动画逻辑
- [[U3L18——3D动画相关/U3L18-6——动画IK控制|动画 IK 控制]] — `SetIKPosition` `SetIKRotation` 脚本控制反向动力学
- [[U3L18——3D动画相关/U3L18-7——动作目标匹配|动作目标匹配]] — `MatchTarget` 让角色动画中某身体部位匹配目标位置
- [[U3L18——3D动画相关/U3L18-8——Statemachinebehaviour 状态机行为脚本|Statemachinebehaviour 状态机行为脚本]] — 状态机行为脚本，在状态进入/退出/更新时执行逻辑
- [[U3L18——3D动画相关/U3L18-9——状态机复用|状态机复用]] — 利用 `AnimatorOverrideController` 复用动画状态机结构

## 九、角色控制器与导航寻路

- [[U3L19——角色控制器|角色控制器]] — `CharacterController` 组件使角色受碰撞限制但不被刚体牵制，`Move` 与 `SimpleMove`
- [[U3L20——导航寻路系统|导航寻路系统概述]] — Unity 导航寻路系统，让角色自动寻路并避开障碍物
- [[U3L20——导航寻路系统/U3L20-1——导航网格的生成(NavMesh)|导航网格的生成 (NavMesh)]] — 地形准备、静态标记、`Navigation` 窗口烘焙导航网格
- [[U3L20——导航寻路系统/U3L20-2——导航网格寻路组件(NavMesh Agent)|导航网格寻路组件 (NavMesh Agent)]] — `NavMeshAgent` 组件属性：Speed、Radius、Height 等，`SetDestination` 寻路
- [[U3L20——导航寻路系统/U3L20-3——导航网格外连接组件(Off-Mesh Link)|导航网格外连接组件 (Off-Mesh Link)]] — `OffMeshLink` 创建不连续网格间的连接（跳跃、传送等）
- [[U3L20——导航寻路系统/U3L20-4——导航网格动态障碍物组件(NavMesh Obstacle)|导航网格动态障碍组件 (NavMesh Obstacle)]] — `NavMeshObstacle` 动态切割导航网格，实现可破坏门的阻挡效果

---

本系列配套系列

- [[UG——UI系统笔记|UG3——UGUI系列]]
- [[UD——Unity数据持久化笔记|UD3——JSON系列]]
