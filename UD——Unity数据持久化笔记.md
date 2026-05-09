---
title: UD——Unity数据持久化笔记
date: 2024-02-01T18:41:50Z
tags:
  - Unity
  - 数据持久化
aliases:
  - UD
  - Unity数据持久化
---

# UD——Unity数据持久化笔记

> Unity 数据持久化四部曲，系列代号 **UD**，前置知识：C# 基础。

将内存中的数据持久化到硬盘，以及从硬盘读取数据到内存。涵盖 PlayerPrefs、XML、JSON、二进制四种方案，从轻量级存储到安全高效的完整学习路径。

---

## 一、PlayerPrefs

[[UD1——PlayerPrefs系列|UD1——PlayerPrefs系列]] — Unity 内置轻量级键值存储，适合简单配置数据

- [[UD1——PlayerPrefs系列/UD1L1-PlayerPrefs的基本方法|PlayerPrefs基本方法]] — `Set`、`Get`、`Delete` 等常用 API 的使用
- [[UD1——PlayerPrefs系列/UD1L2-PlayerPrefs的存储位置|PlayerPrefs存储位置]] — 各平台下的存储路径及安全性分析

## 二、XML

[[UD2——XML系列|UD2——XML系列]] — 国际通用的可拓展标记语言，结构清晰，适合跨平台数据交换

- [[UD2——XML系列/UD2L1——XML基本语法|XML基本语法]] — 标签、元素、根节点等基础格式规则
- [[UD2——XML系列/UD2L2——XML属性|XML属性]] — 为元素添加附加信息的 `key="value"` 写法
- [[UD2——XML系列/UD2L3——XML存放位置|XML存放位置]] — `Resources`、`persistentDataPath` 等路径的选择
- [[UD2——XML系列/UD2L4——C#读取XML文件|C#读取XML文件]] — 使用 `XmlDocument` 解析和读取 XML 数据
- [[UD2——XML系列/UD2L5——C#存储XML文件|C#存储XML文件]] — 使用 `XmlDocument` 创建和保存 XML 文件
- [[UD2——XML系列/UD2SL1——XML序列化|XML序列化]] — `XmlSerializer` 将对象转为 XML 字符串
- [[UD2——XML系列/UD2SL2——XML反序列化|XML反序列化]] — 将 XML 字符串还原为 C# 对象
- [[UD2——XML系列/UD2SL3——lXmlSerialzable接口|IXmlSerializable接口]] — 自定义 XML 序列化规则
- [[UD2——XML系列/UD2SL4——让Dictionary支持序列化和反序列化|Dictionary序列化]] — 让 `Dictionary` 支持 XML 序列化和反序列化

## 三、JSON

[[UD3——JSON系列|UD3——JSON系列]] — 轻量级数据交换格式，网络传输和本地存储的常用方案

- [[UD3——JSON系列/UD3L1——Json基本语法和配置规则|Json基本语法]] — 对象 `{}`、数组 `[]`、键值对等格式规则
- [[UD3——JSON系列/UD3L2——Excel转Json|Excel转Json]] — 策划配置表导出为 JSON 的工作流
- [[UD3——JSON系列/UD3L3——JsonUtility|JsonUtility]] — Unity 内置 JSON 工具，轻量快速
- [[UD3——JSON系列/UD3L4——LitJson|LitJson]] — 第三方 JSON 库，支持更多数据类型
- [[UD3——JSON系列/UD3L5——JsonUtility和LitJson对比|JsonUtility与LitJson对比]] — 两者在功能、性能、兼容性上的差异
- [[UD3——JSON系列/UD3L6——Newtonsoft.Json|Newtonsoft.Json]] — 功能最全的第三方 JSON 库

## 四、二进制

[[UD4——二进制系列|UD4——二进制系列]] — 安全性高、效率好的持久化方案，推荐优先选择

- [[UD4——二进制系列/UD4L1——各类型数据转字节数据|各类型转字节数据]] — `BitConverter` 实现各基础类型与 `byte[]` 的互转
- [[UD4——二进制系列/UD4L2——文件相关|文件操作]] — `File` 类的创建、删除、复制、移动等方法
- [[UD4——二进制系列/UD4L3——文件流相关|文件流操作]] — `FileStream` 按字节读写文件
- [[UD4——二进制系列/UD4L4——文件夹相关|文件夹操作]] — `Directory` 类的创建、删除、遍历等方法
- [[UD4——二进制系列/UD4L5——C#类对象的序列化|类对象序列化]] — `BinaryFormatter` 将对象写入二进制文件
- [[UD4——二进制系列/UD4L6——C#类对象的反序列化|类对象反序列化]] — 从二进制文件还原 C# 对象
- [[UD4——二进制系列/UD4L7——C#类对象二进制数据加密|二进制数据加密]] — 对序列化后的字节数据做异或加密
- [[UD4——二进制系列/UD4SL1——Unity中添加菜单栏功能|添加菜单栏功能]] — 使用 `MenuItem` 特性创建编辑器菜单
- [[UD4——二进制系列/UD4SL2——导入Excel相关Dll包|导入Excel DLL包]] — 引入 Excel 解析所需的 DLL 依赖
- [[UD4——二进制系列/UD4SL3——Excel数据读取|Excel数据读取]] — 读取 Excel 表格数据进行游戏配置
