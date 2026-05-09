---
title: UM4L4——配置修改、权限修改
date: 2024-04-06T16:27:31Z
---

# UM4L4——配置修改、权限修改

## 导入SDK

将下载的 SDK 压缩包解压，将 libs 内的所有文件都导入到 Android Studio 工程中的 libs 文件夹中，  
具体可见：[Android定位SDK | 百度地图API SDK (baidu.com)](https://lbsyun.baidu.com/faq/api?title=android-locsdk/guide/create-project/android-studio)

## 根据官方文档说明修改配置和权限

具体可见：[Android定位SDK | 百度地图API SDK (baidu.com)](https://lbsyun.baidu.com/faq/api?title=android-locsdk/guide/create-project/android-studio)

首先在 `build.gradle` 内添加这一段

![[assets/image-20240406163319-c1s0rvv.png]]

然后对照文档内所写的 `dependcies` 依赖项检查是否都在 `build.gradle` 的 `dependcies` 内具备了  
如果缺少就去补全，若仅是版本不一致或者写法不一样则略过（一般情况下是不需要对 `dependcies` 进行修改的）

![[assets/image-20240406163934-y5kznxf.png]]

在 `AndroidManifest.xml` 加上这一段

![[assets/image-20240406164411-jijb408.png]]

最后在 `AndroidManifest.xml` 添加定位服务和权限

![[assets/image-20240406164706-xdfwaaa.png]]


