---
title: U4S1L1——导入Input System
date: 2023-11-02T14:39:14Z
---

# U4S1L1——导入Input System

## InputSystem包导入

InputSystem至少需要Unity2019版本以上才可以使用，并且需要手动安装  
安装从Package Manager里安装即可，安装时会提示：是否启用InputSystem并禁用老输入系统

![[assets/image-20231102144539-kx93zfn.png]]

## 选择开启哪一种输入模式

选择InputSystem和 老InputManager的启用情况：  
File——>Build Setting  
——>Player Setting  
——>Other  
——>Active Input Handling  
可以同时启用也可以只启用其中之一,每次启用后会重启Unity  
**如果没有选择Both的话，在工程内使用其中一种被禁用的输入系统都会报错**

![[assets/image-20231102145141-68dz6vn.png]]


