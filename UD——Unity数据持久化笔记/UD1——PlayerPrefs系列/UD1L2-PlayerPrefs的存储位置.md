---
title: UD1L2-PlayerPrefs的存储位置
date: 2023-07-10T02:59:05Z
---

# UD1L2-PlayerPrefs的存储位置

`PlayerPrefs` 在不同平台存储的位置不一样

## Windows

`HKEY_CURRENT_USER\Software\Unity\UnityEditor\[公司名称]\[产品名称]` 项下的注册表里  
其中 `[公司名称]` 和 `[产品名称]` 是 在 “Project Settings”中设置的名称

![[assets/image-20250210111517-899eag6.png]]

使用 Win + R 运行 `regedit`，在如下路径内找到相关存储内容：

- HKEY_CURRENT_USER  

  - SOFTWARE  

    - Unity  

      - UnityEditor  

        - 公司名称  

          - 产品名称

点击产品名称，此时注册表窗口右侧的内容就是存储的各个键值对

## Android

相关内容存储于：`/data/data/包名/shared_prefs/pkg-name.xml`

## IOS

相关内容存储于：`/Library/Prefereces/[应用ID].plist`
