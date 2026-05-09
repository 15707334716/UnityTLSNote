---
title: U2L2——Mathf三角函数
date: 2023-07-11T00:27:57Z
---

# U2L2——Mathf三角函数

`Mathf`类包含了计算三角函数的方法

**注意：Mathf中的三角函数相关函数，传入的函数一定是需要弧度值！！！** （180°=1π）

## 三角函数的相关知识

> **三角函数**是[基本初等函数](https://baike.baidu.com/item/%E5%9F%BA%E6%9C%AC%E5%88%9D%E7%AD%89%E5%87%BD%E6%95%B0/6608669?fromModule=lemma_inlink)之一 **，**   
> 是以角度（数学上最常用弧度制，下同）为[自变量](https://baike.baidu.com/item/%E8%87%AA%E5%8F%98%E9%87%8F/6895256?fromModule=lemma_inlink)，角度对应[任意角](https://baike.baidu.com/item/%E4%BB%BB%E6%84%8F%E8%A7%92/448676?fromModule=lemma_inlink)终边与[单位圆](https://baike.baidu.com/item/%E5%8D%95%E4%BD%8D%E5%9C%86/2487023?fromModule=lemma_inlink)交点坐标或其比值为[因变量](https://baike.baidu.com/item/%E5%9B%A0%E5%8F%98%E9%87%8F?fromModule=lemma_inlink)的函数。  
> 也可以等价地用与[单位圆](https://baike.baidu.com/item/%E5%8D%95%E4%BD%8D%E5%9C%86/2487023?fromModule=lemma_inlink)有关的各种线段的长度来定义。
>
> [三角函数（数学名词）_百度百科 (baidu.com)](https://baike.baidu.com/item/%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0/1652457)

|**基本函数**|**英文**|**缩写**|**表达式**|**语言描述**|
| :-: | :-: | :-: | :-: | :------------: |
|[正弦函数](https://baike.baidu.com/item/%E6%AD%A3%E5%BC%A6%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***sine***|*sin*|*a/c*| *∠A*的对边比斜边|
|[余弦函数](https://baike.baidu.com/item/%E4%BD%99%E5%BC%A6%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***cosine***|*cos*|*b/c*| *∠A*的邻边比斜边|
|[正切函数](https://baike.baidu.com/item/%E6%AD%A3%E5%88%87%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***tangent***|*tan*|*a/b*| *∠A*的对边比邻边|
|[余切函数](https://baike.baidu.com/item/%E4%BD%99%E5%88%87%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***cotangent***|*cot*|*b/a*| *∠A*的邻边比对边|
|[正割函数](https://baike.baidu.com/item/%E6%AD%A3%E5%89%B2%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***secant***|*sec*|*c/b*| *∠A*的斜边比邻边|
|[余割函数](https://baike.baidu.com/item/%E4%BD%99%E5%89%B2%E5%87%BD%E6%95%B0?fromModule=lemma_inlink)|***cosecant***|*csc*|*c/a*| *∠A*的斜边比对边|

![[assets/image-20230711003438-yn649jz.png]]

> **反三角函数**是一种[基本初等函数](https://baike.baidu.com/item/%E5%9F%BA%E6%9C%AC%E5%88%9D%E7%AD%89%E5%87%BD%E6%95%B0/6608669?fromModule=lemma_inlink)。  
> 它是[反正弦](https://baike.baidu.com/item/%E5%8F%8D%E6%AD%A3%E5%BC%A6/10808615?fromModule=lemma_inlink)arcsin x，[反余弦](https://baike.baidu.com/item/%E5%8F%8D%E4%BD%99%E5%BC%A6/10808622?fromModule=lemma_inlink)arccos x，反正切arctan x，反余切arccot x，反正割arcsec x，反余割arccsc x这些函数的统称，  
> 各自表示其正弦、余弦、正切、余切 ，正割，余割为x的角
>
> [反三角函数_百度百科 (baidu.com)](https://baike.baidu.com/item/%E5%8F%8D%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0?fromModule=lemma_search-box)

**反三角函数就是三角函数的反函数**，**三角函数是通过角度求值，** **<u>反三角函数是通过值求角度</u>**

## 本章代码关键字

```c#
Mathf.Rad2Deg	//弧度转角度的常量
Mathf.Deg2Rad	//角度转弧度的常量
Mathf.Sin()		//正弦函数
Mathf.Cos()		//余弦函数
Mathf.ASin()	//反正弦函数
Mathf.Acos()	//反余弦函数
```

## 弧度，角度相互转化

### 弧度转角度

```c#
float rad = 1;
float anger = rad * Mathf.Rad2Deg;
print(anger);
```

### 角度转弧度

```c#
anger = 1;
rad = anger * Mathf.Deg2Rad;
print(rad);
```

## 三角函数

### 正弦函数

**注意：** **`Mathf`****中的三角函数相关函数，传入的函数一定是需要弧度值！！！** 

```c#
print(Mathf.Sin(30 * Mathf.Deg2Rad));
```

### 余弦函数

**注意：** **`Mathf`****中的三角函数相关函数，传入的函数一定是需要弧度值！！！** 

```c#
print(Mathf.Cos(60 * Mathf.Deg2Rad));
```

## 反三角函数

反三角函数得到的结果是 正弦值和余弦值对应的弧度

```c#
rad = Mathf.Asin(0.5f); //这里对应的是30度的正弦值
print(rad * Mathf.Rad2Deg);
rad = Mathf.Acos(0.5f); //这里对应的是30度的余弦值
print(rad * Mathf.Rad2Deg); 
```


