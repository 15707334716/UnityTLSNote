---
title: UN——Unity网络开发相关
date: 2024-03-02T20:57:51Z
tags:
  - Unity
  - 网络
aliases:
  - UN
  - Unity网络开发
---

# UN——Unity网络开发相关

> Unity 网络开发专题笔记，系列代号 **UN**，前置知识：C#、线程、二进制相关、Json。

本课程主要针对 Unity 客户端前端网络开发，涵盖网络基础理论、Socket（TCP/UDP）、FTP、HTTP 四大通信方案，以及消息协议处理与实践项目。

---

## 一、网络开发理论和通信必备知识

- [[UN1——网络开发理论和通信必备知识/UN1L1——网络基本概念|网络基本概念]] — IP 网络、局域网、广域网等基础概念
- [[UN1——网络开发理论和通信必备知识/UN1L2——IP、端口、Mac地址|IP、端口、Mac 地址]] — 网络通信三大标识符的含义与作用
- [[UN1——网络开发理论和通信必备知识/UN1L3——客户端和服务端|客户端和服务端]] — C/S 架构模型与通信角色分工
- [[UN1——网络开发理论和通信必备知识/UN1L4——数据通信模型|数据通信模型]] — OSI 七层模型与 TCP/IP 四层模型概述
- [[UN1——网络开发理论和通信必备知识/UN1L5——网络协议/UN1L5-1——OSI模型|OSI 模型]] — 七层模型的各层职责与数据封装过程
- [[UN1——网络开发理论和通信必备知识/UN1L5——网络协议/UN1L5-2——TCP-IP协议|TCP/IP 协议]] — TCP/IP 协议族的四层结构与工作原理
- [[UN1——网络开发理论和通信必备知识/UN1L5——网络协议/UN1L5-3——TCP和UDP|TCP 和 UDP]] — 面向连接与无连接两种传输协议对比
- [[UN1——网络开发理论和通信必备知识/UN1L6——网络游戏通信方案概述|网络游戏通信方案概述]] — 游戏开发中常见的网络通信架构
- [[UN1——网络开发理论和通信必备知识/UN1L7——IP地址和端口类|IP 地址和端口类]] — C# 中 `IPAddress`、`IPEndPoint` 类的使用
- [[UN1——网络开发理论和通信必备知识/UN1L8——域名解析|域名解析]] — `Dns.GetHostEntry` 将域名解析为 IP 地址
- [[UN1——网络开发理论和通信必备知识/UN1L9——序列化和反序列化2进制数据/UN1L9-1——字节编码|字节编码]] — 字符集编码与字节序的基础知识
- [[UN1——网络开发理论和通信必备知识/UN1L9——序列化和反序列化2进制数据/UN1L9-2——序列化和反序列化|序列化和反序列化]] — `BinaryFormatter` 将对象与二进制互转

## 二、套接字 Socket 网络通信

### 2.1 TCP 通信

- [[UN2——套接字Socket网络通信方案/UN2L1——Socket的重要API|Socket 重要 API]] — `Socket` 类的构造、`Bind`、`Listen`、`Connect` 等核心方法
- [[UN2——套接字Socket网络通信方案/UN2L2——Socket的TCP通信概述|TCP 通信概述]] — TCP 三次握手、可靠传输与流式通信的特点
- [[UN2——套接字Socket网络通信方案/UN2L3——Socket的TCP同步通信|TCP 同步通信]] — 服务端和客户端的同步 `Send`/`Receive` 通信
- [[UN2——套接字Socket网络通信方案/UN2L4——区分消息类型|区分消息类型]] — 在消息头中标识类型以区分不同业务消息
- [[UN2——套接字Socket网络通信方案/UN2L5——分包、黏包|分包与黏包]] — TCP 流式传输导致的分包黏包问题及解决方案
- [[UN2——套接字Socket网络通信方案/UN2L6——客户端主动断开连接|客户端主动断开连接]] — 正常关闭 `Socket` 连接与资源释放
- [[UN2——套接字Socket网络通信方案/UN2L7——实现心跳消息|实现心跳消息]] — 定时发送心跳包检测连接存活状态
- [[UN2——套接字Socket网络通信方案/UN2L8——TCP异步通信常用方法|TCP 异步通信常用方法]] — `BeginSend`/`BeginReceive` 异步回调模式
- [[UN2——套接字Socket网络通信方案/UN2L9——服务端和客户端异步通信|服务端和客户端异步通信]] — 完整的 TCP 异步通信实现

### 2.2 UDP 通信

- [[UN2——套接字Socket网络通信方案/UN2L10——UDP通信概述|UDP 通信概述]] — 无连接、不可靠但高效的报文式传输特点
- [[UN2——套接字Socket网络通信方案/UN2L11——服务端和客户端同步通信|UDP 同步通信]] — 服务端和客户端 UDP 同步 `SendTo`/`ReceiveFrom`
- [[UN2——套接字Socket网络通信方案/UN2L12——UDP异步通信常用方法|UDP 异步通信常用方法]] — `BeginSendTo`/`BeginReceiveFrom` 异步模式

## 三、FTP 文件传输

- [[UN3——FTP网络通信方案/UN3L1——FTP工作原理|FTP 工作原理]] — FTP 协议的控制连接与数据连接分离机制
- [[UN3——FTP网络通信方案/UN3L2——搭建FTP服务器|搭建 FTP 服务器]] — 使用 IIS 或第三方工具搭建 FTP 服务端
- [[UN3——FTP网络通信方案/UN3L3——FTP关键类|FTP 关键类]] — `FtpWebRequest`/`FtpWebResponse` 核心类介绍
- [[UN3——FTP网络通信方案/UN3L4——FTP上传文件|FTP 上传文件]] — 通过 FTP 协议将文件上传到服务器
- [[UN3——FTP网络通信方案/UN3L5——FTP下载文件|FTP 下载文件]] — 通过 FTP 协议从服务器下载文件
- [[UN3——FTP网络通信方案/UN3L6——其它操作|FTP 其他操作]] — 创建目录、删除文件、重命名等额外操作

## 四、HTTP 超文本传输协议

### 4.1 C# HTTP 相关类

- [[UN4——HTTP超文本传输协议网络通信方案/UN4L1——HTTP工作原理|HTTP 工作原理]] — 请求-响应模式的短连接协议原理
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L2——搭建HTTP服务器|搭建 HTTP 服务器]] — 使用 IIS 搭建本地 HTTP 测试服务器
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L3——HTTP关键类|HTTP 关键类]] — `HttpWebRequest`/`HttpWebResponse` 核心类
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L4——HTTP下载数据|HTTP 下载数据]] — C# 原生 API 通过 HTTP 下载文件
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L5——HTTP上传数据|HTTP 上传数据]] — C# 原生 API 通过 HTTP 上传文件

### 4.2 Unity HTTP 相关类

- [[UN4——HTTP超文本传输协议网络通信方案/UN4L6——WWW类|WWW 类]] — Unity 早期 HTTP 请求类，协程式异步请求
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L7——WWWFrom类|WWWForm 类]] — 配合 `WWW` 类构造表单提交数据
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L8——UnityWebRequest类|UnityWebRequest 类]] — Unity 推荐的 HTTP 请求 API，支持获取与上传
- [[UN4——HTTP超文本传输协议网络通信方案/UN4L9——UnityWebRequest高级操作|UnityWebRequest 高级操作]] — 高级获取/上传数据、自定义请求头等

## 五、网络消息处理

### 5.1 自定义协议生成工具

- [[UN5——网络消息处理相关/UN5L1——协议（消息）生成工具|协议生成工具原理]] — 制作消息生成工具的思路与架构
- [[UN5——网络消息处理相关/UN5L2——协议（消息）配置|协议消息配置]] — 定义消息 ID、消息体结构的配置文件
- [[UN5——网络消息处理相关/UN5L3——协议（消息）生成|协议消息生成]] — 根据配置自动生成 C# 消息类代码

### 5.2 Protobuf

- [[UN5——网络消息处理相关/UN5L4——Protobuf|Protobuf 概述]] — Google Protocol Buffers 的序列化优势与原理
- [[UN5——网络消息处理相关/UN5L5——Protobuf配置规则|Protobuf 配置规则]] — `.proto` 文件的语法规则与字段类型
- [[UN5——网络消息处理相关/UN5L6——Protobuf协议生成|Protobuf 协议生成]] — 使用 `protoc` 工具生成 C# 消息类
- [[UN5——网络消息处理相关/UN5L7——Protobuf协议使用|Protobuf 协议使用]] — 序列化与反序列化消息对象
- [[UN5——网络消息处理相关/UN5L8——Protobuf-Net|Protobuf-Net]] — .NET 版 Protobuf，支持直接标注 C# 类

### 5.3 其他

- [[UN5——网络消息处理相关/UN5L9——大小端模式|大小端模式]] — 字节序的概念与网络字节序转换
- [[UN5——网络消息处理相关/UN5L10——消息加密解密|消息加密解密]] — 网络消息的简单加密与解密方案

## 六、网络开发实践

- [[UN6——网络开发实践相关/UN6L1——消息池类和消息处理类|消息池和消息处理类]] — 封装消息对象池与统一的消息分发处理类
- [[UN6——网络开发实践相关/UN6L2——实现断线重连|实现断线重连]] — 检测断线并自动重新建立连接的机制
