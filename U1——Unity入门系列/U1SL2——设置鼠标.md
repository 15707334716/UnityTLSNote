---
title: U1SL2——设置鼠标
date: 2023-07-10T01:57:56Z
---

# U1SL2——设置鼠标

## 隐藏鼠标

`false`就是隐藏鼠标

```c#
Cursor.visible = false;
```

## 锁定鼠标

通过`CursorLockMode`枚举来决定是否锁定鼠标

- `None` 就是 不锁定
- `Locked` 锁定 鼠标会被限制在屏幕中心点（不仅会锁定还会被隐藏！！！）通过esc可以摆脱编辑模式下的锁定
- `Confined` 限制在窗口内

```c#
Cursor.lockState = CursorLockMode.Confined;
```

## 设置鼠标图片

- 参数一：光标图片
- 参数二：偏移位置 相对图片左上角
- 参数三：平台支持的光标模式(硬件或软件)

```c#
public Texture2D tex;
void Start()
{
    Cursor.SetCursor(tex, Vector2.zero, CursorMode.Auto);
}

```


