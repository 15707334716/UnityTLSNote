---
title: UG3L1-3——Graphic Raycaster 图形射线投射器
date: 2023-08-12T15:26:12Z
---

# UG3L1-3——Graphic Raycaster 图形射线投射器

# Graphic Raycaster

`GraphicRaycaster` 意思是图形射线投射器，它是用于检测 UI 输入事件的射线发射器  
它主要负责通过射线检测玩家和UI元素的交互，判断是否点击到了UI元素

## Graphic Raycaster 参数相关

![[assets/image-20230812211528-sp9zdbc.png]]

- Ignore Reversed Graphics：是否忽略反转图形
- Blocking Objects：射线被哪些类型的碰撞器阻挡  
  （在覆盖渲染模式下无效）  
  Blocking Mask：射线被哪些层级的碰撞器阻挡  
  （在覆盖渲染模式下无效）


