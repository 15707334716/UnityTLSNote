---
title: UM4L6——打包测试
date: 2024-04-06T22:34:53Z
---

# UM4L6——打包测试

## 接入SDK后的打包

在接入 SDK 后，理论上来说，通过 Unity 打包或 Android Studio 打包都是可以的  
只要我们保证 Unity 中导入了对应 SDK 会用到的第三方 aar 或 jar  
但是为了避免依赖的第三方库或系统库找不到，建议选择AndroidStudio打包

## 使用Android Studio打包

Android Studio 打包具体可看：UM1L5——Android Studio打包安卓应用  
如果遇到了问题（如出现两个图标等），请参考：UM3L5——Unity中嵌入Android内容 中的使用 Android Studio 打包相关内容

## 显示效果

> 注：如果你在真机尝试时定位不到，请先检查是否开启了定位权限，然后将**测试真机拿到室外去尝试定位，否则可能无法返回正确消息**

安装后，点击获取定位按钮，效果如下：

![[assets/image-20240406232913-6n92qck.png]]


