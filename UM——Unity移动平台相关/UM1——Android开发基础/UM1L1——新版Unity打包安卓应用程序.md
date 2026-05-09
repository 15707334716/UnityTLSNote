---
title: UM1L1——新版Unity打包安卓应用程序
date: 2024-03-23T20:36:02Z
---

# UM1L1——新版Unity打包安卓应用程序

## Unity2019及以上发布Android准备工作

通过UnityHub安装Android平台相关工具

1. Android 构建支持
2. Android SDK（安卓软件开发工具包）、NDKTools（本地开发工具包）
3. OpenJDK（Java开发工具包）

这些是发布安卓应用程序必备内容，安装了他们，才能发布安卓应用程序

注意：Unity支持Android 5.1及以上版本

在这里检查是否安装了 Android 构建支持，如果安装了则Build Setting可以显示该界面：

![[assets/image-20240323204408-kvk9qiw.png]]

如果没有安装，请到Unity hub上为编辑器添加 Android 构建支持

![[assets/image-20240323204548-m4309ub.png]]

一切准备就绪后，请选择安卓平台并点击切换平台（Switch Platform）选项

![[assets/image-20240323205719-4g883tl.png]]

注：如果报错，请试试看先把Visual Studio关闭后再重新切换

## 发布必修改的设置

在File —— Build Setting —— Player Setting中修改

![[assets/image-20240323210641-7i0rtnc.png]]  
![[assets/image-20240323210442-xpixj6c.png]]  
![[assets/image-20240323210546-p2uyy2m.png]]

1. 公司名
2. 游戏项目名
3. 版本号
4. 默认图标
5. Other Settings —— Package Name（必须修改设置）

    一般格式为：`com.公司名.游戏名`
6. Other Settings —— Minimum APILevel

    该选项决定了你的程序对安卓系统的兼容性

## 构建第一个安卓打包程序（新版）

新版Unity的安卓打包十分简单，在安装了Unity Android 构建支持后，并设置好发布必修改的设置后，  
你就可以尝试打包了，执行build，选好路径即可，然后将构建出来的apk安装到你的手机或者安卓模拟器上

![[assets/image-20240323211330-zi1c3l1.png]]

## 测试发布的apk文件

1. 真机安装测试
2. 模拟器测试


