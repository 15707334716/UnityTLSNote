---
title: UF_OLDL5——场景切换模块
date: 2023-08-23T23:50:41Z
---

# UF_OLDL5——场景切换模块

## 关于场景切换

在游戏项目里，切换场景并不是切换到一个已经放好东西的场景上  
而是切换到一个空场景，通过配置文件去动态的加载场景上的物件，通过玩家消息去动态的创建玩家

所以，我们需要一个场景切换模块来提供一个场景切换的公共接口来指定切换场景后应该做什么  
知识点涉及到场景异步加载、协同程序、委托

# 场景切换模块

使用方法：  
场景同步切换，传入场景名和切换场景结束后要执行的方法  
场景异步切换，传入场景名和切换场景结束后要执行的方法，可以用这个来更新进度条等内容  
异步切换时，事件中心会得到“进度表更新”事件，参数包含场景切换进度，可以使用这个来更新进度条

```c#
using System.Collections;
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.SceneManagement;

/// <summary>
/// 场景切换模块
/// </summary>
public class SceneChangeManager : BaseManager<SceneChangeManager>
{

    /// <summary>
    /// 提供给外部的同步切换场景的接口方法
    /// </summary>
    /// <param name="name">要切换到的场景名</param>
    /// <param name="func">切换场景要执行的方法</param>
    public void LoadScene(string name, UnityAction func)
    {
        SceneManager.LoadScene(name);       //场景同步切换
        func();                             //场景切换完成后执行方法
    }

    /// <summary>
    /// 提供给外部的异步切换场景的接口方法
    /// </summary>
    /// <param name="name">要切换的场景名</param>
    /// <param name="func">切换场景切换完毕后要执行的方法</param>
    public void LoadSceneAsync(string name, UnityAction func)
    {
        MonoManager.Instance().StartCoroutine(ReallyLoadSceneAsync(name, func));
    }

    /// <summary>
    /// 异步加载场景的协程使用的迭代器函数
    /// </summary>
    /// <param name="name">要切换的场景名</param>
    /// <param name="func">切换完成后要执行的方法</param>
    /// <returns>协程执行暂停后等待多久再执行</returns>
    private IEnumerator ReallyLoadSceneAsync(string name, UnityAction func)
    {
        AsyncOperation ao = SceneManager.LoadSceneAsync(name);
        while (!ao.isDone)
        {
            //通过事件中心，向外分发进度情况，外面可以通过这个获取当前场景更新进度
            EventCenter.Instance().EventTrigger("进度条更新", ao.progress);
            yield return ao.progress;
        }
        func();                             //场景切换完成后执行方法
    }
}
```
