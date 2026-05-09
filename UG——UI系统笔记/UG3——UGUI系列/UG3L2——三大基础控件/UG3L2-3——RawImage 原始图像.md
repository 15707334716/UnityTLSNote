---
title: UG3L2-3——RawImage 原始图像
date: 2023-08-12T23:43:26Z
---

# UG3L2-3——RawImage 原始图像

# RawImage

RawImage 是原始图像组件，是 UGUI 中用于显示任何纹理图片的关键组件，它可以显示包括但不限于 `Sprite` 类型的贴图

它和 Image 的区别是，**一般 RawImage 用于显示大图（背景图，不需要打入图集的图片，网络下载的图等等）**

## 本章代码关键字

```c#
RawImage            //RawImage的类
rawImage.texture    //修改RawImage显示的图片
rawImage.uvRect     //修改rawImage的UI矩形的偏移和大小
```

## RawImage 参数相关

RawImage的Texture显示图片的格式并不要求是Sprite类型的

![[assets/image-20230813014109-sr7misa.png]]

- Texture：图像纹理
- UV Rect：图像在UI矩形内的偏移和大小  
  位置偏移 X 和 Y（取值0\~1） 大小偏移W和H（取值0\~1）  
  改变他们图像边缘将进行拉伸来填充 UV 矩形周围的空间

## 代码控制 RawIamge

### 代码更新大图

```c#
RawImage rawImage = this.GetComponent<RawImage>();
rawImage.texture = Resources.Load<Texture>("ui_TY_lvseshuzi_09");
```

### 代码更新UV Rect

```c#
rawImage.uvRect = new Rect(0, 0, 1, 1);
```
