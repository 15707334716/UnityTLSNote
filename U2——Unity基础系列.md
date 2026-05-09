---
title: U2——Unity基础系列
date: 2023-07-12T21:09:13Z
tags:
  - Unity
  - 基础
aliases:
  - U2
  - Unity基础
---

# U2——Unity基础系列

> Unity 四部曲第二部分，系列代号 **U2**，前置要求：学完 U1 入门系列。本系列学习 3D 数学基础（向量、四元数）、协程、资源加载与场景切换、物理射线检测等内容。学完本系列后应能掌握 Unity 中级开发的核心技能。

---

## 一、3D 数学基础

### Mathf

- [[U2L1——Mathf|Mathf]] — `Mathf` 是 Unity 的数学工具类，涵盖 `Abs` `Clamp` `Lerp` `Pow` 等常用方法
- [[U2L2——Mathf三角函数|Mathf三角函数]] — `Sin` `Cos` `Tan` `Asin` `Acos` `Atan` 等三角函数（**注意**需传入弧度值）

### 坐标系与向量

- [[U2L3——坐标系|Unity中的坐标系]] — 世界坐标系、局部坐标系、屏幕坐标系、视口坐标系的区别与转换
- [[U2L4——Vector3向量系列|Vector3向量系列]] — 概述页，`Vector3` 结构体的构造、成员变量、基本计算与距离方法
- [[U2L4——Vector3向量系列/U2L4-0——Vector3向量必备知识|向量必备知识]] — 标量与向量的区别，向量的几何意义与基本概念
- [[U2L4——Vector3向量系列/U2L4-1——向量模长和单位向量|向量模长和单位向量]] — `magnitude` 获取模长、`normalized` 获取单位向量
- [[U2L4——Vector3向量系列/U2L4-2——向量加减乘除|向量加减乘除]] — 向量加减的定义与几何意义、向量标量乘除法
- [[U2L4——Vector3向量系列/U2L4-3——向量点乘|向量点乘]] — `Dot` 点乘判断对象方位、计算两向量夹角
- [[U2L4——Vector3向量系列/U2L4-4——向量叉乘|向量叉乘]] — `Cross` 叉乘计算法向量，判断左右和旋转方向
- [[U2L4——Vector3向量系列/U2L4-5——向量插值计算|向量插值计算]] — `Lerp` 线性插值、`Slerp` 球形插值，平滑过渡

### 四元数

- [[U2L5——四元数|四元数概述]] — 四元数的数学定义：`a + bi + cj + dk`，用于三维空间旋转表示
- [[U2L5——四元数/U2L5-1——为什么使用四元数|为什么使用四元数]] — 欧拉角的万向节死锁缺陷，四元数替代方案的优势
- [[U2L5——四元数/U2L5-2——四元数的概念|四元数的概念]] — 四元数的构成、与复数/四维空间的关系
- [[U2L5——四元数/U2L5-3——四元数常用方法|四元数常用方法]] — `Quaternion.Euler` `LookRotation` `RotateTowards` 等 API
- [[U2L5——四元数/U2L5-4——四元数计算|四元数计算]] — 四元数相乘实现角度叠加，与向量乘法旋转向量

## 二、协程与延迟

- [[U2L6——延迟函数|延迟函数]] — `Invoke` `InvokeRepeating` `CancelInvoke` 延迟调用方法
- [[U2L7——协同程序|协同程序]] — `StartCoroutine` `IEnumerator` `yield return` 协程基础用法
- [[U2L8——协同程序原理|协同程序原理]] — 协程本质是利用 C# 迭代器"分步执行" + 协程调度逻辑实现分时执行

## 三、资源加载与场景切换

- [[U2L9——特殊文件夹|特殊文件夹]] — `Resources` 资源文件夹、`StreamingAssets` 流动资源文件夹、`persistentDataPath` 持久数据路径
- [[U2L10——Resources资源动态加载|Resources资源动态加载]] — 概述页，`Resources` 文件夹作用与动态加载资源的意义
- [[U2L10——Resources资源动态加载/U2L10-1——Resources资源同步加载|Resources资源同步加载]] — `Resources.Load<T>()` 同步加载资源
- [[U2L10——Resources资源动态加载/U2L10-2——Resources资源异步加载|Resources资源异步加载]] — `Resources.LoadAsync<T>()` 异步加载避免卡顿
- [[U2L10——Resources资源动态加载/U2L10-3——Resources资源卸载|Resources资源卸载]] — `Resources.UnloadUnusedAssets` 释放未使用资源
- [[U2L11——场景异步切换|场景异步切换]] — `SceneManager.LoadSceneAsync` 异步切换场景与加载进度条

## 四、画线与物理扩展

- [[U2L12——画线功能LineRenderer|画线功能LineRenderer]] — `LineRenderer` 组件在场景中绘制线段，设置位置、宽度、颜色、材质
- [[U2L13——物理系统范围和射线检测相关|物理系统范围和射线检测相关]] — 概述页，回顾 U1 物理系统后再深入学习
- [[U2L13——物理系统范围和射线检测相关/U2L13-1——物理系统之范围检测|物理系统之范围检测]] — `Physics.OverlapSphere` `OverlapBox` `OverlapCapsule` 瞬时碰撞检测
- [[U2L13——物理系统范围和射线检测相关/U2L13-2——物理系统之射线检测|物理系统之射线检测]] — `Physics.Raycast` `RaycastAll` 射线检测与层级过滤

---

本系列配套系列

- [[UG——UI系统笔记|UG2——NGUI系列]]
- [[UD——Unity数据持久化笔记|UD2——XML系列]]
