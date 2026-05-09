---
title: UH2S2L17——Lua调用委托和事件
date: 2024-02-04T14:11:17Z
---

# UH2S2L17——Lua调用委托和事件

## 调用委托

- 委托在Lua中和C#中商业差不多，唯一需要注意的是，当委托为空时不能直接加，要用`=`，之后才能加
- 事件的方法加减需要使用这种格式`对象:事件名("+/-", 函数变量)`，且不能直接清空，必须要在C#类里执行实现清空方法再通过Lua调用

先在C#脚本内声明如下内容

```c#
public class Lesson7
{
    //申明委托和事件 
    public UnityAction del;

    public event UnityAction eventAction;

    public void DoEvent()
    {
        if (eventAction != null)
            eventAction();
    }
}
```

委托是用来装函数的，使用C#中的委托，就是用来装lua函数的

### 向委托添加函数

Lua中没有复合运算符 不能`+=`，如果第一次往委托中加函数 因为是`nil`，不能直接`+`，**所以第一次，要先等** **`=`** 

```lua
local obj = CS.Lesson7()

local fun = function()
    print("Lua函数Fun")
end

-- obj.del = obj.del + fun          --第一次不能直接+
obj.del = fun
obj.del = obj.del + function()
    print("临时申明的函数")
end                                 --类似于添加匿名函数，不建议用，因为无法直接移除
obj.del()
```

![[assets/image-20240204142812-10w0rt9.png]]

### 向委托移除函数

向委托移除方法也和简单，直接减`-`即可，这也是为什么尽可能不使用匿名函数的原因，因为无法直接移除，只能清空

```lua
print("*********开始加函数***********")
-- obj.del = obj.del + fun          --第一次不能直接+
obj.del = fun
obj.del = obj.del + fun
obj.del = obj.del + function()
    print("临时申明的函数")
end                                 --类似于添加匿名函数，不建议用，因为无法直接移除
obj.del()

print("*********开始减函数***********")
obj.del = obj.del - fun
obj.del = obj.del - fun
--委托执行
obj.del()
```

![[assets/image-20240204143009-6t2achh.png]]

### 清空函数

清空直接将委托赋值为`nil`即可

```lua
-- 清空
obj.del = nil
obj.del = fun
obj.del()
```

![[assets/image-20240204143253-air0hc0.png]]

## 调用事件

### 事件添加函数

事件加减函数，和委托非常不一样  
lua中使用C#事件加函数，有点类似使用成员方法，类似于`对象:事件名("+", 函数变量)`

```lua
local fun2 = function()
    print("事件加的函数")
end

obj:eventAction("+", fun2)
obj:eventAction("+", fun2)
obj:eventAction("+", function()
    print("事件加的匿名函数")
end)                            --类似于添加匿名函数，不建议用，因为无法直接移除
obj:DoEvent()
```

![[assets/image-20240204143727-7y61qye.png]]

### 事件移除函数

移除方法也很简单

```lua
local fun2 = function()
    print("事件加的函数")
end

print("*********开始加函数***********")
obj:eventAction("+", fun2)
obj:eventAction("+", fun2)
obj:eventAction("+", function()
    print("事件加的匿名函数")
end)                            --类似于添加匿名函数，不建议用，因为无法直接移除
obj:DoEvent()

print("*********开始减函数***********")
obj:eventAction("-", fun2)
obj:DoEvent()
```

![[assets/image-20240204143901-lwag14v.png]]

### 清空事件

清事件，不能直接设置为`nil`，因为事件一般不能让外部去清空，  
因此我们需要在C#类内部自行声明清空方法，然后让外部调用这个方法

```c#
public class Lesson7
{
    //申明委托和事件 
    public UnityAction del;

    public event UnityAction eventAction;

    public void DoEvent()
    {
        if (eventAction != null)
            eventAction();
    }

    public void ClearEvent()
    {
        eventAction = null;
    }
}
```

```lua
obj:ClearEvent()
obj:DoEvent()
```
