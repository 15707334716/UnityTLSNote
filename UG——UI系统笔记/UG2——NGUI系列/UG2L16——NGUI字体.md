---
title: UG2L16——NGUI字体
date: 2023-07-20T19:22:45Z
---

# UG2L16——NGUI字体

## NGUI字体作用

1. 降低Drawcall
2. 自定义美术字体

## NGUI字体制作

NGUI内部提供了字体制作工具

1. 根据字体文件 生成指定内容文字 达到降低DrawCall的目的
2. 使用第三方工具BitmapFont生成字体信息和图集  
    通过NGUI 字体工具使用第三方工具生成的内容制作字体  
    达到自定义美术字体

## NGUI字体和Unity动态字体怎么选

文字变化较多用Unity动态字体  
变化较少用NGUI字体  
想要减少DrawCall用NGUI字体  
美术字用NGUI字体
