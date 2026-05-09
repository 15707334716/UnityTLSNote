---
title: U4S1L9——输入配置文件生成C#代码
date: 2023-11-05T00:55:25Z
---

# U4S1L9——输入配置文件生成C#代码

之前我们通过配置文件，可以做到一个配置文件管理多个 `InputAction` 类，那我们该如何在C#脚本里使用这些类呢？  
我们需要通过配置文件生成自动一个C#脚本，使我们可以让配置文件配置的输入方案使用C#代码监听

## 根据配置文件生成C#代码

1. 选择 InputActions 文件
2. 在 Inspector 窗口设置生成路径，类名，命名空间
3. 应用后生成代码
4. **注意生成的脚本名，不要将已有的C#脚本覆盖了！**   
    之后我们也要通过这个脚本中的类来监听输入

![[assets/image-20231105010132-m1wl76y.png]]

## 使用C#代码进行监听

演示生成C#代码所使用的配置文件的情况如下：

![[assets/image-20231105011832-cgofish.png]]

1. ### 创建生成的代码对象

    生成的输入类的类名取决于在通过配置文件生成C#代码时使用的脚本名，例如这次通过配置文件生成的C#脚本名为 `Lesson9Input`，因此代码这样写

    ```c#
    void Start()
    {
        Lesson9Input input = new Lesson9Input(); 
    }
    ```
2. ### 激活输入

    这里的 `input` 是配置文件生成的C#类变量，生成的输入类的类名取决于在通过配置文件生成C#代码时使用的脚本名  
    你不仅可以激活该配置文件内所有的输入，也可以只激活一个行为映射集内的输入，也可以只激活一个`InputAction`的输入

    ```c#
    void Start()
    {
        Lesson9Input input = new Lesson9Input();
        input.Enable();					//激活了整个配置文件的输入
        input.Action1.Enable();			//激活了行为映射集Action1的输入
        input.Action1.Fire.Enable();	//激活了行为映射集Action1中的Fire的输入
    }
    ```
3. ### 事件监听

    这里的 `input` 是配置文件生成的C#类变量，`Action1` 是在配置文件里行为映射集的名字，`Fire` 是在配置文件里某个 `InputAction` 的名字

    通过生成的输入类，调用在ActionMaps里定义的行为映射集，再通过行为映射集调用 `InputAction`，之后的内容就和 InputAction的使用 一模一样了  
    调用行为映射集的属性的名字和调用 `InputAction` 的属性的名字是由配置文件里使用的名字决定的

    ```c#
    using UnityEngine;

    public class Lesson9 : MonoBehaviour
    {
        Lesson9Input input;

        void Start()
        {
            input = new Lesson9Input();
            input.Enable();
            input.Action1.Fire.performed += (context) =>
            {
                print("开火");
            };
        }

        void Update()
        {
            print(input.Action1.Move.ReadValue<Vector2>());
        }
    }
    ```
