---
title: UH2S2L11——Lua调用C#类
date: 2024-02-03T13:16:40Z
---

# UH2S2L11——Lua调用C#类

## 本章代码关键字

```lua
--Lua调用C#的类
CS.命名空间.类名
CS.UnityEngine.类名
CS.类名					--不加命名空间
--实例化对象
CS.命名空间.类名
--静态方法与变量
CS.命名空间.类名.方法
CS.命名空间.类名.变量
--成员方法与变量
实例化对象.变量
实例化对象:方法			--不要忘记加:！！！，因为Lua里表的方法想要调用表本身需要冒号
--技巧
别名 = CS.命名空间.类名	--该变量将执行对应的类，可以简化名称并优化性能
Lua不支持无参泛型方法，因此需要使用对应的传入Type类型参数的方法
```

## 启动Lua脚本

Lua没有办法直接访问C#，一定是先从C#调用Lua脚本后，才把核心逻辑交给Lua来编写  
因此需要一个Main脚本，通过它来启动一个Lua入口脚本

```c#
using UnityEngine;

public class Main : MonoBehaviour
{
    void Start()
    {
        LuaManager.Instance.Init();
        LuaManager.Instance.DoLuaFile("Main");
    }
}
```

lua中使用C#的类非常简单，固定套路：`CS.命名空间.类名`  
Unity的类，比如 `GameObject`，`Transform` 等等 —— `CS.UnityEngine.类名`  
例如想要调用`GameObject`，就需要调用`CS.UnityEngine.GameObject`

## 调用Unity相关类

### 调用Unity相关类的构造方法

通过C#中的类，实例化一个对象 lua中没有new 所以我们直接类名括号就是实例化对象，默认调用的，相当于就是无参构造  
如果构造方法需要参数，那就只需要传入对应的参数即可

下面的代码能创建两个空物体

```lua
local obj1 = CS.UnityEngine.GameObject()
local obj2 = CS.UnityEngine.GameObject("唐老狮")
```

为了方便使用，并且节约性能，可以直接定义全局变量存储C#中的类，相当于取了一个别名

```lua
GameObject = CS.UnityEngine.GameObject
local obj3 = GameObject("唐老狮好爱同学们")
```

![[assets/image-20240203140027-fij9i3u.png]]

### 调用Unity相关类的静态成员

类中的静态对象，可以直接使用`.`来调用

```lua
local obj4 = GameObject.Find("唐老狮")
```

### 调用Unity相关类对象的成员变量

得到对象中的成员变量  直接`对象.`即可

```lua
local obj4 = GameObject.Find("唐老狮")
print(obj4.transform.position)
Debug = CS.UnityEngine.Debug
Debug.Log(obj4.transform.position)
```

![[assets/image-20240203140051-iespb47.png]]

### 调用Unity相关类对象的成员方法

**如果使用对象中的成员方法！！！！一定要加** **`:`** ，目的也是为了让成员方法可以调用类对象自己！

```lua
Vector3 = CS.UnityEngine.Vector3
obj4.transform:Translate(Vector3.right)
Debug.Log(obj4.transform.position)
```

![[assets/image-20240203140101-2itqzlh.png]]

### 调用继承MonoBehaviour的类

继承了`MonoBehaviour`的类是不能直接new的，因此我们不能在Lua脚本里执行类似`继承MonoBehaviour的类()`这样的语句

### 添加继承MonoBehaviour的脚本

以往我们在C#脚本内为游戏对象添加脚本都是通过`gameObject.AddComponent<>()`来添加的  
但是因为Lua中不支持无参泛型函数， 所以我们要使用另一个重载`gameObject.AddComponent(typeof())`  
xlua提供了一个重要方法`typeof`，可以通过它得到类的Type

```lua
local obj5 = GameObject("添加脚本测试")
obj5:AddComponent(typeof(CS.LuaCallCSharp))
```

![[assets/image-20240203142311-7lgj44u.png]]

## 调用自定义类相关

首先在C#脚本声明这些内容

```c#
public class Test
{
    public void Speak(string str)
    {
        Debug.Log(str);
    }
}

namespace MrTang
{
    public class Test2
    {
        public void Speak(string str)
        {
            Debug.Log("Test2:" + str);
        }
    }
}
```

然后如调用Unity相关类那样调用它们即可（如果类在另外一个命名空间，则需要加上命名空间前缀，内部类同理）

```lua
local t = CS.Test()
t:Speak("test说话")

local t2 = CS.MrTang.Test2()
t2:Speak("test2说话")
```

![[assets/image-20240203140653-r3hi6au.png]]


