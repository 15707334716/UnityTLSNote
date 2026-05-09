---
title: UH2S3L10——Lua调用C#类
date: 2024-03-01T12:11:42Z
---

# UH2S3L10——Lua调用C#类

## 本章代码关键字

```c#
LuaBinder.Bind()	//Lua使用Unity中的类相关必须要执行该方法，传入正在使用的lua解释器
```

```lua
--Lua调用C#的类
命名空间.类名
UnityEngine.类名
类名					--不加命名空间
--实例化对象
命名空间.类名
--静态方法与变量
命名空间.类名.方法
命名空间.类名.变量
--成员方法与变量
实例化对象.变量
实例化对象:方法		--不要忘记加:！！！，因为Lua里表的方法想要调用表本身需要冒号
--技巧
别名 = 命名空间.类名	--该变量将执行对应的类，可以简化名称并优化性能
Lua不支持无参泛型方法，因此需要使用对应的传入Type类型参数的方法
```

## 初始化Lua调用C#类相关

toLua的解析器如果要使用C#类相关，必须要使用调用`LuaBinder.Binder()`方法，并传入当前正在使用的Lua解析器

```c#
LuaBinder.Bind(luaState);           //Lua使用Unity中的类相关
```

## Lua调用C#类

假设我们要调用下面的类

```c#
public class LuaCallCSharp : MonoBehaviour { }
```

固定套路：`命名空间.类名`  
Unity的类，比如：`GameObject`，`Transform`等等 ——> `UnityEngine.类名`，如：`UnityEngine.GameObject`

和xLua的区别就是：不需要再加`CS`，如果报错，**需要在****`CustomSetting`****中去加上对应类型，然后生成代码**

```lua
Debug = UnityEngine.Debug					--Debug这个类本身没有被包括在CustomSetting.cs内，我们需要添加并重新生成代码
Debug.Log(obj4.transform.position.x)

local obj5 = GameObject("加脚本测试")
obj5.AddComponent(typeof(LuaCallCSharp))	--LuaCallCSharps是我们自定义的类，没有被包括在CustomSetting.cs内，我们需要添加并重新生成代码
```

我们需要先在CustomSettings.cs的`customTypeList`中写入`_DT(typeof(自定义类名))`

```c#
public static class CustomSettings
{
	//...
    public static BindType[] customTypeList =
    {
		//...
        _GT(typeof(UnityEngine.Debug)),
		_GT(typeof(LuaCallCSharp)),
		//...
	}
	//...
}
```

然后，点击工具栏的Lua - Generate All，重新生成代码

![[assets/image-20240229145016-9mxiybb.png]]

> 注意！在 Unity 2020 及以上版本，`Debug` 类相关直接生成出来的代码很有可能报错，  
> 在不改动 toLua 源代码的前提下：目前只能将报错的代码删除或注释，或者不在 Lua 中使用 `Debug` 类

```c#
//报错部分代码
	// [MonoPInvokeCallbackAttribute(typeof(LuaCSFunction))]
	// static int ExtractStackTraceNoAlloc(IntPtr L)
	// {
	// 	try
	// 	{
	// 		ToLua.CheckArgsCount(L, 3);
	// 		System.Byte* arg0 = (System.Byte*)ToLua.CheckObject<System.Byte*>(L, 1);
	// 		int arg1 = (int)LuaDLL.luaL_checknumber(L, 2);
	// 		string arg2 = ToLua.CheckString(L, 3);
	// 		int o = UnityEngine.Debug.ExtractStackTraceNoAlloc(arg0, arg1, arg2);
	// 		LuaDLL.lua_pushinteger(L, o);
	// 		return 1;
	// 	}
	// 	catch (Exception e)
	// 	{
	// 		return LuaDLL.toluaL_exception(L, e);
	// 	}
	// }
```

### Lua 使用 C# 类构造函数

通过 C# 中的类实例化一个对象 lua 中没有 `new`，所以我们直接 `类名()` 就是实例化对象，默认调用的相当于无参构造

```lua
local obj1 = UnityEngine.GameObject()
local obj2 = UnityEngine.GameObject("唐老狮")
```

![[assets/image-20240301131345-sf1g0sm.png]]

为了方便使用 并且节约性能 可以定义全局变量存储C#中的类，相当于取了一个别名

```lua
GameObject = UnityEngine.GameObject
local obj3 = GameObject("唐老狮好爱同学们")
```

![[assets/image-20240301131333-ukmwsvt.png]]

### Lua使用C#类对象成员和类静态成员

对于类中的静态对象，可以直接使用`类名.静态成员`来调用  
对于对象的成员变量或者属性，也可以直接使用`对象.成员变量或属性`来调用

```lua
local obj4 = GameObject.Find("唐老狮")
print(obj4.transform.position.x)
```

![[assets/image-20240301131320-u4vdpu2.png]]

### Lua使用成员方法

注意！对于对象的成员方法，我们必须要使用`:`去调用！即`对象:成员方法()`

```lua
Vector3 = UnityEngine.Vector3
obj4.transform:Translate(Vector3.right)
Debug.Log(obj4.transform.position.x)
```

![[assets/image-20240301131310-ds6o4qw.png]]

### Lua使用继承`MonoBehaviour`的类

继承了`MonoBehaviour`的类，是不能直接`new`的，必须要使用`AddComponent()`这个方法，而toLua提供了`typeof()`函数让我们可以获取类的类型信息

自定义的类必须要先到CustomSettings.cs的`customTypeList`中写入`_DT(typeof(自定义类名))`

```lua
local obj5 = GameObject("加脚本测试")
obj5:AddComponent(typeof(LuaCallCSharp))
```

![[assets/image-20240301131249-0sw48je.png]]

### Lua使用不继承`MonoBehaviour`的类

```lua
local t1 = Test()
t1:Speak("t1说话")

local t2 = MrTang.Test2()
t2:Speak("t2说话")
```

![[assets/image-20240301131205-0xyjl2s.png]]
