---
title: UEDL5——Selection公共类
date: 2024-03-22T20:28:44Z
---

# UEDL5——Selection公共类

## 本章代码关键字

```c#
Selection.activeObject			//获取当前选择的单个Object
Selection.activeGameObject		//获取当前选择的单个GameObject
Selection.activeTransform		//获取当前选择的单个Transform
Selection.objects				//获取当前选择的所有Object
Selection.gameObjects			//获取当前选择的所有GameObject
Selection.transforms			//获取当前选择的所有Transform
Selection.count					//获取当前选择的对象数
Selection.Contains()			//可以判断某个对象是否在编辑器窗口内被选中，传入要判断的对象
Selection.GetFiltered<>()		//从当前选择对象中，筛选出想要的内容，返回筛选出来的Object数组
SelectionMode					//筛选模式枚举
Selection.selectionChanged		//当选中对象变化时会调用的委托
```

# Selection

`Selection`主要用来获取当前在Unity编辑器中选择的对象，只能用于编辑器开发中

关于`Selection`的具体内容，详见：[Selection - Unity 脚本 API](https://docs.unity.cn/cn/2022.3/ScriptReference/Selection.html)

## Selection常用静态属性

1. ### 当前选择的`Object`

    我们可以通过`Selection.activeObject`，来获取当前在面板上选择的游戏物体`Object`，未选择则返回`null`  
    **选择多个则返回第一个选择的游戏物体**

    我们可以判断对象的类型，根据不同的类型来做不同的处理

    ```c#
    private StringBuilder str1 = new StringBuilder("没有选择");
    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的Object的名字"))
        {
            if (Selection.activeObject != null)
            {
                str1.Clear();
                str1.Append(Selection.activeObject.name);
                if (Selection.activeObject is GameObject)
                    Debug.Log("它是游戏对象");
                else if (Selection.activeObject is Texture)
                    Debug.Log("它是一张纹理");
                else if (Selection.activeObject is TextAsset)
                    Debug.Log("它是一个文本");
                else
                    Debug.Log("它是其他类型的资源");
            }
            else
            {
                str1.Clear();
                str1.Append("没有选择");
            }
        }
        EditorGUILayout.LabelField("当前选择的对象", str1.ToString());
    }
    ```

    如果选择了游戏对象：![[assets/image-20240326131254-h9dsx8k.png]]  
    输出如下：![[assets/image-20240326131316-abo74k1.png]]

    如果选择了贴图资源：![[assets/image-20240326131349-lga5yk2.png]]  
    输出如下：![[assets/image-20240326131408-au322cz.png]]
2. ### 当前选择的`GameObject`

    `Selection.activeGameObject`可获取当前在面板上选择的游戏物体`GameObject`，未选择或选择的不是`GameObject`则返回`null`  
    **选择多个则返回第一个选择的游戏物体**

    ```c#
    private StringBuilder str2 = new StringBuilder("没有选择");

    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的GameObject的名字"))
        {
            if (Selection.activeGameObject != null)
            {
                str2.Clear();
                str2.Append(Selection.activeGameObject.name);
            }
            else
            {
                str2.Clear();
                str2.Append("没有选择");
            }
        }
        EditorGUILayout.LabelField("当前选择的GameObject", str2.ToString());
    }
    ```

    显示效果：![[assets/image-20240326132438-9h8isol.png]]
3. ### 当前选择的`Transform`

    `Selection.activeTransform`可获取当前在面板上选择的游戏物体的`Transform`，未选择则返回`null`  
    **选择多个则返回第一个选择的游戏物体，只能获取到场景中的对象的****`Transform`**，不能获取预设体的Transform

    因此，在获取到`Transform`后我们可以操控对象的位置，旋转，缩放

    ```c#
    private StringBuilder str3 = new StringBuilder("没有选择");

    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的Transform的名字"))
        {
            if (Selection.activeTransform != null)
            {
                str3.Clear();
                str3.Append(Selection.activeTransform.name);
    			Selection.activeTransform.position = new Vector3(10, 10, 10);
            }
            else
            {
                str3.Clear();
                str3.Append("没有选择");
            }
        }
        EditorGUILayout.LabelField("当前选择的Transform", str3.ToString());
    }
    ```

    显示效果：  
    ![[assets/image-20240326132802-wi2xzaq.png]]

    ![[assets/image-20240326133536-ijqi123.png]]

    选择预设体则不生效：![[assets/image-20240326133014-b0hko5k.png]]
4. ### 当前选择的所有`Object`

    `Selection.objects`可获取当前在面板上选择的物体数组，未选择则返回`null`，便于我们进行批量的处理

    注意：如果没有选择任何对象，`Selection.gameObjects`不会返回`null`，而是返回空的数组，  
    因此我们不能以判断`null`来判断是否选择了对象，而是应该以判断数组长度是否为0来判断是否选择了对象

    ```c#
    private StringBuilder str4 = new StringBuilder("没有选择");

    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的所有Object的名字"))
        {
            if (Selection.objects.Length != 0)
            {
                str4.Clear();
                for (int i = 0; i < Selection.objects.Length; i++)
                {
                    str4.Append(Selection.objects[i].name + "; ");
                }
            }
            else
            {
                str4.Clear();
                str4.Append("没有选择");
            }
        }
        EditorGUILayout.LabelField("当前选择的所有对象", str4.ToString());
    }
    ```

    显示效果：![[assets/image-20240326134617-lsjvbdl.png]]
5. ### 当前选择的所有`GameObject`

    `Selection.gameObjects`可获取当前在面板上选择的游戏物体或Project中预设体 `GameObject` 数组，未选择则返回`null`  
    可以遍历获取所有信息

    ```c#
    private StringBuilder str5 = new StringBuilder("没有选择");

    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的所有GameObject的名字"))
        {
            if (Selection.gameObjects.Length != 0)
            {
                str5.Clear();
                for (int i = 0; i < Selection.gameObjects.Length; i++)
                {
                    str5.Append(Selection.gameObjects[i].name + "; ");
                }
            }
            else
            {
                str5.Clear();
                str5.Append("没有选择");
            }
        }
        EditorGUILayout.LabelField("选择的所有GameObject", str5.ToString());
    }
    ```

    显示效果：![[assets/image-20240326134720-ve7o833.png]]
6. ### 当前选择的所有`Transform`

    `Selection.transforms`可获取当前在面板上选择的游戏物体`Transform`数组，未选择则返回`null`  
    可以遍历获取所有信息

    ```c#
    if (GUILayout.Button("获取当前选择的所有的Transform的名字"))
    {
        if (Selection.transforms.Length != 0)
        {
            str6.Clear();
            for (int i = 0; i < Selection.transforms.Length; i++)
            {
                str6.Append(Selection.transforms[i].name + "; ");
            }
        }
        else
        {
            str6.Clear();
            str6.Append("没有选择");
        }
    }
    EditorGUILayout.LabelField("选择的所有Transform", str6.ToString());
    ```

    显示效果：![[assets/image-20240326135001-ep5uw5z.png]]
7. ### 返回当前所选的对象数

    `Selection.count`可以返回当前所选的对象数，在判断是否选择对象时，可以使用该属性用来替代判空或者判断数组长度

    ```c#
    int num = 0;

    private void OnGUI()
    {
        if (GUILayout.Button("获取当前选择的对象数量"))
        {
            num = Selection.count;
        }
        EditorGUILayout.LabelField("当前选择的对象数量", num.ToString());
    }
    ```

    显示效果：![[assets/image-20240326135951-e6guqvx.png]]

## Selection常用静态方法

- ### 判断某个对象是否被选中

  顾名思义，可以判断某个对象是否在编辑器窗口内被选中

  ```c#
  private Object obj;

  private void OnGUI()
  {
      obj = EditorGUILayout.ObjectField("用于判断是否被选中的对象", obj, typeof(GameObject)
      if (GUILayout.Button("判断对象是否被选中"))
      {
          if (Selection.Contains(obj))
              Debug.Log("对象有被选中");
          else
              Debug.Log("对象未被选中");
      }
  }
  ```

  显示效果：![[assets/image-20240326140711-2vmf312.png]]
- ### 筛选对象

  从当前选择对象中，筛选出想要的内容，类型参数可用泛型或者不用泛型，返回`Object`数组

  - `Selection.GetFiltered(类型, 筛选模式)`
  - `Selection.GetFiltered<类型>(筛选模式)`

  筛选模式 `SelectionMode` 枚举包括：

  - `Unfiltered`：不过滤
  - `TopLevel`：只获取最上层对象，子对象不获取
  - `Deep`：父对象、子对象都获取
  - `ExcludePrefab`：排除预设体
  - `Editable`：只选择可编辑的对象
  - `OnlyUserModifiable`：仅用户可修改的内容
  - `Assets`：只返回资源文件夹下的内容
  - `DeepAssets`：如果存在子文件夹，其中的内容也获取

  筛选模式如果要混用，使用位或`|`即可

  ```c#
  private void OnGUI()
  {
      if (GUILayout.Button("筛选所有对象"))
      {
          //筛选Assets文件夹下的所有内容，选中的文件若包括子文件夹，则子文件夹内的内容也获取
          Object[] objs = Selection.GetFiltered<Object>(SelectionMode.DeepAssets | SelectionMode.Assets);
          for (int i = 0; i < objs.Length; i++)
          {
              Debug.Log(objs[i].name);
          }
      }
  }
  ```

  显示效果（选择Editor文件夹下的内容筛选）：  
  ![[assets/image-20240326142003-8iv5e1q.png]]

  输出结果：![[assets/image-20240326142036-5cgd7nf.png]]
- ### 当选中变化时会调用的委托

  `Selection`有一个委托变量`selectionChanged`，我们可用向里边添加在编辑器窗口选中对象变化时会调用的方法

  ```c#
  private void OnEnable()
  {
      Selection.selectionChanged += SelectionChanged;
  }

  private void OnDestroy()
  {
      Selection.selectionChanged -= SelectionChanged;
  }

  private void SelectionChanged()
  {
      Debug.Log($"选择的对象变化了，变化为{Selection.activeObject.name}");
  }
  ```

  点击Project窗口上Assets下的不同对象（点到Package文件夹会报错）：

  ![[assets/image-20240326142601-977znw3.png]]


