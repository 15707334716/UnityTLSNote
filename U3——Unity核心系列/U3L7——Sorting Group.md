---
title: U3L7——Sorting Group
date: 2023-07-30T19:09:49Z
---

# U3L7——Sorting Group

# Sorting Group

顾名思义，Sorting Group 是排序分组的意思，它的主要作用就是对多个精灵图片进行分组排序  
Unity 会将同一个排序组中的精灵图片一起排序，就好像他们是单个游戏对象一样  
主要作用是对于需要分层的 2D 游戏用于整体排序

## Sorting Group的使用

直接对游戏对象添加Sorting Group组件即可

![[assets/image-20230730195932-tvy0wnl.png]]

## 注意事项

1. 子排序组，先排子对象 再按父对象和别人一起排 （同层和同层比）
2. 多个 挂载排序分组组件的预设体 之间 通过修改 排序索引号来决定前后顺序
