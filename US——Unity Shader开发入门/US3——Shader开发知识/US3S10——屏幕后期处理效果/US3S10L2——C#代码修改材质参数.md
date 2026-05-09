---
title: US3S10L2——C#代码修改材质参数
date: 2025-01-04T14:51:28Z
---

# US3S10L2——C#代码修改材质参数

## 本章代码关键字

```c#
Renderer						// 渲染器基类，MeshRenderer和SkinMeshRenderer都派生于此
renderer.material				// 获取渲染器上使用的第一个实例化材质，也就是材质的副本，修改此属性得到的材质只会影响到一个对象
renderer.sharedMaterial			// 获取渲染器上使用的第一个共享材质，修改此属性得到的材质影响到所有使用材质的对象
renderer.materials				// 获取渲染器上使用的所有实例化材质
renderer.sharedMaterials		// 获取渲染器上使用的所有共享材质
Material						// 材质类
material.color					// 修改材质的主颜色
material.mainTexture			// 修改材质的主贴图
material.Set__()				// 设置材质的某个属性，具体使用什么方法由属性的类型决定
material.shader					// 设置材质使用的Shader
Shader.Find()					// 通过Shader名获取某个Shader
material.Has__()				// 检查材质的某个属性是否存在，具体使用什么方法由属性的类型决定
material.Get__()				// 获取材质的某个属性的当前值，具体使用什么方法由属性的类型决定
material.renderQueue			// 材质的渲染队列属性
material.SetTextureOffset()		// 设置材质的某个贴图的采样偏移
material.SetTextureScale()		// 设置材质的某个贴图的采样缩放
```

# 代码修改材质

Unity 中想要通过 C# 代码修改 Shader 相关参数信息，我们一般都是通过材质去进行修改的，需要使用材质提供的各种相关方法进行修改

## 得到对象使用的材质的方式

1. 获取到对象的渲染器 `Renderer`  

    `MeshRenderer` 和 `SkinnedMeshRenderer` 都继承 `Renderer`，我们可以用里式替换原则父类获取、装载子类对象
2. 通过渲染器获取到对应材质  

    我们可以利用渲染器中的 `material` 或者 `sharedMaterial` 来获取物体的材质，  
    如果存在多个材质，可以使用 `renderer.materials` 或 `renderer.sharedMaterials` 来获取

```c#
void Start()
{
    Renderer renderer = gameObject.GetComponent<Renderer>();
    if (renderer != null)
    {
        Material material = renderer.material;                  //得到主材质球
        Material sharedMaterial = renderer.sharedMaterial;
        Material[] materials = renderer.materials;              //得到所有的材质球
        Material[] sharedMaterials = renderer.sharedMaterials;
    }
}
```

`material` 和 `sharedMaterial` 的区别

- `renderer.material`：

  `material` 属性会返回对象的实例化材质，相当于它会为对象创建一个该材质的独立副本，  
  当你通过 `material` 属性修改材质时，这些更改只会影响这个特定对象，而不会影响使用相同材质的其他对象  
  **使用** **`material`** **会增加内存消耗，因为每个对象都有自己独立的材质副本，但是可以单独修改单个对象**

  简单来说就是，修改 `material` 属性得到的材质只会影响到一个对象
- `renderer.sharedMaterial`：

  `sharedMaterial` 属性会返回对象的共享材质，相当于它返回的是所有使用这个材质的对象共享的同一个材质实例  
  当你通过 `sharedMaterial` 属性修改材质时，这些更改会影响所有使用这个材质的对象，  
  **使用** **`sharedMaterial`** **不会增加内存消耗，但是会批量修改所有使用该材质的对象**

  简单来说就是，修改 `sharedMaterials` 属性得到的材质影响到所有使用材质的对象

## 修改材质属性的方式

1. 颜色  

    材质对象中有 `color` 成员用于颜色修改

    ```c#
    public Color color = Color.white;

    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.sharedMaterial;
            material.color = color;
        }
    }
    ```
2. 纹理  

    材质对象中有 `mainTexture` 成员用于主纹理修改

    ```c#
    public Texture texture = null;

    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.sharedMaterial;
            material.mainTexture = texture;
        }
    }
    ```
3. 通用修改方式  

    材质中有各种 `Set` 方法（例如：`SetColor`、`SetTextrue`、`SetFloat` 等等），  
    用于修改Shader的属性，通过传入属性名，以及对应值进行赋值

    > 注意：属性值以 `SubShader` 中声明的属性名（也就是声明属性时，括号左侧的名字）为准，而不是面板上的显示属性名
    >

    以下面的 Shader 的属性为例：

    ```c
    Shader "TeachShader/Lesson80_Fresnel"
    {
        Properties
        {
            _Color("Color", Color) = (1, 1, 1, 1)               // 漫反射颜色
            _Cube("Cubemap", Cube) = ""{}                       // 立方体纹理
            _FresnelScale("_FresnelScale", Range(0, 1)) = 1     // 菲涅尔反射中对应介质的反射率
        }
        SubShader {/*...*/}
        Fallback "Reflective/VertexLit"
    }
    ```

    Shader 详细代码详见：US3S8L6——菲涅尔反射

    假设要修改场景内使用同一材质（材质使用上文的Shader）的对象：

    ![[assets/image-20250104152958-jf5scok.png]]

    ```c#
    using UnityEngine;

    public class Lesson99 : MonoBehaviour
    {
        public Color color = Color.white;
        public Texture cube = null;
        [Range(0, 1)] public float fresnelScale;

        void Start()
        {
            Renderer renderer = gameObject.GetComponent<Renderer>();
            if (renderer != null)
            {
                Material material = renderer.material;
                material.SetColor("_Color", color);
                material.SetTexture("_Cube", cube);
                material.SetFloat("_FresnelScale", fresnelScale);
            }
        }
    }
    ```

    参数（脚本只需要挂载到一个对象上）：

    ![[assets/image-20250104153023-72q63f0.png]]

    显示效果：

    ![[assets/image-20250104153114-bwim97p.png]]

    此时，材质的参数都会改变：

    ![[assets/image-20250104153248-97dl83t.png]]

    如果使用的是 `renderer.material`：

    ```c#
    using UnityEngine;

    public class Lesson99 : MonoBehaviour
    {
        public Color color = Color.white;
        public Texture cube = null;
        [Range(0, 1)] public float fresnelScale;

        void Start()
        {
            Renderer renderer = gameObject.GetComponent<Renderer>();
            if (renderer != null)
            {
                Material material = renderer.material;
                material.SetColor("_Color", color);
                material.SetTexture("_Cube", cube);
                material.SetFloat("_FresnelScale", fresnelScale);
            }
        }
    }
    ```

    显示效果：

    ![[assets/image-20250104153328-91uh78h.png]]

    可见，`renderer.material` 只能修改该对象上材质的参数
4. 修改材质使用的 Shader  

    调用材质中 `shader` 属性进行修改，利用 `Shader.Find(Shader名)` 方法得到对应 Shader  
    其中，Shader 名是 Shader 文件首行声明的那个 Shader 名字

    以此 Shader 为例：

    ```c
    Shader "TeachShader/Lesson80_Fresnel"
    {
    	//...
    }
    ```

    ```c#
    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.material;
            material.shader = Shader.Find("Unlit/Lesson80_Fresnel");
        }
    }
    ```

## 材质中常用方法

除了刚才学习的修改属性的相关方法，材质中还有：

1. 判断某类型指定名字属性是否存在

    在设置某个属性前，可以先通过 `material.HasColor()` 传入属性名，来确认是否存在这个属性

    ```c#
    public Color color = Color.white;
    public Texture cube = null;
    [Range(0, 1)] public float fresnelScale;

    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.material;
            if (material.HasColor("_Color"))
            {
                material.SetColor("_Color", color);
            }

            if (material.HasColor("_FresnelScale"))
            {
                material.SetFloat("_FresnelScale", fresnelScale);
            }
        }
    }
    ```
2. 获取某个属性值

    通过各种 `material.Get` 方法，可以获取当前材质的各种属性的值

    ```c#
    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.material;
            if (material.HasColor("_Color"))
            {
                Color curColor = material.GetColor("_Color");
            }
        }
    }
    ```

    输出：

    ![[assets/image-20250104154502-4ipz0jw.png]]
3. 修改渲染队列

    通过 `material.renderQueue` 可以在运行时修改材质的渲染队列

    ```c#
    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.material;
            material.renderQueue = 2000;
        }
    }
    ```
4. 设置纹理缩放偏移

    通过 `material.SetTextureOffset()` 和 `material.SetTextureScale()` 可以设置材质上某个纹理的偏移与缩放

    ```c#
    void Start()
    {
        Renderer renderer = gameObject.GetComponent<Renderer>();
        if (renderer != null)
        {
            Material material = renderer.material;
            material.SetTextureOffset("_MainTex", new Vector2(0.5f, 0.5f));
            material.SetTextureScale("_MainTex", new Vector2(0.5f, 0.5f));
        }
    }
    ```

等等
