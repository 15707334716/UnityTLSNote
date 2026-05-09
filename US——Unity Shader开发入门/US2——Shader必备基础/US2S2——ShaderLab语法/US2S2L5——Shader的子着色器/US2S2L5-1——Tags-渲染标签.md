---
title: US2S2L5-1——Tags-渲染标签
date: 2024-06-12T19:26:29Z
---

# US2S2L5-1——Tags-渲染标签

> ## 回顾：SubShader的基本构成
>
> SubShader语句块中主要由3部分构成：渲染标签，渲染状态，n个渲染通道
>
> ```c#
>             |--------Tags(渲染标签)
>             |--------States(渲染状态)
> SubShader---|--------Pass(渲染通道1)
>             |--------Pass(渲染通道2)
>             |--------....(渲染通道n)
> ```

## 本章代码关键字

```c#
Tags { }				//标签块，可以声明一系列标签名与标签值的键值对
"Queue"					//这个标签会确定物体的渲染顺序
	"Background"			//最早被渲染的物体的队列，一般用来渲染天空盒或者背景，队列号1000
	"Geometry"				//不透明的几何体通常使用该队列，当没有声明渲染队列时，Unity会默认使用这个队列，队列号2000
	"AlphaTest"				//有透明通道的，需要进行Alpha测试的几何体会使用该队列，队列号2450
	"Transparent"			//该队列中几何体按照由远到近的顺序进行绘制，半透明物体的渲染队列，所有进行透明混合的几何体都应该使用该队列，队列号3000
	"Overlay"				//用是放在最后渲染的队列，常用于叠加渲染的效果，比如镜头光晕等，队列号4000
"RenderType"			//对着色器进行分类，之后可以用于着色器替换功能
	"Opaque"				//不透明的，用于普通Shader，比如：不透明、自发光、反射等
	"Transparent"			//透明的，用于半透明Shader，比如：透明、粒子
	"TransparentCutout"		//透明切割，用于透明测试Shader，比如：植物叶子
	"Background"			//背景，用于天空盒Shader
	"Overlay"				//覆盖，用于GUI纹理、Halo（光环）、Flare（光晕）
"DisableBatching"		//是否禁用批处理，默认为False对于使用了模型空间顶点数据的特殊的Shader才会禁用批处理
"ForceNoShadowCasting"	//控制该SubShader的物体是否会投射阴影，默认为False
"IgnoreProjector"		//物体是否忽略Projector（投影机）的投射，默认为False，一般半透明Shader需要开启该标签
"CanUseSpriteAtlas"		//想要将该SubShader用于Sprite时，将该标签设置为False
"PreviewType"			//材质在预览窗口默认为球形，如果想要改变为平面或天空盒，只需要改变预览标签即可
	"Panel"					//平面
	"SkyBox"				//天空盒
```

# 子着色器的渲染标签

通过标签来确定什么时候以及如何对物体进行渲染

```c#
SubShader
{
    Tags{ "标签名1" = "标签值1" "标签名2" = "标签值2" "标签名2" = "标签值2" .......}
}
//或者是这种形式分割
SubShader
{
    Tags 
    { 
        "RenderType"="Opaque" 
        "" = ""
    }
}
```

渲染标签是通过键值对的形式进行声明的，并且没有数量限制，可以使用任意多个标签，用空格或换行进行分割

渲染标签其实都是以键值对的形式出现的配置，键和值都是字符串类型  
这些渲染标签是 `SubShader` 和渲染引擎之间的沟通桥梁  
我们可以利用渲染标签来告诉Unity我们希望**<u>如何以及何时渲染这个对象</u>**

## 渲染标签的注意事项

以下这些标签只能在 `SubShader` 语句块中声明  
之后讲解的Pass渲染通道语句块中也可以声明渲染标签  
但本章的渲染标签都不能在Pass中声明  
Pass中有自己专门的标签类型，会在`Pass`语句块内讲解

## 渲染队列Queue

主要作用：这个标签会确定物体的渲染顺序

```c#
Tags{ "Queue" = "标签值" }
```

常用Unity预先定义好的渲染队列标签值如下：

1. `Background` - 背景（队列号:1000）

    最早被渲染的物体的队列，一般用来渲染天空盒或者背景  

    ```c#
    Tags{ "Queue" = "Background" }
    ```

    当 `Queue` 标签设置为 `Background` 时，使用该 Shader 的材质默认的渲染队列为1000

    ![[assets/image-20240612194819-z8grfk6.png]]

    > 注意！天空盒的渲染顺序有特殊规则，可见下文：关于天空盒的渲染时机
    >
2. `Geometry` - 几何（队列号:2000）

    不透明的几何体通常使用该队列，**当没有声明渲染队列时，Unity会默认使用这个队列**  

    ```c#
    Tags{ "Queue" = "Geometry" }
    ```

    当`Queue`标签设置为`Geometry`或者不声明`Queue`标签时，使用该Shader的材质默认的渲染队列为2000

    ![[assets/image-20240612194946-q8xvgen.png]]
3. `AlphaTest` - 透明测试（队列号:2450）

    有透明通道的，需要进行Alpha测试的几何体会使用该队列  
    当所有 `Geometry` 队列实体绘制完后再绘制 `AlphaTest` 队列，效率更高

    ```c#
    Tags{ "Queue" = "AlphaTest" }
    ```

    当`Queue`标签设置为`AlphaTest`时，使用该Shader的材质默认的渲染队列为2450

    ![[assets/image-20240612195221-5iump93.png]]
4. `Transparent` - 透明的（队列号:3000）

    该队列中几何体按照由远到近的顺序进行绘制，半透明物体的渲染队列，  
    所有进行透明混合的几何体都应该使用该队列，比如：玻璃材质，粒子特效等

    ```c#
    Tags{ "Queue" = "Transparent" }
    ```

    当`Queue`标签设置为`Transparent`时，使用该Shader的材质默认的渲染队列为3000

    ![[assets/image-20240612195350-qjelt4i.png]]
5. `Overlay` - 覆盖（队列号:4000）

    用是放在最后渲染的队列，常用于叠加渲染的效果，比如镜头光晕等  

    ```c#
    Tags{ "Queue" = "Overlay" }
    ```

    当`Queue`标签设置为`Overlay`时，使用该Shader的材质默认的渲染队列为4000

    ![[assets/image-20240612195524-7lrta14.png]]
6. 自定义队列  

    基于Unity预先定义好的这些渲染队列标签来进行加减运算来定义自己的渲染队列

    自定义队列在一些特殊情况下，特别有用，  
    比如 一些水的渲染 想要在不透明物体之后，半透明物体之前进行渲染，就可以自定义

    注意：  
    自定义队列只能基于预先定义好的各类型进行计算，不能在Shader中直接赋值数字  
    如果<u>实在想要直接赋值数字，可以在材质面板中进行设置：</u>  
    ![[assets/image-20240612200227-945znvq.png]]  
    以及，再对某个预先定义好的各类型进行计算时，<u>不可以在符号之间加空格，也就是不能写成类似于这种形式</u><u>`Geometry - 1`</u>

    比如：  

    ```c#
    Tags{ "Queue" = "Geometry+1" }    	// 代表的队列号就是 2001
    ```

    ![[assets/image-20240612195722-u1knm4q.png]]

    ```c#
    Tags{ "Queue" = "Transparent-1" }	// 代表的队列号就是 2999
    ```

    ![[assets/image-20240612195838-hxqsdtl.png]]

### 关于天空盒的渲染时机

虽然天空盒的渲染队列值更小，意味着它会更先渲染。  
**但是实际上天空盒的渲染是在一个特殊的阶段完成的，而不是严格按照渲染队列的顺序执行。**   
它会晚于不透明物体渲染后被渲染。

即实际顺序为：背景 ——> 几何 ——> 天空盒 ——> 透明测试 ——> 透明的 ——> 覆盖

Unity采用的一种优化策略，确保不透明物体（例如地形和建筑）首先被渲染。  
由于这些物体通常会覆盖大部分场景，Unity可以通过延迟天空盒的渲染避免不必要的计算，  
确保只有那些没有被不透明物体覆盖的像素才会最终显示天空盒。

不过这一点即使没有强调，它也不太影响我们的对渲染顺序的理解。

也无需担心后渲染的天空盒会覆盖不透明物体首先被渲染，  
因为天空盒不进行如何深度写入，不参与深度测试，这意味着天空盒的片元总是被覆盖的，  
关于深度测试，详见：逐片元操作中的深度测试流程

## 渲染类型RenderType

主要作用：对着色器进行分类，**<u>之后可以用于着色器替换功能</u>**  
摄像机上有对应的API，**可以指定这个渲染类型来替换成别的着色器**

```c#
Tags{ "RenderType" = "标签值" }
```

修改该标签不会影响材质Inspector窗口的显示

常用Unity预先定义好的渲染类型标签值：

1. `Opaque` - 不透明的

    用于普通Shader，比如：不透明、自发光、反射等

    ```c#
    Tags { "RenderType" = "Opaque" }
    ```
2. `Transparent` - 透明的

    用于半透明Shader，比如：透明、粒子

    ```c#
    Tags { "RenderType" = "Transparent" }
    ```
3. `TransparentCutout` - 透明切割

    用于透明测试Shader，比如：植物叶子

    关于透明测试，详见：US3S3L4——透明度测试

    ```c#
    Tags { "RenderType" = "TransparentCutout" }
    ```
4. `Background` - 背景

    用于天空盒Shader

    ```c#
    Tags { "RenderType" = "Background" }
    ```
5. `Overlay` - 覆盖

    用于GUI纹理、Halo（光环）、Flare（光晕）

    ```c#
    Tags { "RenderType" = "Overlay" }
    ```

以下标签值了解即可（因为Unity的地形系统不常用）

1. `TreeOpaque` - 用于地形系统中的树干
2. `TreeTransparentCutout` - 用于地形系统中的树叶
3. `TreeBillboard` - 用于地形系统中的Billboarded树
4. `Grass` - 用于地形系统中的草
5. `GrassBillboard` - 用于地形系统中的Billboarded草

## 禁用批处理

主要作用：  
当使用批处理时，模型会被变换到世界空间中，模型空间会被丢弃，  
**这可能会导致某些使用模型空间顶点数据的 Shader 最终无法实现想要的结果
可以通过开启禁用批处理来解决该问题**

例如，制作顶点波动动画的 Shader 就需要使用模型空间的顶点，详见：US3S9L4——顶点波动效果——流动的河流

也就是说，只有直接使用了模型空间顶点数据的特殊的 Shader 才会禁用批处理，才会使用该标签

- **总是禁用批处理**

  ```c#
  Tags{ "DisableBatching" = "True" }
  ```
- **不禁用批处理（默认值）**   

  ```c#
  Tags{ "DisableBatching" = "False" }
  ```
- LOD效果激活时才会禁用批处理，主要用于地形系统上的树，了解即可  

  ```c#
  Tags{ "DisableBatching" = "LODFading" }
  ```

## 禁止阴影投影

主要作用：控制该 `SubShader` 的物体是否会投射阴影

- 不投射阴影

  ```c#
  Tags{ "ForceNoShadowCasting" = "True" }
  ```

  效果如下：![[assets/image-20240612201915-6bwr70f.png]]
- 投射阴影（默认值）  

  ```c#
  Tags{ "ForceNoShadowCasting" = "False" }
  ```

  效果如下：![[assets/image-20240612201808-390e1k0.png]]

## 忽略投影机

主要作用：物体是否受到Projector（投影机）的投射，Projector 是 Unity 中的一个功能

投影器（Projector）是Unity中的一种特殊的光源，  
它用于在场景中投射纹理（Texture）或简单的几何形状（如圆形 或方形）来模拟光照、阴影或其他视觉效果。

忽略 Projector（一般 半透明 Shader 需要开启该标签）

```c#
Tags { "IgnoreProjector" = "True" }
```

不忽略 Projector（默认值）

```c#
Tags { "IgnoreProjector" = "False" }
```

## 其他标签

1. 是否用于精灵  

    想要将该 `SubShader` 用于Sprite时，将该标签设置为 `False`  

    ```c#
    Tags{ "CanUseSpriteAtlas" = "False" }
    ```
2. 预览类型  

    材质在预览窗口默认为球形，如果想要改变为平面或天空盒，只需要改变预览标签即可

    1. 平面  

        ```c#
        Tags{ "PreviewType" = "Panel" }
        ```
    2. 天空盒  

        ```c#
        Tags{ "PreviewType" = "SkyBox" }
        ```


