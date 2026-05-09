---
title: UH2S3L16——Lua调用委托和事件
date: 2024-03-02T14:42:28Z
---

# UH2S3L16——Lua调用委托和事件

# Lua调用C#的委托和事件

假设我们要调用下面的委托和事件

```c#
public class Lesson7
{
    //申明委托和事件 
    public UnityAction del;

    public event UnityAction eventAction;

    public void DoDel()
    {
        del?.Invoke();
    }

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

### 委托中加函数

委托是用来装函数的，使用C#中的委托 就是用来装lua函数的

Lua中没有复合运算符，不能用`+=`，如果第一次往委托中加函数 因为是`nil`不能直接`+`，所以第一次要先`=`

```lua
local obj = Lesson7()
local fun = function()
    print("Lua函数Fun")
end

obj.del = fun
obj.del = obj.del + fun
obj.del = obj.del + function()
    print("临时申明的函数")
end
```

和xLua不同，toLua不能直接执行委托中函数，必须要绕一个弯，在C#中封装一个执行委托的方法，然后再toLua中调用才行

```c#
public class Lesson7
{
    //申明委托和事件 
    public UnityAction del;

    public event UnityAction eventAction;

    public void DoDel()
    {
        del?.Invoke();
    }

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
obj:DoDel()
```

![[assets/image-20240302154801-5qo6grd.png]]

### 委托中减函数

委托减函数很简单，直接使用`-`即可

```lua
obj.del = obj.del - fun()
obj.del = obj.del - fun()
obj:DoDel()
```

![[assets/image-20240302155101-bqm546t.png]]

### 清空委托函数

委托清空函数很简单，直接赋值为`nil`即可

```lua
obj.del = nil
obj:DoDel()
obj.del = fun
obj:DoDel()
```

![[assets/image-20240302155157-srnsihi.png]]

### 事件中加函数

和xLua不同，toLua事件中加函数和委托方式一样，  
但是要注意`obj.eventAction`直接赋值会报错，因为C#中不能直接为事件赋值，只能`+=`，`-=`

因此，toLua中事件不需要用`=`，直接`+`或者`-`即可

```lua
local fun2 = function()
    print("事件加的函数")
end

obj.eventAction = obj.eventAction + fun2
obj.eventAction = obj.eventAction + function()
    print("事件加的匿名函数")
end
obj.DoEvent()
```

![[assets/image-20240302155731-1hzocc4.png]]

### 事件中减函数

事件减函数很简单，直接使用`-`即可

```lua
obj.eventAction = obj.eventAction - fun2
obj:DoEvent()
```

![[assets/image-20240302155858-aq1jckk.png]]

### 事件中清空函数

事件清空函数不能直接赋值为`nil`，因此调用C#中的`Clear`方法即可

```lua
obj:ClearEvent()
obj:DoEvent()
```
