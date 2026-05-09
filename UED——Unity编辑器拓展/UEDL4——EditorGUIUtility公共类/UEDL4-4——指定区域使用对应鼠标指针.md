---
title: UEDL4-4——指定区域使用对应鼠标指针
date: 2024-03-25T17:50:45Z
---

# UEDL4-4——指定区域使用对应鼠标指针

## 本章代码关键字

```c#
EditorGUIUtility.AddCursorRect()	//指定区域使用对应鼠标指针
EditorGUI.DrawRect()				//在编辑器窗口的特定区域绘制颜色
MouseCursor							//鼠标光标类型枚举
```

## 指定区域使用对应鼠标指针

顾名思义，就是让特定区域（由 `Rect` 决定）的鼠标指针变为另一个图标（图标由 `MouseCursor` 决定）

```c#
private void OnGUI()
{
    EditorGUI.DrawRect(new Rect(10, 200, 100, 100), Color.green);
    EditorGUIUtility.AddCursorRect(new Rect(10, 200, 100, 100), MouseCursor.Zoom);
}
```

显示效果（鼠标指上去变成放大镜图标）：![[assets/image-20240326112940-73is898.png]]

### `MouseCursor` 枚举对应的指针图标

下表列出了 `MouseCursor` 枚举对应的指针图标，取自：[MouseCursor - Unity 脚本 API](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.html)

|`MouseCursor`枚举字段|字段对应的指针图标|
| --------------| ---------------------------------------------------|
|[`Arrow`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Arrow.html)|正常指针箭头。|
|[`Text`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Text.html)|文本光标。|
|[`ResizeVertical`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ResizeVertical.html)|垂直调整大小的箭头。|
|[`ResizeHorizontal`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ResizeHorizontal.html)|水平调整大小的箭头。|
|[`Link`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Link.html)|带有链接标示的箭头（用于分配指针）。|
|[`SlideArrow`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.SlideArrow.html)|带有小箭头的箭头，用于指示在数字字段处滑动。|
|[`ResizeUpRight`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ResizeUpRight.html)|向右上方调整窗口边缘。|
|[`ResizeUpLeft`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ResizeUpLeft.html)|向左上方调整窗口边缘。|
|[`MoveArrow`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.MoveArrow.html)|旁边带有移动符号的箭头，用于场景视图。|
|[`RotateArrow`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.RotateArrow.html)|旁边带有旋转符号的箭头，用于场景视图。|
|[`ScaleArrow`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ScaleArrow.html)|旁边带有缩放符号的箭头，用于场景视图。|
|[`ArrowPlus`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ArrowPlus.html)|旁边带有加号的箭头。|
|[`ArrowMinus`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.ArrowMinus.html)|旁边带有减号的箭头。|
|[`Pan`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Pan.html)|带有拖动手形图标的光标，用于平移。|
|[`Orbit`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Orbit.html)|带有眼睛图标的光标，用于旋转。|
|[`Zoom`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.Zoom.html)|带有放大镜图标的光标，用于缩放。|
|[`FPS`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.FPS.html)|带有眼睛图标的光标和程式化箭头键，用于 FPS 导航。|
|[`CustomCursor`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.CustomCursor.html)|当前用户定义的光标。|
|[`SplitResizeUpDown`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.SplitResizeUpDown.html)|上下调整大小的箭头，用于窗口分割。|
|[`SplitResizeLeftRight`](https://docs.unity.cn/cn/2022.3/ScriptReference/MouseCursor.SplitResizeLeftRight.html)|左右调整大小的箭头，用于窗口分割。|

## 补充：在编辑器窗口的特定区域绘制颜色

```c#
private void OnGUI()
{
    EditorGUI.DrawRect(new Rect(10, 200, 100, 100), Color.green);
}
```

显示效果：![[assets/image-20240326113809-fpeda82.png]]
