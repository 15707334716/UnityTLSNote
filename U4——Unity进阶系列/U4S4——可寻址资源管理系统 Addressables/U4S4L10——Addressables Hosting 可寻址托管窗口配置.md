---
title: U4S4L10——Addressables Hosting 可寻址托管窗口配置
date: 2024-05-09T16:49:30Z
---

# U4S4L10——Addressables Hosting 可寻址托管窗口配置

## Addressables Hosting 可寻址托管窗口的作用

一般资源服务器需要将其搭建为 http 服务器，这样才能进行资源的上传和下载，  
而 Unity 为了简化本地测试的这一过程，提供了快捷搭建 http 服务器的工具，即 Addressables Hosting 窗口  
通过它我们可以将我们的本机模拟为一台远端服务器来进行远端发布加载测试，可以帮助我们快速的进行远程打包下载的相关测试

简单理解就是把本机作为一台资源服务器

如果我们要在本地模拟远端加载

1. 使用 Addressable Hosting 窗口 创建本地托管将本机模拟为远端服务器
2. 使用第三方的一些快捷搭建http服务器的工具 将本机作为http服务器 模拟为远端服务器

## 打开可寻址托管窗口

- 方法一：Window > Asset Management > Addressables > Hosting

  ![[assets/image-20240510133432-5lrraa8.png]]
- 方法二：Addressables Groups窗口中 > Tools > Window > Hosting Services

  ![[assets/image-20240510133407-1ey1pco.png]]

## 可寻址托管窗口参数

- 创建

  ![[assets/image-20240510133514-jq6egww.png]]

  - Local Hosting：本地托管，通过本机模拟加载相关内容
  - Custom Service：自定义服务
- 右上窗口

  ![[assets/image-20240510133721-b2hdfrn.png]]

  - Service Name：服务器名称
  - Service Type（ID）：服务器类型
  - Port：端口号（一般不自己设置，避免和其它应用产生冲突）
  - Upload Speed（kb/s）：上载速度
  - Enable：是否启用，启用后会自动分配端口号
  - Hosting Service Variables：托管服务变量

    - Variable Name：变量名
    - Value：值

    我们可以使用这些变量名来编辑 Addressables Profiles 中的发布和加载相关路径，如：  
    `http://[PrivateIpAddress]:[HostingServicePort]/[BuildTarget]`

    ![[assets/image-20240510134955-bpt9mkm.png]]

## 注意事项

Addressable Hosting 窗口创建的本地服务器有时候会失效，可以下载第三方工具 让本机变为一个http服务器 模拟远端加载
