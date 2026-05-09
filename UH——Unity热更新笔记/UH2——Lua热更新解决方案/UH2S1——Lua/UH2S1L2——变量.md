---
title: UH2S1L2——变量
date: 2024-01-29T01:29:22Z
---

# UH2S1L2——变量

## 本章代码关键字

```lua
nil			--空
number		--数字
string		--字符串
boolean		--布尔值
type()		--获取类型函数，返回字符串
```

## 关于变量声明

Lua的变量声明与C#不同，**是不需要在变量前指定变量类型的**  
它会根据赋值的内容自动判断变量类型，这有点类似于C#中的`var`

```lua
a = 123			--值得一提的是，这样声明出来的是全局变量，貌似在Lua的代码约定里，全局变量首字母要大写，不过学习阶段暂时无所谓这个
```

**lua中使用没有声明过的变量，不会报错，默认值是****`nil`**

```lua
print("**********变量**********")
print(b)
```

输出：

```lua
**********变量**********
nil
```

## 简单变量类型

Lua中的简单变量类型包括：`nil`、`number`、`string`、`boolean`

以后会学习的复杂数据类型包括：

- 函数 `function`
- 表 `table`
- 数据结构 `userdata`
- 协同程序 `thread`(线程)

### nil

有点类似于C#中的`null`，即空

lua中使用没有声明过的变量，不会报错，默认值是`nil`

```lua
print("**********nil**********")
a = nil
print(a)
```

输出：

```lua
**********nil**********
nil
```

### number

所有的数值类型都是`number`，包括整数或者浮点数

```lua
print("**********number**********")
a = 1
print(a)
a = 1.2
print(a)
```

输出：

```lua
**********number**********
1
1.2
```

### string

Lua中没有C#会有的`char`类型，因此字符串的声明用双引号或者单引号都可以

```lua
print("**********string**********")
a = "12312"
print(a)
a = '123'
print(a)
```

输出：

```lua
**********string**********
12312
123
```

### boolean

与C#的`bool`类型没有什么区别，都是表示真假的类型

```lua
print("**********boolean**********")
a = false
print(a)
```

输出：

```lua
**********boolean**********
false
```

## 通过Type()函数获取变量类型

通过`type`函数，我们可以得到变量的类型，通过这个函数返回类型是用`string`表示的

```lua
print("**********type**********")
a = nil
print(type(a))
a = 123
print(type(a))
a = "12312"
print(type(a))
a = false
print(type(a))
print(type(type(a)))
```

输出：

```lua
**********type**********
nil
number
string
boolean
string
```


