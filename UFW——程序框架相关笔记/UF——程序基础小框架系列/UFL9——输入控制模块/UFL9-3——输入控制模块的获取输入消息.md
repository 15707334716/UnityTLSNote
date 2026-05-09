---
title: UFL9-3——输入控制模块的获取输入消息
date: 2024-04-22T18:25:26Z
---

# UFL9-3——输入控制模块的获取输入消息

遗留问题：**在真正制作改键功能时，我们应该如何获取到任意键盘或任意鼠标输入来记录对应的输入信息**

## 实现获取输入信息逻辑

在`InputManager`的更新函数中，获取当前输入内容，用委托返回给外部

主要思路：  
当存在某个键按下输入时，**遍历监听****`KeyCode`****枚举中所有键位**，检测是哪个键位输入了  
当没有监听到时，监听鼠标左中右键键位，检测是哪个键位输入了

```c#
//是否开启了输入检测
private bool isCheckInput;
//用于在改键时获取输入信息的委托，只有当Update内获取到信息的时候 再通过委托传递出去
private UnityAction<InputInfo> getInputInfoCallBack;

private InputManager()
{
    MonoManager.Instance.AddUpdateListener(InputUpdate);
}

public void GetInputInfo(UnityAction<InputInfo> callBack)
{
    getInputInfoCallBack = callBack;
}

private void InputUpdate()
{
    //如果外部未开启检测功能，就不检测输入
    if (!isCheckInput)
        return;

    //当委托不为空时，证明想要获取到输入的消息传递给外部
    if (getInputInfoCallBack != null)
    {
        if (Input.anyKeyDown)
        {
            InputInfo inputInfo = null;
            Array keyCodes = Enum.GetValues(typeof(KeyCode));
            foreach (KeyCode inputKey in keyCodes)
            {
                //判断到底是谁被按下了，通过这个的带对应的输入的键盘信息
                if (Input.GetKeyDown(inputKey))
                {
                    inputInfo = new InputInfo(InputInfo.E_InputType.Down, inputKey);
                    break;
                }
            }
            for (int i = 0; i < 3; i++)
            {
                if (Input.GetMouseButtonDown(i))
                {
                    inputInfo = new InputInfo(InputInfo.E_InputType.Down, i);
                    break;
                }
            }
            //把获取到的消息传递到外部，并清空委托
            getInputInfoCallBack.Invoke(inputInfo);
            getInputInfoCallBack = null;
        }
    }
}
```

## 延迟一帧获取

由于**开启检测输入时很可能伴随着键盘或者鼠标输入**，因此我们利用协同程序延迟一帧再进行检测

```c#
//是否开启了输入检测
private bool isCheckInput;
//用于在改键时获取输入信息的委托，只有当Update内获取到信息的时候 再通过委托传递出去
private UnityAction<InputInfo> getInputInfoCallBack;
//是否开始检测输入
private bool isBeginCheckInput = false;

private InputManager()
{
    MonoManager.Instance.AddUpdateListener(InputUpdate);
}

public void GetInputInfo(UnityAction<InputInfo> callBack)
{
    getInputInfoCallBack = callBack;
    MonoManager.Instance.StartCoroutine(BeginCheckInput());
}

public IEnumerator BeginCheckInput()
{
    //延迟一帧再设置为true
    yield return 0;
    isBeginCheckInput = true;
}

private void InputUpdate()
{
    //如果外部未开启检测功能，就不检测输入
    if (!isCheckInput)
        return;

    //当委托不为空时，证明想要获取到输入的消息传递给外部
    if (isBeginCheckInput)
    {
        if (Input.anyKeyDown)
        {
            InputInfo inputInfo = null;
            Array keyCodes = Enum.GetValues(typeof(KeyCode));
            foreach (KeyCode inputKey in keyCodes)
            {
                //判断到底是谁被按下了，通过这个的带对应的输入的键盘信息
                if (Input.GetKeyDown(inputKey))
                {
                    inputInfo = new InputInfo(InputInfo.E_InputType.Down, inputKey);
                    break;
                }
            }
            for (int i = 0; i < 3; i++)
            {
                if (Input.GetMouseButtonDown(i))
                {
                    inputInfo = new InputInfo(InputInfo.E_InputType.Down, i);
                    break;
                }
            }
            //把获取到的消息传递到外部，并清空委托
            getInputInfoCallBack.Invoke(inputInfo);
            getInputInfoCallBack = null;
            //检测一次后就停止检测
            isBeginCheckInput = false;
        }
    }
}
```

## 使用示例

假设要修改技能一事件的输入监听键位

```c#
void Update()
{
    if (Input.GetKeyDown(KeyCode.C))
    {
        print("开始检测输入");
        InputManager.Instance.GetInputInfo((inputInfo) =>
        {
            if (inputInfo.keyOrMouse == InputInfo.E_KeyOrMouse.Key)
            {
                print("键盘输入：" + inputInfo.key);
				InputManager.Instance.ChangeKeyboardInfo(E_EventType.E_Input_Skill1, inputInfo.key, InputInfo.E_InputType.Down);
            }
            else
            {
                print("鼠标输入：" + inputInfo.mouseID);
				InputManager.Instance.ChangeMouseInfo(E_EventType.E_Input_Skill1, inputInfo.mouseID, InputInfo.E_InputType.Down);
            }
        });
    }
}
```

按下C后按下某一个键的输出：![[assets/image-20240422221726-3ugg9ej.png]]

## 具体代码

```c#
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Events;

public class InputManager : BaseManager<InputManager>
{
    private Dictionary<E_EventType, InputInfo> inputDic = new Dictionary<E_EventType, InputInfo>();
    //当前遍历取出的遍历消息
    private InputInfo nowInputInfo;
    //是否开启了输入检测
    private bool isCheckInput;
    //用于在改键时获取输入信息的委托，只有当Update内获取到信息的时候 再通过委托传递出去
    private UnityAction<InputInfo> getInputInfoCallBack;
    //是否开始检测输入
    private bool isBeginCheckInput = false;

    private InputManager()
    {
        MonoManager.Instance.AddUpdateListener(InputUpdate);
    }

    public void GetInputInfo(UnityAction<InputInfo> callBack)
    {
        getInputInfoCallBack = callBack;
        MonoManager.Instance.StartCoroutine(BeginCheckInput());
    }

    public IEnumerator BeginCheckInput()
    {
        //延迟一帧再设置为true
        yield return 0;
        isBeginCheckInput = true;
    }

    private void InputUpdate()
    {
        //如果外部未开启检测功能，就不检测输入
        if (!isCheckInput)
            return;

        //当委托不为空时，证明想要获取到输入的消息传递给外部
        if (isBeginCheckInput)
        {
            if (Input.anyKeyDown)
            {
                InputInfo inputInfo = null;
                Array keyCodes = Enum.GetValues(typeof(KeyCode));
                foreach (KeyCode inputKey in keyCodes)
                {
                    //判断到底是谁被按下了，通过这个的带对应的输入的键盘信息
                    if (Input.GetKeyDown(inputKey))
                    {
                        inputInfo = new InputInfo(InputInfo.E_InputType.Down, inputKey);
                        break;
                    }
                }
                for (int i = 0; i < 3; i++)
                {
                    if (Input.GetMouseButtonDown(i))
                    {
                        inputInfo = new InputInfo(InputInfo.E_InputType.Down, i);
                        break;
                    }
                }
                //把获取到的消息传递到外部，并清空委托
                getInputInfoCallBack.Invoke(inputInfo);
                getInputInfoCallBack = null;
                //检测一次后就停止检测
                isBeginCheckInput = false;
            }
        }

        foreach (E_EventType eventType in inputDic.Keys)
        {
            nowInputInfo = inputDic[eventType];
            //如果是键盘输入
            if (nowInputInfo.keyOrMouse == InputInfo.E_KeyOrMouse.Key)
            {
                //根据输入类型检测对应的输入，传入输入消息设置的键位
                switch (nowInputInfo.inputType)
                {
                    case InputInfo.E_InputType.Down:
                        if (Input.GetKeyDown(nowInputInfo.key))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                    case InputInfo.E_InputType.Up:
                        if (Input.GetKeyUp(nowInputInfo.key))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                    case InputInfo.E_InputType.Always:
                        if (Input.GetKey(nowInputInfo.key))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                }
            }
            //如果是鼠标输入
            else if (nowInputInfo.keyOrMouse == InputInfo.E_KeyOrMouse.Mouse)
            {
                //根据输入类型检测对应的输入，传入输入消息设置的键位
                switch (nowInputInfo.inputType)
                {
                    case InputInfo.E_InputType.Down:
                        if (Input.GetMouseButtonDown(nowInputInfo.mouseID))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                    case InputInfo.E_InputType.Up:
                        if (Input.GetMouseButtonUp(nowInputInfo.mouseID))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                    case InputInfo.E_InputType.Always:
                        if (Input.GetMouseButton(nowInputInfo.mouseID))
                            EventCenter.Instance.EventTrigger(eventType);
                        break;
                }
            }
        }

        EventCenter.Instance.EventTrigger(E_EventType.E_Input_Horizontal, Input.GetAxis("Horizontal"));
        EventCenter.Instance.EventTrigger(E_EventType.E_Input_Vertical, Input.GetAxis("Vertical"));
    }

    /// <summary>
    /// 开启或者关闭输入模块管理的检测
    /// </summary>
    /// <param name="isCheckInput">检测输入</param>
    public void StartOrCloseInputManager(bool isCheckInput)
    {
        this.isCheckInput = isCheckInput;
    }

    /// <summary>
    /// 提供给外部改键或初始化的方法（改为键盘事件）
    /// </summary>
    /// <param name="eventType">行为事件类型</param>
    /// <param name="key">要监听哪个键</param>
    /// <param name="inputType">输入类型</param>
    public void ChangeKeyboardInfo(E_EventType eventType, KeyCode key, InputInfo.E_InputType inputType)
    {
        //初始化
        if (!inputDic.ContainsKey(eventType))
        {
            inputDic.Add(eventType, new InputInfo(inputType, key));
        }
        //改键
        else
        {
            //如果之前是鼠标，我们必须要修改它的按键类型
            inputDic[eventType].keyOrMouse = InputInfo.E_KeyOrMouse.Key;
            inputDic[eventType].key = key;
            inputDic[eventType].inputType = inputType;
        }
    }

    /// <summary>
    /// 提供给外部改键或初始化的方法（改为鼠标事件）
    /// </summary>
    /// <param name="eventType">行为事件类型</param>
    /// <param name="mouseID">要监听鼠标按键的ID</param>
    /// <param name="inputType">输入类型</param>
    public void ChangeMouseInfo(E_EventType eventType, int mouseID, InputInfo.E_InputType inputType)
    {
        //初始化
        if (!inputDic.ContainsKey(eventType))
        {
            inputDic.Add(eventType, new InputInfo(inputType, mouseID));
        }
        //改键
        else
        {
            //如果之前是键盘，我们必须要修改它的按键类型
            inputDic[eventType].keyOrMouse = InputInfo.E_KeyOrMouse.Mouse;
            inputDic[eventType].mouseID = mouseID;
            inputDic[eventType].inputType = inputType;
        }
    }

    /// <summary>
    /// 移除某个事件的输入监听
    /// </summary>
    /// <param name="eventType">要移除输入监听的事件</param>
    public void RemoveInputInfo(E_EventType eventType)
    {
        if (inputDic.ContainsKey(eventType))
            inputDic.Remove(eventType);
    }
}
```


