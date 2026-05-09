---
title: U1——Unity入门系列
date: 2023-07-12T21:07:00Z
tags:
  - Unity
  - 入门
aliases:
  - U1
  - Unity入门
---

# U1——Unity入门系列

> Unity 四部曲第一部分，系列代号 **U1**，前置要求：学完 C# 四部曲。本系列学习环境搭建、界面基础、脚本基础、主要组件 API 与核心系统等内容。学完本系列后应能使用 Unity 编辑器进行基本的游戏开发。

---

## 一、Unity 环境/界面/工作原理

- [[U1L0——Unity环境，界面及工作原理/U1L0-1——Unity环境搭建|Unity环境搭建]] — 游戏引擎概念、Unity 软件下载安装、新建工程与工程文件夹
- [[U1L0——Unity环境，界面及工作原理/U1L0-2——Unity界面基础|Unity界面基础]] — Scene、Hierarchy、Game、Project、Inspector、Console 六大窗口介绍
- [[U1L0——Unity环境，界面及工作原理/U1L0-3——Unity工作原理|Unity工作原理]] — 反射机制和游戏场景、预设体与资源包的导入导出

## 二、Unity 脚本基础

- [[U1L1——Unity脚本基本规则|Unity脚本基本规则]] — 脚本创建规则、命名规范、`MonoBehaviour` 继承与 Visual Studio 关联
- [[U1L2——生命周期函数|生命周期函数]] — `Awake` `Start` `Update` `FixedUpdate` `LateUpdate` 等执行顺序
- [[U1L3——Inspector窗口可编辑变量|Inspector窗口可编辑变量]] — `public` `[SerializeField]` `[HideInInspector]` 控制变量在 Inspector 显示
- [[U1L4——MonoBehaviour的重要内容|MonoBehaviour的重要内容]] — `enabled` `gameObject` `tag` `name` `GetComponent` 等重要成员

## 三、主要组件与 API

### GameObject 与 Time

- [[U1L5——最小单位GameObject|GameObject]] — GameObject 是 Unity 最重要的概念，所有对象的最小单位，添加属性后成为角色/环境/特效
- [[U1L6——时间相关Time|Time]] — `deltaTime` `timeScale` 控制游戏中的位移、计时与时间暂停

### Transform 变换

- [[U1L7——变换相关Transform/U1L7-1——Vector3基础|Vector3基础]] — `Vector3` 结构体，表示三维坐标点或向量，构造方法、成员变量与基本计算
- [[U1L7——变换相关Transform/U1L7-2——位置与位移|位置与位移]] — `position` `Translate` 控制对象的世界坐标与局部坐标移动
- [[U1L7——变换相关Transform/U1L7-3——角度与旋转|角度与旋转]] — `eulerAngles` `rotation` `Rotate` 控制世界角度、局部角度、自转与公转
- [[U1L7——变换相关Transform/U1L7-4——缩放与看向|缩放与看向]] — `localScale` `LookAt` 控制对象缩放与朝向目标
- [[U1L7——变换相关Transform/U1L7-5——父子关系|父子关系]] — `SetParent` `Find` `childCount` 等父子对象操作
- [[U1L7——变换相关Transform/U1L7-6——坐标转换|坐标转换]] — `TransformPoint` `InverseTransformPoint` 世界坐标与本地坐标互转

### Input 输入

- [[U1L8——Input输入相关|Input输入相关]] — `Input` 类获取键盘 `GetAxis`、鼠标 `GetMouseButton`、触摸等输入

### Screen 屏幕

- [[U1L9——Screen屏幕相关|Screen屏幕相关]] — `Screen.width` `Screen.height` 屏幕分辨率、休眠、窗口模式设置

### Camera 摄像机

- [[U1L10——Camera摄像机相关/U1L10-1——Camera可编辑参数相关|Camera可编辑参数]] — Camera 组件参数：Clear Flags、Culling Mask、Projection、Field of View 等
- [[U1L10——Camera摄像机相关/U1L10-2——Camera代码相关|Camera代码相关]] — 脚本控制摄像机移动、射线 `ScreenPointToRay` 等

### 光源系统

- [[U1L11——光源组件|光源组件]] — `Light` 组件类型：Directional、Point、Spot、Area 及其参数
- [[U1L12——光面板相关基础|光面板相关基础]] — `Lighting` 窗口环境设置、天空盒、雾效、光照贴图等

### 物理系统

- [[U1L13——物理系统碰撞体相关/U1L13-1——物理系统之刚体|物理系统之刚体]] — `Rigidbody` 组件使对象响应重力与力，控制质量、阻力、角阻力等参数
- [[U1L13——物理系统碰撞体相关/U1L13-2——物理系统之碰撞器|物理系统之碰撞器]] — `Collider` 各种形状碰撞器：Box、Sphere、Capsule、Mesh 及其参数
- [[U1L13——物理系统碰撞体相关/U1L13-3——物理系统之物理材质|物理系统之物理材质]] — `Physic Material` 设置碰撞摩擦力和反弹效果
- [[U1L13——物理系统碰撞体相关/U1L13-4——物理系统之碰撞检测函数|物理系统之碰撞检测函数]] — `OnCollisionEnter` `OnTriggerEnter` 等碰撞/触发检测回调
- [[U1L13——物理系统碰撞体相关/U1L13-5——物理系统之刚体加力|物理系统之刚体加力]] — `AddForce` `AddTorque` 施加力和扭矩推动物体运动

### 音效系统

- [[U1L14——音效系统相关/U1L14-1——音效文件导入|音效文件导入]] — mp3、wav、ogg、aiff 格式导入与 Audio Clip 音频剪辑
- [[U1L14——音效系统相关/U1L14-2——音频源和音频监听脚本|音频源和音频监听器]] — `AudioSource` 播放音频剪辑，`AudioListener` 接收音频输出
- [[U1L14——音效系统相关/U1L14-3——代码控制音频源|代码控制音频源]] — 脚本控制 `Play()` `Pause()` `Stop()` 及音量、音调等属性
- [[U1L14——音效系统相关/U1L14-4——麦克风输入相关|麦克风输入相关]] — `Microphone` 类访问电脑麦克风进行录音

## 四、实践必备知识点

- [[U1SL1——场景切换和退出游戏|场景切换和退出游戏]] — `SceneManager.LoadScene` 切换场景、`Application.Quit` 退出游戏
- [[U1SL2——设置鼠标|设置鼠标]] — `Cursor.visible` 隐藏/显示鼠标、`Cursor.lockState` 锁定光标
- [[U1SL3——Unity的随机数和委托|Unity的随机数和委托]] — `UnityEngine.Random` 类生成随机数、C# 委托 `delegate` 基础

---

本系列配套

- [[UG——UI系统笔记|UG1——IMGUI系列]]
- [[UD——Unity数据持久化笔记|UD1——PlayerPrefs系列]]
