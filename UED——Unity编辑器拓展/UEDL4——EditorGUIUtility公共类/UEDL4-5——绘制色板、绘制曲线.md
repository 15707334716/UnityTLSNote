---
title: UEDL4-5——绘制色板、绘制曲线
date: 2024-03-25T17:51:04Z
---

# UEDL4-5——绘制色板、绘制曲线

## 本章代码关键字

```c#
EditorGUIUtility.DrawColorSwatch()		//绘制色板，便于EditorGUILayout.ColorField选取固定的颜色
EditorGUIUtility.DrawCurveSwatch()		//绘制曲线，主要配合EditorGUILayout.CurveField使用，它可以更好的显示绘制的曲线
```

## 绘制色板

在指定区域绘制一个色板矩形（相对于 `EditorGUI.DrawRect`，它的不同点是会在矩形底部加一个白色部分）  
主要配合 `EditorGUILayout.ColorField` 使用，可以使用取色器快速获取指定的默认颜色

```c#
private Color color;
private void OnGUI()
{
    color = EditorGUILayout.ColorField(new GUIContent("选取颜色"), color, true, true, true);
    EditorGUIUtility.DrawColorSwatch(new Rect(10, 210, 30, 30), Color.blue);
}
```

显示效果：![[assets/image-20240326121952-synryhe.png]]

## 绘制曲线

在指定区域绘制曲线，主要配合`EditorGUILayout.CurveField()`使用，它可以更好的显示绘制的曲线

- 参数一：绘制区域
- 参数二：要绘制的曲线
- 参数三：序列化属性 `SerializedProperty`，可传入 `null`
- 参数四：曲线颜色
- 参数五：背景颜色

```c#
private AnimationCurve curve = new AnimationCurve();
private void OnGUI()
{
    EditorGUILayout.CurveField("曲线设置", curve);
    EditorGUIUtility.DrawCurveSwatch(new Rect(5, 230, 100, 80), curve, null, Color.red, Color.white);
}
```

显示效果：![[assets/image-20240326122603-k2atw71.png]]


