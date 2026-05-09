---
title: US5L5——EnumDrawer和KeywordEnumDrawer
date: 2025-01-28T19:04:06Z
---

# US5L5——EnumDrawer和KeywordEnumDrawer

## 本章代码关键字

```c
[Enum()]			// 让float属性在Inspector窗口中显示一个下拉列表
[KeywordEnum()]		// 让属性在Inspector窗口中显示一个下拉列表，同时生成对应的选项关键字
```

## EnumDrawer的使用

作用：`EnumDrawer` 是 Unity 自带的继承自 `MaterialPropertyDrawer`（材质属性绘制器）的类  
使用它修饰属性，可以让该属性在 Inspector 窗口中显示一个下拉列表，供用户选择，使用方式为：

```c
[Enum(显示名1, 值1, 显示名2, 值2, ...)] 属性名("显示名称", Float) = 默认值
```

使用示例（基于运行时逻辑）：

```c
Shader "TeachShader/Lesson131"
{
    Properties
    {
        _MainTex("Texture", 2D) = "white"{}
        [Enum(Tex, 0, Red, 1, Green, 2, Blue, 3)] _TestEnum("TestEnum", Float) = 0
    }
    SubShader
    {
        Tags { "RenderType"="Opaque" }
        LOD 100

        Pass
        {
            CGPROGRAM
            [[pragma]] vertex vert
            [[pragma]] fragment frag
            // make fog work
            [[pragma]] multi_compile_fog

            [[include]] "UnityCG.cginc"

            struct appdata
            {
                float4 vertex : POSITION;
                float2 uv : TEXCOORD0;
            };

            struct v2f
            {
                float2 uv : TEXCOORD0;
                UNITY_FOG_COORDS(1)
                float4 vertex : SV_POSITION;
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;
            fixed _TestEnum;

            v2f vert (appdata v)
            {
                v2f o;
                o.vertex = UnityObjectToClipPos(v.vertex);
                o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                UNITY_TRANSFER_FOG(o,o.vertex);
                return o;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                // sample the texture
                fixed4 col = fixed4(0, 0, 0, 0);
                if (_TestEnum == 0) 
                { 
                    col = tex2D(_MainTex, i.uv);
                }
                else if (_TestEnum == 1) 
                { 
                    col = fixed4(1, 0, 0, 1);
                }
                else if (_TestEnum == 2) 
                { 
                    col = fixed4(0, 1, 0, 1);
                }
                else
                {
                    col = fixed4(0, 0, 1, 1);
                }

                // apply fog
                UNITY_APPLY_FOG(i.fogCoord, col);
                return col;
            }
            ENDCG
        }
    }
}
```

显示效果：

![[assets/image-20250128191012-5j0yfp1.png]]

这样，我们即可通过 `TestEnum` 动态控制材质的颜色

## KeywordEnumDrawer的使用

作用：`KeywordEnumDrawer` 同样是 Unity 自带的继承自 `MaterialPropertyDrawer`（材质属性绘制器）的类，主要使用它和关键词建立联系

使用方式：

```c
[KeywordEnum(显示名1, 显示名2 ...)] 属性名("显示名称", Float) = 0
```

当我们使用它时，会自动生成对应关键字（会变成大写） `_属性名_显示名1`、`_属性名_显示名2` ....  
同样的在 Shader 的 CG 代码块部分使用时，需要使用 `#pragma shader_feature` 或 `#pragma multi_compile` 来生成的关键词

```c
Properties
{
    _MainTex("Texture", 2D) = "white"{}
    // _TestKeywordEnum属性会自动生成以下关键字：
    // _TESTKEYWORDENUM_TEX、_TESTKEYWORDENUM_RED、_TESTKEYWORDENUM_GREEN、_TESTKEYWORDENUM_BLUE
    [KeywordEnum(Tex, Red, Green, Blue)] _TestKeywordEnum("TestEnum", Float) = 0
}
```

```c
CGPROGRAM
[[pragma]] vertex vert
[[pragma]] fragment frag
// make fog work
[[pragma]] multi_compile_fog
// 关联关键词
[[pragma]] shader_feature _TESTKEYWORDENUM_TEX _TESTKEYWORDENUM_RED _TESTKEYWORDENUM_GREEN _TESTKEYWORDENUM_BLUE
// ...
ENDCG
```

```c
fixed4 frag (v2f i) : SV_Target
{
    // 使用关键词
    fixed4 col = fixed4(0, 0, 0, 0);
[[if]] defined(_TESTKEYWORDENUM_TEX)
    col = tex2D(_MainTex, i.uv);
[[elif]] defined(_TESTKEYWORDENUM_RED)
    col = fixed4(1, 0, 0, 1);
[[elif]] defined(_TESTKEYWORDENUM_GREEN)
    col = fixed4(0, 1, 0, 1);
[[elif]] defined(_TESTKEYWORDENUM_BLUE)
    col = fixed4(0, 0, 1, 1);
[[else]]
    col = fixed4(0, 0, 0, 0);
[[endif]]
    // apply fog
    UNITY_APPLY_FOG(i.fogCoord, col);
    return col;
}
```

使用示例（基于变体）：

```c
Shader "TeachShader/Lesson131"
{
    Properties
    {
        _MainTex("Texture", 2D) = "white"{}
        // _TestKeywordEnum属性会自动生成以下关键字：
        // _TESTKEYWORDENUM_TEX、_TESTKEYWORDENUM_RED、_TESTKEYWORDENUM_GREEN、_TESTKEYWORDENUM_BLUE
        [KeywordEnum(Tex, Red, Green, Blue)] _TestKeywordEnum("TestEnum", Float) = 0
    }
    SubShader
    {
        Tags { "RenderType"="Opaque" }
        LOD 100

        Pass
        {
            CGPROGRAM
            [[pragma]] vertex vert
            [[pragma]] fragment frag
            // make fog work
            [[pragma]] multi_compile_fog
            [[pragma]] shader_feature _TESTKEYWORDENUM_TEX _TESTKEYWORDENUM_RED _TESTKEYWORDENUM_GREEN _TESTKEYWORDENUM_BLUE

            [[include]] "UnityCG.cginc"

            struct appdata
            {
                float4 vertex : POSITION;
                float2 uv : TEXCOORD0;
            };

            struct v2f
            {
                float2 uv : TEXCOORD0;
                UNITY_FOG_COORDS(1)
                float4 vertex : SV_POSITION;
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;
            fixed _TestEnum;

            v2f vert (appdata v)
            {
                v2f o;
                o.vertex = UnityObjectToClipPos(v.vertex);
                o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                UNITY_TRANSFER_FOG(o,o.vertex);
                return o;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                // sample the texture
                fixed4 col = fixed4(0, 0, 0, 0);
            [[if]] defined(_TESTKEYWORDENUM_TEX)
                col = tex2D(_MainTex, i.uv);
            [[elif]] defined(_TESTKEYWORDENUM_RED)
                col = fixed4(1, 0, 0, 1);
            [[elif]] defined(_TESTKEYWORDENUM_GREEN)
                col = fixed4(0, 1, 0, 1);
            [[elif]] defined(_TESTKEYWORDENUM_BLUE)
                col = fixed4(0, 0, 1, 1);
            [[else]]
                col = fixed4(0, 0, 0, 0);
            [[endif]]
                // apply fog
                UNITY_APPLY_FOG(i.fogCoord, col);
                return col;
            }
            ENDCG
        }
    }
}
```

显示效果：

![[assets/image-20250128191012-5j0yfp1.png]]
