---
title: UN2L2——Socket的TCP通信概述
date: 2024-03-04T17:20:06Z
---

# UN2L2——Socket的TCP通信概述

## 服务端和客户端代码编写大概思路

- 客户端

  1. 创建套接字`Socket`
  2. 用`Connect`方法与服务端相连
  3. 用`Send`和`Receive`相关方法收发数据
  4. 用`Shutdown`方法释放连接
  5. 关闭套接字
- 服务端

  1. 创建套接字`Socket`
  2. 用`Bind`方法将套接字与本地地址绑定
  3. 用`Listen`方法监听
  4. 用`Accept`方法等待客户端连接
  5. 建立连接，`Accept`返回新套接字
  6. 用`Send`和`Receive`相关方法收发数据
  7. 用`Shutdown`方法释放连接
  8. 关闭套接字

![[assets/image-20240304172139-850jyl1.png]]

## TCP协议三次握手的体现

TCP协议的三次握手被Socket封装在了内部，不需要我们进行额外处理

![[assets/image-20240304173051-dqwbwlh.png]]![[assets/image-20240304172139-850jyl1.png]]

## TCP协议四次挥手的体现

TCP协议的四次挥手被Socket封装在了内部，不需要我们进行额外处理

![[assets/image-20240304173158-ly5u8oa.png]]![[assets/image-20240304172139-850jyl1.png]]


