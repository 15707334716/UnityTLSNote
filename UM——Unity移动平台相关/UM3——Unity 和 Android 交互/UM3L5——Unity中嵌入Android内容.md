---
title: UM3L5——Unity中嵌入Android内容
date: 2024-04-02T22:16:41Z
---

# UM3L5——Unity中嵌入Android内容

# Unity中嵌入Android内容

从 UM3L4——Android开发必备原理 中我们知道  
在 Android 开发中 Activity（活动）就是我们看到的一个界面（屏幕）  
那么所谓的 Unity 中嵌入 Android 内容 就是 通过 Unity 打开 Android 中制作好的 Activity  
让 Unity 可以和 Android 中制作的功能进行交互

注意：学习这部分知识我们只学习Unity如何开启Android中的Activity，具体的安卓开发相关需要自行学习安卓相关知识，不属于本课程范围内！

Unity 中嵌入 Android 内容的关键点就是：最终打包时，我们需要在 Unity 中打包出安卓工程包后再使用 Android Studio 进行打包  
根据各种报错信息来一步步的解决问题，缺少什么就添加什么，配置有问题就修改配置

如果以后有需求需要嵌入安卓相关内容，那么需要系统的学习一些安卓开发的相关知识，可以购买一些安卓开发相关书籍来学习

## Activity 创建

在 Android 项目中新建一个 Activity 并生成 aar 包

1. 打开之前学习Unity和Android交互中建立的 Android 工程
2. 在 `com.taikr.mytestgame` 上点击右键，新建一个空的 Activity

    ![[assets/image-20240402224405-xkdjfsm.png]]

    打开对应的 xml，在 Activity 内随便布局一些控件即可：

    ![[assets/image-20240402224550-a1ac1gf.png]]
3. 检查 `AndroidManifest.xml` 中是否多出了对应的 Activity 配置

    ![[assets/image-20240402224433-vm3uvsw.png]]
4. 在 MainActivity 中添加函数，用于打开新建的 Activity

    ```java
    package com.taikr.mytestgame;

    import android.content.Intent;
    import android.os.Bundle;

    import com.unity3d.player.UnityPlayer;
    import com.unity3d.player.UnityPlayerActivity;

    public class MainActivity extends UnityPlayerActivity {
        //用于测试的成员变量相关
        public int testI;
        public static int testStaticI = 20;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            // setContentView(R.layout.activity_main);
        }

        //用于测试的成员函数
        public String TestFun() {
            //在返回之前 先调用Unity当中的某个函数
            UnityPlayer.UnitySendMessage("ACU", "TestAndroidCallUnity", "你好Unity");
            return "String";
        }

        //用于测试的静态成员函数
        public static String TestStaticFun() {
            return "TestStaticFun";
        }

        //打开一个Activity（界面、屏幕、窗口）
        public void OpenActivity() {
            //创建一个意图对象，传入自己和要打开的Activity
            Intent intent = new Intent(this, AndroidActivity.class);
            //打开Activity
            startActivity(intent);
        }
    }
    ```
5. 生成 aar 包

## Unity中进行交互处理

将 aar 包导入 Unity 后进行相关设置后导出包

1. 按照之前讲解的知识点，删除 aar 包中需要删除的内容
2. 书写对应交互逻辑，用于测试打开 Android 中的 Activity

    在场景上创建一个 UI 按钮，点击后，打开 Android 中的 Activity  
    值得一提的是，对于需要复用的 `AndroidJavaClass` 和 `AndroidJavaObject`，可以使用成员变量存储起来  
    但是一旦交互完毕后就必须要主动去销毁 `Dispose()` 并释放它

    ```c#
    using UnityEngine;
    using UnityEngine.UI;

    public class AndroidTest : MonoBehaviour
    {
        public Text txtOld;
        public Text txtNew;
        public Text txtStaticOld;
        public Text txtStaticNew;
        public Text txtTestFun;
        public Text txtTestStaticFun;
        public Button btnOpen;

        AndroidJavaClass javaClass;
        AndroidJavaObject javaObj;

        void Start()
        {
            javaClass = new AndroidJavaClass("com.unity3d.player.UnityPlayer");
            javaObj = javaClass.GetStatic<AndroidJavaObject>("currentActivity");

            //成员变量的获取和改变
            int i = javaObj.Get<int>("testI");
            txtOld.text = i.ToString();
            javaObj.Set<int>("testI", 11);
            i = javaObj.Get<int>("testI");
            txtNew.text = i.ToString();
            //静态成员变量的获取和改变
            int staticI = javaObj.GetStatic<int>("testStaticI");
            txtStaticOld.text = staticI.ToString();
            javaObj.SetStatic<int>("testStaticI", 21);
            staticI = javaObj.GetStatic<int>("testStaticI");
            txtStaticNew.text = staticI.ToString();

            //调用有返回值的成员函数
            string testFunStr = javaObj.Call<string>("TestFun");
            txtTestFun.text = testFunStr;

            //调用有返回值的静态函数
            string testStaticFunStr = javaObj.CallStatic<string>("TestStaticFun");
            txtTestStaticFun.text = testStaticFunStr;

            //打开嵌入到Unity内的安卓的Activity
            btnOpen.onClick.AddListener(() =>
            {
                javaObj.Call("OpenActivity");
            });
        }

        private void OnDestroy()
        {
            //不用了以后，就必须要销毁掉
            javaClass.Dispose();
            javaClass = null;
            javaObj.Dispose();
            javaObj = null;
        }
    }
    ```
3. 在 Unity 中导出 Android Studio 工程，用 Android Studio 打开

> 注意：
>
> 如果要实现内嵌 Android Activity，我们需要**在 Unity 中导出安卓工程包后使用 Android Studio 进行打包**  
> 主要原因是，**Unity 中无法下载关联的相关包，会导致打包出去的内容报错**

## 使用Android Studio打包

使用 Android Studio 打开我们通过 Unity 生成的 Android 工程  
利用 之前学习的Android Studio打包 的相关知识，进行构建，打包  
根据报错，来针对性的进行修改和配置

可能出现的报错：

1. 打包出去后，运行后闪退，找不到对应类

    解决方案：引用缺失的包，重新打包
2. 安装后出现两个图标

    ![[assets/Screenshot_20240406_224759_com.huawei.android.lau-20240406224819-tz1sm39.png]]

    解决方案：修改AndroidManifest.xml配置文件，移除LAUNCHER相关配置

    ![[assets/image-20240402230656-hahi4wy.png]]
3. 界面 xml 报错，大量报错，且发现 Activity 无法显示

    解决方案：需要修改构建配置文件 加一个对应的引用 然后还需要在属性配置当中允许使用 Androidx

    ![[assets/image-20240402225515-4vpb2gy.png]]

    这段话可以复制自创建 arr 包的工程内的 `build.gradle`

    ![[assets/image-20240402225610-z2wh9dp.png]]

    然后，在 `gradle.properties` 内添加 允许使用 Androidx 语句

    ![[assets/image-20240402225713-9u8lm69.png]]
4. 如果出现了 Appcompat 报错

    解决方案：

    1. 修改配置文件 加一个 `android:theme = "@style/Theme.AppCompat.Dialog"`
    2. 让我们新建的 Activity 直接继承 Activity

等等（根据具体报错内容，查询资料进行解决）

如果以上错误都没有再度出现了，安装生成的 apk 到真机或者模拟器上，查看效果：

![[assets/Screenshot_20240402_231059_com.taikr.mytestgame-20240402231125-rtlc5q8.jpg]]

点击 `打开嵌入到Unity的安卓Activity` 按钮后进入这个页面：

![[assets/Screenshot_20240402_231103_com.taikr.mytestgame-20240402231158-75arsab.jpg]]

至此，Unity 中嵌入 Android 内容就已经完成
