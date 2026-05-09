---
title: UM2L1——IDEA的语言设置、字体设置以及Java注释
date: 2024-03-31T12:59:31Z
---

# UM2L1——IDEA的语言设置、字体设置以及Java注释

## 本章代码关键字

```java
//单行注释

/*多行
  注释*/

/**文档注释
 * 一般用来注释函数和类
 * 类似与C#的///注释
 */
```

## Java的控制台输出

Java 的控制台输出方法为 `System.out.println()`

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

输出：

```java
Hello, World!
```

## 编译执行当前文件的代码

在要执行的源代码文件里，在类中加上 `main` 函数，然后在右上角选择当前文件，即可运行

```java
public class Test {
    public static void main(String[] args) {
        System.out.println("Test");
    }
}
```

![[assets/image-20240331131118-067mzhu.png]]

## 设置IDEA界面为中文

File —— Setting —— Plugins，在插件市场上搜索并安装中文插件即可，安装完毕后，重启 IDEA 即可

![[assets/image-20240331131405-xu35zes.png]]

如果对 IDEA 界面的字体不满意，点击：外观与行为 —— 外观，即可设置界面的字体

![[assets/image-20240331132839-epga70k.png]]

## 设置IDEA编辑器字体和大小

文件 —— 设置 —— 编辑器 —— 字体，即可调整 IDEA 的字体与大小

![[assets/image-20240331131545-tez7brp.png]]

## Java的注释

Java有三种注释方法

```java
//单行注释
```

```java
/*多行
  注释*/
```

```java
/**文档注释
 * 一般用来注释函数和类
 * 类似与C#的///注释
 */

/**
 * 主函数
 * @param args 传入参数
 */
public static void main(String[] args) {
    System.out.println("Test");
}
```

文档注释效果：

![[assets/image-20240331132258-fkr38de.png]]

## 设置 IDEA 编辑器内注释的颜色

文件 —— 设置 —— 编辑器 —— 配色方案 —— 语言默认设置，即可调整包括注释在内的任何语句配色方案

![[assets/image-20240331132727-ztx6t7y.png]]

## 折叠代码

Java 代码和 C# 代码不同，Java 没有 `#region` 这样可以折叠代码的预处理器指令  
我们可以借助 IDEA 的折叠代码功能来折叠特定的内容

选中代码 —— 右键 —— 折叠 —— 折叠选择/移除区域

![[assets/image-20240331133251-97xfrt9.png]]

## 设置文件编码

文件 —— 设置 —— 编辑器 —— 文件编码，将下面的内容全部设置为 UTF-8 即可

![[assets/image-20240331133508-3mqxqx6.png]]
