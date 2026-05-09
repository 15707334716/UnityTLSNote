---
title: U3L16-2-c——Spine骨骼动画代码相关
date: 2023-08-07T15:18:40Z
---

# U3L16-2-c——Spine骨骼动画代码相关

## 本章代码关键字

```c#
Spine.Unity											//Spine代码相关命名空间
SkeletonAnimation									//Spine骨骼动画类
skeletonAnimation.loop								//Spine骨骼动画的循环属性
skeletonAnimation.AnimationName						//Spine骨骼动画的动画名
skeletonAnimation.AnimationState.SetAnimation()		//立刻播放某个动画的方法
skeletonAnimation.AnimationState.AddAnimation()		//队列播放某个动画的方法
skeletonAnimation.skeleton.ScaleX					//X轴方向缩放，可以用于翻转
skeletonAnimation.skeleton.ScaleY					//Y轴方向缩放，可以用于翻转
skeletonAnimation.AnimationState.Start				//动画开始播放时执行的事件
skeletonAnimation.AnimationState.End				//动画中断或者清除时的事件
skeletonAnimation.AnimationState.Complete			//动画播放完成的事件
skeletonAnimation.AnimationState.Event				//做动画时添加的自定义事件
[SpineAnimation]									//动画特性，使用该特性的成员变量，在inspector窗口上可以直接选择动画
[SpineBone]											//骨骼特性，使用该特性的成员变量，在inspector窗口上可以直接选择骨骼或者IK点
[SpineSlot]											//插件特性，使用该特性的成员变量，在inspector窗口上可以直接选择插槽
[SpineAttachment]									//附件特性，使用该特性的成员变量，在inspector窗口上可以直接选择附件
skeletonAnimation.skeleton.FindBone()				//获取骨骼方法
skeletonAnimation.skeleton.SetAttachment()			//获取插槽附件方法
```

## 动画播放

引用 Spine 代码相关 需要先引入命名空间 `Spine.Unity`

```c#
using Spine.Unity;
using UnityEngine;

public class Lesson45 : MonoBehaviour
{
    private SkeletonAnimation skeletonAnimation;

    void Start()
    {
        skeletonAnimation = GetComponent<SkeletonAnimation>();
    }
}
```

### 直接改变 SkeletonAnimation 中参数

**注意！一定要先设置循环，再修改动画名，循环设置才会成功！** 

```c#
skeletonAnimation.loop = true;
skeletonAnimation.AnimationName = "jump";
```

### 使用SkeletonAnimation中动画状态改变的函数

#### 立刻播放

第一个参数是索引，一般是 0；第二个参数是动画名；第三个参数是是否循环

```c#
skeletonAnimation.AnimationState.SetAnimation(0, "jump", false);
```

#### 队列播放

顾名思义，就是等待上一个动画播放完成后再播放动画

第四个参数是延迟时间

```c#
skeletonAnimation.AnimationState.AddAnimation(0, "walk", true, 0);
```

## 转向

1 是正向，-1 就是负向，`ScaleY` 同理

```c#
skeletonAnimation.skeleton.ScaleX = -1;
skeletonAnimation.skeleton.ScaleY = 1;
```

## 动画事件

以下的每个事件添加的函数都需要一个参数 `t`

### 动画开始播放

```c#
skeletonAnimation.AnimationState.Start += (t) =>
{
    print(skeletonAnimation.AnimationName + "动画开始播放");
};
```

### 动画被中断或者清除

```c#
skeletonAnimation.AnimationState.End += (t) =>
{
    print(skeletonAnimation.AnimationName + "动画中断或者清除");
};
```

### 播放完成

```c#
skeletonAnimation.AnimationState.Complete += (t) =>
{
    print(skeletonAnimation.AnimationName + "动画播放完成");
};
```

### 做动画时添加的自定义事件

自定义事件的 Spine 动画制作时添加的事件，我们可以在第二个参数里使用它

```c#
skeletonAnimation.AnimationState.Event += (t, e) =>
{
    print(skeletonAnimation.AnimationName + "自定义事件");
};
```

## 便携特性

### 动画特性

用来申明成员变量，使用该特性的成员变量，在 inspector 窗口上可以直接选择**动画**，得到该**动画**的名字，而无需再手动写字符串

这样，在使用一些需要传入 **动画** 的名字字符串 作为参数的方法里，可以直接使用这个成员变量，而不用再写字符串

```c#
[SpineAnimation]
public string jumpName;

void Start()
{
    skeletonAnimation.AnimationState.SetAnimation(0, jumpName, false);
}
```

### 骨骼特性

用来申明成员变量，使用该特性的成员变量，在 inspector 窗口上可以直接选择**骨骼或者 IK 点**，得到该**骨骼或者 IK 点**的名字，而无需再手动写字符串

这样，在使用一些需要传入 **骨骼或者 IK 点的**名字字符串 作为参数的方法里，可以直接使用这个成员变量，而不用再写字符串

```c#
[SpineBone]
public string BoneName;
```

### 插槽特性

用来申明成员变量，使用该特性的成员变量，在 inspector 窗口上可以直接选择**插槽**，得到该**插槽**的名字，而无需再手动写字符串

这样，在使用一些需要传入 **插槽的**名字字符串 作为参数的方法里，可以直接使用这个成员变量，而不用再写字符串

```c#
[SpineSlot]
public string slotName;
```

### 附件特性

用来申明成员变量，使用该特性的成员变量，在 inspector 窗口上可以直接选择**附件**，得到该**附件**的名字，而无需再手动写字符串

这样，在使用一些需要传入 **附件的**名字字符串 作为参数的方法里，可以直接使用这个成员变量，而不用再写字符串

```c#
[SpineAttachment]
public string attachmentName;
```

## 获取骨骼、设置插槽附件

### 获取骨骼

可以用这个调整骨骼的各种信息

```c#
Bone bone = skeletonAnimation.skeleton.FindBone(boneName);
```

### 设置插槽附件

第一个参数是 要设置附件的插槽，第二个参数是 要设置的附件，用这个可以实现换装

```c#
skeletonAnimation.skeleton.SetAttachment(slotName, attachmentName);
```

## 在UI中使用

涉及一部分 UGUI 的内容，拖入 Spine 骨骼动画时选择 UI，然后拖到 Canvas 对象下，即可显示出来，并可以使用 `RectTransform`


