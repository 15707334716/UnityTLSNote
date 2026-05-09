---
title: UH2S3L8——访问Lua中table
date: 2024-02-29T15:19:56Z
---

# UH2S3L8——访问Lua中table

## 本章代码关键字

```c#
luaTable.GetLuaFunction()	//获取表中的函数
luaTable.GetTable<>()		//获取表中的表
```

## 访问Lua中table

对于下面用table模拟的Class

```lua
-- lua中的一个自定义table（模拟类）
testClass = {
    testInt = 2,
    testBool = true,
    testFloat = 1.2,
    testString = "123",
    testFun = function()
        print("表中的函数打印")
    end,
    testTable = {
        testTableInt = 111, 
        testTableBool = true, 
    }
}
```

如果要获取表中的变量，直接使用中括号索引获取即可

```c#
LuaTable luaTable = LuaManager.Instance.LuaState.GetTable("testClass");
print(luaTable["testInt"]);
print(luaTable["testBool"]);
print(luaTable["testFloat"]);
print(luaTable["testString"]);
```

![[assets/image-20240229163142-0r7e1ta.png]]

如果要获取表中的函数，直接使用`GetFunction()`方法即可获取

```c#
LuaFunction luaFunction = luaTable.GetLuaFunction("testFun");
luaFunction.Call();
```

![[assets/image-20240229163226-99q5i2z.png]]

如果要获取表中的表，直接使用`GetTable()`方法即可获取

```c#
LuaTable luaTable2 = luaTable.GetTable<LuaTable>("testTable");
print(luaTable2["testTableInt"]);
print(luaTable2["testTableBool"]);
```

![[assets/image-20240229163300-qwvwwef.png]]
