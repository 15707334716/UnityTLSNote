---
title: U3L3-2——Multiple图集元素分割
date: 2023-07-29T17:36:41Z
---

# U3L3-2——Multiple图集元素分割

# Multiple图集元素分割

当我们的图片资源是图集时  
我们需要在设置时将模式设置为Multiple  
这时我们可以使用Sprite Editor自带的功能进行图集元素分割

## 参数讲解

![[assets/image-20230729192051-ligrc82.png]]

- Trim - 自动裁剪透密区域
- Slice

  - Automatic 自动分割

    ![[assets/image-20230729174144-6b6muun.png]]

    - Pivot：单张图片轴心点位置
    - Custom Pivot：自定义轴心点
    - Method：如何处理现有对象  

      - Delete Existing：替换掉已经选择的任何矩形
      - Smart：尝试创建新矩形同时保留或调整现有矩形
      - Safe：添加新矩形而不更改任何已经存在的矩形

  - Grid By Cell Size按单元格大小分割

    ![[assets/image-20230729174408-zcljrdu.png]]

    - Pixel Size：单元格宽高
    - Offset：偏移位置
    - Padding：和边缘的偏移位置
    - Keep Empty Rects：是否保留空矩形
  - Grid By Cell Count 按照给定的行列进行分割

    ![[assets/image-20230729174517-hrpv2z2.png]]

    - Column & Row：行列数


