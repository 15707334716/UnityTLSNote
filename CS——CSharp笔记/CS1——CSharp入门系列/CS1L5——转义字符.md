---
title: CS1L5——转义字符
date: 2023-06-14T18:51:18Z
---

# CS1L5——转义字符

# 转义字符

转义字符是字符串的一部分，用来表示一些特殊含义的字符，在字符串中表现、单引号、引号、空行

### 固定写法

```c#
//固定写法
// \字符
// \与 不同的字符 组合有不同的含义，例如：
string str1 = "\n"
```

### 常用的转义字符

- #### 单引号 `\'`

  ```c#
  str = "hh\'hh\'hh";
  ```

  输出：

  ```c#
  hh'hh'hh
  ```
- #### 双引号 `\"`

  ```c#
  str = "\"hhh\"";
  ```

  输出：

  ```c#
  "hhh"
  ```
- #### 斜杠 `\\`

  ```c#
  str = "hh\\hh";
  ```

  输出：

  ```c#
  hh\hh
  ```

### 不常用的转义字符

- #### 制表符（tab）`\t`

  ```c#
  str = "h\th";
  ```

  输出：

  ```c#
  h	h
  ```
- #### 退格（backspace）`\b`

  ```c#
  str = "hh\bh";
  ```

  输出：

  ```c#
  hh
  ```
- #### 空字符（一般用于占位）`\0`

  在 C 语言里是字符串的结束符，但在 C# 中不是，只是单纯的空字符

  ```c#
  str = "h\0h";
  ```

  输出：

  ```c#
  hh
  ```
- #### 警报音 `\a`

  ```c#
  str = "alart\a";
  ```

### 取消转义字符

```c#
str = "这是没取消\n转义字符";
str = @"这是取消\n转义字符";
```

输出：

```c#
这是没取消
转义字符
这是取消\n转义字符
```

## 本课源代码

```c#
namespace lesson5转义字符
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("lesson5转义字符");
            Console.WriteLine("转义字符是字符串的一部分，用来表示一些特殊含义的字符");
            Console.WriteLine("在字符串中表现 单引号 引号 空行");
            [[region]] 固定写法
            //固定写法
            // \字符
            // \与 不同的字符 组合有不同的含义
            [[endregion]]
            [[region]] 转义字符例子
            string str = " ";

            //常用的转义字符
            // 单引号 \'
            str = "hh\'hh\'hh";
            Console.WriteLine(str);
            // 双引号 \"
            str = "\"hhh\"";
            Console.WriteLine(str);
            // 换行 \n
            str = "hh\nhh";
            Console.WriteLine(str);
            // 斜杠 \\
            str = "hh\\hh";
            Console.WriteLine(str);

            //不常用的转义字符
            // 制表符（tab）\t
            str = "h\th";
            Console.WriteLine(str);
            // 退格（backspace）\b
            str = "hh\bh";
            Console.WriteLine(str);
            // 空字符（一般用于占位）\0
            str = "h\0h";
            Console.WriteLine(str);
            // 警报音 \a
            str = "alart\a";
            Console.WriteLine(str);

            //取消转义字符
            str = "这是没取消\n转义字符";
            Console.WriteLine(str);
            str = @"这是取消\n转义字符";
            Console.WriteLine(str);
            [[endregion]]                                 
        }
    }
}
```
