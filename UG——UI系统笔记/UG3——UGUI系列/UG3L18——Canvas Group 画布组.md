---
title: UG3L18——Canvas Group 画布组
date: 2023-08-13T02:13:14Z
---

# UG3L18——Canvas Group 画布组

## 问题：如何整体控制一个面板的淡入淡出等

如果我们想要整体控制一个面板的淡入淡出 或者 整体禁用  
使用目前学习的知识点 是无法方便快捷的设置的

## Canvas Group

为面板父对象添加 CanvasGroup组件 即可整体控制

### Canvas Group 参数相关

![[assets/image-20230815060113-dzvpda7.png]]

- Alpha：整体透明度控制
- Interactable：是否是可交互的
- Blocks Raycasts：整体射线检测设置
- Ignore Parent Groups：是否忽略父级CanvasGroup的作用


