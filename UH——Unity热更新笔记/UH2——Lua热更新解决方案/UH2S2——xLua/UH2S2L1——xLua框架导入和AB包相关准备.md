---
title: UH2S2L1——xLua框架导入和AB包相关准备
date: 2024-02-01T21:03:29Z
---

# UH2S2L1——xLua框架导入和AB包相关准备

## xLua下载与导入

xLua 已开源到GitHub。其git地址是：[https://github.com/Tencent/xLua](https://link.zhihu.com/?target=https%3A//github.com/Tencent/xLua)，下载源代码的 zip 包即可

下载解压后将 Assets 文件夹下的两个文件夹 Plugins 和 XLua 导入到项目内

## AB包的导入

导入 AssetBundles-Browser-master，详见：UH1L1——AB包资源打包

## 其他需要导入的

导入小框架的单例模式基类（导入其他内容会很可能导致xLua脚本报错！）

导入 AssetBundle 课上写好的资源管理器，代码详见：UH1L4——AB包资源管理器

## 工具栏添加的内容

工具栏添加了 XLua 选项，其中包括 Generate Code 和 Clear Generate Code  
初次导入我们最好先 Clear Generate Code，再 Generate Code，当 **AB 包打包报错时我们可能需要 Clear Generate Code**


