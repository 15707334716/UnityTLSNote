---
title: UH2S3L15——Lua调用函数（重载）
date: 2024-03-02T14:42:05Z
---

# UH2S3L15——Lua调用函数（重载）

## Lua调用C#的重载方法

假设我们要调用下面的方法

```c#
public class Lesson6
{
    public int Calc()
    {
        return 100;
    }

    public int Calc(int a, int b)
    {
        return a + b;
    }

    public int Calc(int a, out int b)
    {
        b = 10;
        return a + b;
    }

    public int Calc(int a)
    {
        Debug.Log("Int");
        return a;
    }

    public float Calc(float a)
    {
        Debug.Log("Float");
        return a;
    }

    public string Calc(string str)
    {
        Debug.Log("String");
        return str;
    }
}
```

### 数值参数重载精度问题

对于下面的重载

```c#
public int Calc()
{
    return 100;
}
public int Calc(int a)
{
    Debug.Log("Int");
    return a;
}
public float Calc(float a)
{
    Debug.Log("Float");
    return a;
}
public string Calc(string str)
{
    Debug.Log("String");
    return str;
}
```

toLua和xLua一样，对重载函数的精度支持不太好，lua中只有`Number`一种数值类型，会导致其分不清该使用何种数值重载，  
因此不建议使用不同精度的数值类型重载函数

```lua
local obj = Lesson6()
print(obj:Calc())
print(obj:Calc(1))
print(obj:Calc(1.2))
print(obj:Calc("123"))
```

可以看见，`obj:Calc(1))`默认调用了`float`参数重载

![[assets/image-20240302151423-oy5qi48.png]]

## 调用out或ref参数重载问题

对于下面的重载

```c#
public int Calc(int a, int b)
{
    return a + b;
}
public int Calc(int a, out int b)
{
    b = 10;
    return a + b;
}
```

toLua会默认调用非`out`参数的函数重载

```lua
print(obj:Calc(10, 1))
```

![[assets/image-20240302151927-z7vzx2i.png]]

如果想要在toLua中使用`out`重载，有一个固定套路，就是`out`参数传入`nil`占位即可  
这意味着我们在使用Unity中的一些api中有`out`时，我们就可以用`nil`占位了

```lua
print(obj:Calc(10, 1))
print(obj:Calc(10, nil))
```

![[assets/image-20240302152025-y81zt8t.png]]

但是对于`ref`重载：

```c#
public int Calc(int a, int b)
{
    return a + b;
}
public int Calc(int a, ref int b)
{
    b = 10;
    return a + b;
}
```

我们就不能传入`nil`，因为ref参数传入的值必须初始化，但如果不传入`nil`，就会默认使用不带`ref`参数的重载  
因此，在toLua中，我们无法使用带`ref`参数的方法

```lua
print(obj:Calc(10, 1))
print(obj:Calc(10, nil))	-- 报错
```


