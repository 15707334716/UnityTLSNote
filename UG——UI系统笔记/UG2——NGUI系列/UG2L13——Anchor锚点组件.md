---
title: UG2L13——Anchor锚点组件
date: 2023-07-19T20:22:38Z
---

# UG2L13——Anchor锚点组件

# Anchor

是用于9宫格布局的锚点它有两个关键知识点

1. 老版本——锚点组件——用于控制对象对齐方式
2. 新版本——3大基础控件自带锚点内容——用于控制对象相对父对象布局

## 老版本——锚点组件

![[assets/image-20230719202758-pw0y32b.png]]

- UICamera - 关联UI摄像机
- Container - 控制的容器对象
- Side - 9宫格位置  
  ![[assets/image-20230719202913-rhtfofb.png]]
- Run Only Once - 是否只对齐一次  
  一般情况下，设备分辨率都定死的  
  横屏竖屏也是定死的，所以勾选  
  除非分辨率要变化才取消勾选
- Relative Offset - 相对比例偏移位置（0~1）
- Pixel Offset - 像素偏移位置

## 新版本——基础控件自带的锚点信息

用于控制对象相对父对象的布局

![[assets/image-20230719210155-hj2sy0s.png]]

- Type - 尺寸对其方式

  - ![[assets/image-20230719210244-cmsaocs.png]]
  - 无
  - 统一模式
  - 高级模式
- Execute - 什么时候执行更新
- Target - 相对目标
