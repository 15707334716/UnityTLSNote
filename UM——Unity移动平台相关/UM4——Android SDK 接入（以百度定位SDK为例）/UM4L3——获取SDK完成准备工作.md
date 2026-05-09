---
title: UM4L3——获取SDK完成准备工作
date: 2024-04-04T15:58:45Z
---

# UM4L3——获取SDK完成准备工作

## 下载SDK

网址：[Android定位SDK | 百度地图API SDK (baidu.com)](https://lbsyun.baidu.com/faq/api?title=android-locsdk)  
根据自身需求，选择合适功能的 SDK 进行下载  
为了方便接入，我们下载 jar 包

## 完成第三方平台账号注册

按照此网页的要求注册并获取密钥即可：[Android定位SDK | 百度地图API SDK (baidu.com)](https://lbsyun.baidu.com/faq/api?title=android-locsdk/guide/create-project/key)（强烈建议使用注册选择个人开发者！）

## 生成对应密钥

首先在控制台创建应用：

![[assets/image-20240406162511-wl80hfg.png]]w

根据 SDK 说明文档中教程获取对应的SHA码，使用终端获取 SHA1 码  
如果提示错误信息（`keytool` 找不到），尝试使用命令控制台，进入 Android Studio 安装路径下的`\jre\bin\`中使用指令

![[assets/image-20240406162139-zzbi2c6.png]]

然后将包名和 SHA1 码输入：

![[assets/image-20240406162302-0iqy3hb.png]]

得到 AK 码，使用 SDK 前输入该密钥即可正常使用 SDK，

![[assets/image-20240406162430-2cgqoe3.png]]
