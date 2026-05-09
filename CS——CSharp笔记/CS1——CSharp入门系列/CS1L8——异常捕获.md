---
title: CS1L8——异常捕获
date: 2023-06-14T20:04:49Z
---

# CS1L8——异常捕获

# 异常捕获

通过异常捕获，避免当代码报错时，程序直接卡死，基本语法如下：

## 关键字

```c#
//必备部分
try
{
    //将希望进行异常捕获的代码块，放入try中
    //如果程序报错，进入catch代码块
}
catch(Exception ex)
{
    //如果try部分报错，会执行该代码块
    //(Exception ex)将错误信息定义到ex内，得到具体错误消息，便于跟踪错误
}
//可选部分
finally
{
    //不管有没有出错最终都会执行的代码块
}
//注意：异常捕获代码基本结构不需要加;，内部的代码逻辑需要加;
```

### 异常捕获的例子

```c#
namespace lesson8异常捕获
{
    internal class Program
    {
        static void Main(string[] args)
        {
            [[region]] 异常捕获实际例子
            try
            {
                Console.WriteLine("请输入数字");
                string str = Console.ReadLine();
                int i = int.Parse(str);
                Console.WriteLine(i);
            }
            catch
            {
                Console.WriteLine("你输入了不合法的数字");
            }
            finally
            {
                Console.WriteLine("执行完毕");
            }
            [[endregion]]
        }
    }
}
```

输出：

```c#
请输入数字a			//这里填写了a
你输入了不合法的数字
执行完毕
```

## 本课源代码

```c#
namespace lesson8异常捕获
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("异常捕获");
            //通过异常捕获，避免当代码报错时，程序直接卡死
            [[region]] 异常捕获基本语法
            //必备部分
            try
            {
                //将希望进行异常捕获的代码块，放入try中
                //如果程序报错，进入catch代码块
            }
            catch(Exception ex)
            {
                //如果try部分报错，会执行该代码块
                //(Exception ex)将错误信息定义到ex内，得到具体错误消息，便于跟踪错误
            }
            //可选部分
            finally
            {
                //不管有没有出错最终都会执行的代码块
            }
            //注意：异常捕获代码基本结构不需要加;，内部的代码逻辑需要加;
            [[endregion]]

            [[region]] 异常捕获实际例子
            try
            {
                Console.WriteLine("请输入数字");
                string str = Console.ReadLine();
                int i = int.Parse(str);
                Console.WriteLine(i);
            }
            catch
            {
                Console.WriteLine("你输入了不合法的数字");
            }
            finally
            {
                Console.WriteLine("执行完毕");
            }
            [[endregion]]

            [[region]] 练习
            try
            {
                Console.WriteLine("请输入数字");
                string str = Console.ReadLine();
                int i = int.Parse(str);
                Console.WriteLine(i);
            }
            catch
            {
                Console.WriteLine("你输入了不合法的数字");
            }
            finally
            {
                Console.WriteLine("执行完毕");
            }

            try
            {
                Console.Write("请输入姓名:");
                string name = Console.ReadLine();
                Console.WriteLine("请输入语文成绩:");
                int Chinese = int.Parse(Console.ReadLine());
                Console.Write("请输入数学成绩:");
                int Math = int.Parse(Console.ReadLine());
                Console.Write("请输入英语成绩:");
                int English = int.Parse(Console.ReadLine());
            }
            catch
            {
                Console.WriteLine("你输入的内容有误");
            }
            [[endregion]]
        }
    }
}
```
