---
title: UH2S2L10——表映射到LuaTable
date: 2024-02-03T01:16:57Z
---

# UH2S2L10——表映射到LuaTable

## 本章代码关键字

```c#
LuaTable				//可以用于映射Lua中表的一种类，是引用拷贝，建议少用，因为会产生垃圾
luaTable.Get<>()		//获取表中的变量
luaTable.Set<>()		//修改表中的变量，会影响Lua中的表的值
luaTable.Dispose()		//销毁luaTable，若不销毁，则将一直占用内存！
```

## LuaTable

我们在C#脚本里调用Lua解析器的`_G`表时，其实我们就是在对其返回的`LuaTable`操作  
同样的，我们可以用`LuaTable`来获取Lua中的表

先在Lua脚本声明如下内容

```lua
TestClass = {
    testInt = 2,
    testBool = true,
    testFloat = 1.2,
    testString = "123",
    testFun = function()
        print("123123123")
    end,
}                                           -- 用表模拟的类
```

再通过`LuaTable`来获取Lua中的表

```c#
LuaManager.Instance.Init();
LuaManager.Instance.DoLuaFile("Main");

LuaTable table = LuaManager.Instance.Global.Get<LuaTable>("TestClass");
Debug.Log(table.Get<int>("testInt"));
Debug.Log(table.Get<bool>("testBool"));
Debug.Log(table.Get<float>("testFloat"));
Debug.Log(table.Get<string>("testString"));
table.Get<LuaFunction>("testFun").Call();
```

![[assets/image-20240203015723-wf79ofe.png]]

使用`LuaTable`映射表很方便，不需要我们去声明任何东西就可以使用  
但是，官方并不推荐使用`LuaTable`，原因与`LuaFunction`一致，它们会产生垃圾，效率低

我们之前就可以对的`_G`表的`LuaTable`通过`Set`方法来修改全局变量，  
不难发现`LuaTable`和接口映射一样是引用拷贝，即通过它修改表中的值会对Lua中的表产生影响

```c#
LuaManager.Instance.Init();
LuaManager.Instance.DoLuaFile("Main");

LuaTable table = LuaManager.Instance.Global.Get<LuaTable>("TestClass");
Debug.Log(table.Get<int>("testInt"));
Debug.Log(table.Get<bool>("testBool"));
Debug.Log(table.Get<float>("testFloat"));
Debug.Log(table.Get<string>("testString"));
table.Get<LuaFunction>("testFun").Call();

table.Set("testInt", 55);
Debug.Log(table.Get<int>("testInt"));

LuaTable table2 = LuaManager.Instance.Global.Get<LuaTable>("TestClass");
Debug.Log(table2.Get<int>("testInt"));

```

![[assets/image-20240203020319-n1ly0vh.png]]

### LuaTable的销毁

当`LuaTable`的调用完毕时，应当手动销毁，否则将一直占用内存，造成内存泄露，`LuaFunction`同理  
Lua解析器的`tick()`就是会释放我们没有手动销毁的`LuaTable`，`LuaFunction`

```c#
table.Dispose();
table2.Dispose();
```
