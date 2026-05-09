---
title: UG4L7-5——UIConfig
date: 2023-11-24T15:37:17Z
---

# UG4L7-5——UIConfig

# UIConfig

UIConfig是FGUI提供给我们设置一些全局参数的组件  
我们可以通过它预先设置一些全局数据，比如：默认字体，按钮音效，按钮音量等等，它还可以帮助我们设置预先加载的包

**注意：在FGUI编辑器中设置的全局设置，进入Unity后是不起作用的，所以我们才需要使用UIConfig**

## UIConfig的使用

在任意对象上添加UIConfig组件进行设置

![[assets/image-20231124155812-8dipqj7.png]]

- Config Items：全局设置，添加后在进行设置即可

  ![[assets/image-20231124155900-kj4a4xl.png]]
- Preload Packages：预先加载包  
  放在Resources下的包，菜单显示的是包名

  ![[assets/image-20231124155938-cmcj6gl.png]]
