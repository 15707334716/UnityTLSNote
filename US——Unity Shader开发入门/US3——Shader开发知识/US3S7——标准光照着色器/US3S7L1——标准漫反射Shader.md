---
title: US3S7L1——标准漫反射Shader
date: 2024-12-09T01:25:46Z
---

# US3S7L1——标准漫反射Shader

# 标准漫反射Shader

目前我们已经完成了光源和阴影的主要知识点学习，包括多光源、阴影、光照衰减等等知识  
已经可以在 Shader 中处理光和阴影相关的效果了，那么我们将结合所学的知识实现一个标准的漫反射 Shader  
该 Shader 其实就是一个带有法线（世界空间中计算，因为全局效果的表现更准确，详见：US3S2L7——世界空间下计算法线纹理贴图）  
的基于 Phong 光照模型（去掉高光反射）的支持多光源和阴影的Shader

说是标准，其实就是一个常用 Shader 而已

## 制作常用漫反射Shader

1. 新建一个 Shader，取名叫 `BumpedDiffuse`（凹凸漫反射）
2. 复用 世界空间下计算法线纹理贴图的 中 Shader 代码，粘贴到新建文件中

    具体代码，详见：US3S2L7——世界空间下计算法线纹理贴图
3. 加入渲染标签 `Tags { "RenderType"="Opaque" "Queue"="Geometry"}`  

    渲染类型设置为不透明的、渲染队列设置为几何队列（不透明的几何体通常使用该队列）

    ```c
    SubShader
    {
        Tags { "RenderType" = "Opaque" "Queue" = "Geometry" }
        Pass {/*...*/}
    }
    ```
4. 删除高光反射相关代码
5. 加入阴影、衰减相关代码

    ```c
    struct v2f
    {
        float4 pos: SV_POSITION;
        float4 uv: TEXCOORD0;               // 使用float4同时存储主要纹理的uv（xy存储）和法线纹理的uv（zw存储）
        float4 tangentToWorld0: TEXCOORD1;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第一行
        float4 tangentToWorld1: TEXCOORD2;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第二行
        float4 tangentToWorld2: TEXCOORD3;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第三行
        SHADOW_COORDS(4)                    // 阴影坐标变量宏，因为前面有4个TEXCOORD变量，故这里参数填写4
    };
    ```

    ```c
    v2f vert (appdata_full v)
    {
        v2f data;
      
        data.pos = UnityObjectToClipPos(v.vertex);  //计算裁剪空间下顶点坐标
        // 分别计算主纹理和法线纹理的缩放平移
        data.uv.xy = v.texcoord.xy * _MainTex_ST.xy + _MainTex_ST.zw;
        data.uv.zw = v.texcoord.xy * _BumpMap_ST.xy + _BumpMap_ST.zw;
        // 得到世界空间下的顶点位置，用于之后在片元中计算视角方向（基于世界空间下）
        float3 worldPos = mul(unity_ObjectToWorld, v.vertex);
      
        // 将模型空间下的法线、切线转换到世界空间下，并计算世界空间下的副切线
        float3 worldNormal = UnityObjectToWorldNormal(v.normal);
        float3 worldTangent = UnityObjectToWorldDir(v.tangent);
        float3 worldBinormal = cross(normalize(worldTangent), normalize(worldNormal)) * v.tangent.w;
        // 将切线空间到世界空间的转换矩阵，以及世界坐标存储到三个贴图变量内
        data.tangentToWorld0 = float4(worldTangent.x, worldBinormal.x, worldNormal.x, worldPos.x);
        data.tangentToWorld1 = float4(worldTangent.y, worldBinormal.y, worldNormal.y, worldPos.y);
        data.tangentToWorld2 = float4(worldTangent.z, worldBinormal.z, worldNormal.z, worldPos.z);
        // 阴影坐标转换宏
        TRANSFER_SHADOW(data)

        return data;
    }
    ```

    ```c
    fixed4 frag (v2f i) : SV_Target
    {
        // 计算世界空间下光的方向和视角方向
        fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz);
        float3 worldPos = float3(i.tangentToWorld0.w, i.tangentToWorld1.w, i.tangentToWorld2.w);
        fixed3 viewDir = normalize(UnityWorldSpaceViewDir(worldPos));
        // 通过法线纹理采样并解压缩，再乘以凹凸系数，得到切线空间下法线数据
        float4 packedNormal = tex2D(_BumpMap, i.uv.zw);
        float3 tangentNormal = UnpackNormal(packedNormal);
        tangentNormal.xy *= _BumpScale;
        tangentNormal.z = sqrt(1.0 - saturate(dot(tangentNormal.xy, tangentNormal.xy)));
        // 将切线空间下法线数据转换到世界空间下
        float3 worldNormal = float3(
            dot(i.tangentToWorld0.xyz, tangentNormal),
            dot(i.tangentToWorld1.xyz, tangentNormal),
            dot(i.tangentToWorld2.xyz, tangentNormal)
        );

        // 根据以上数据计算光照模型颜色
        fixed3 albedo = tex2D(_MainTex, i.uv.xy) * _MainColor.rgb;  //反射率
        // 漫反射光照计算：这里需要使用已经计算完毕的切线数据和光照方向
        fixed3 lambertColor = _LightColor0.rgb * albedo.rgb * max(0, dot(worldNormal, lightDir));
        // 计算光照和阴影综合衰减值
        UNITY_LIGHT_ATTENUATION(atten, i, worldPos);
        // 最终颜色
        fixed3 color = UNITY_LIGHTMODEL_AMBIENT.rgb * albedo + lambertColor * atten;

        return fixed4(color.rgb, 1);
    }
    ```
6. 加入附加渲染通道，实现多光源效果

    可以直接复用 Bass Pass 的内容，只是需要修改 `LightMode` 和编译指令，再加上线性混合，**同时注意修改光源方向相关计算代码并删除环境光的叠加**

    ```c
    // 附加渲染通道 Additional Pass
    Pass
    {
        Tags { "LightMode" = "ForwardAdd" }
        Blend One One

        CGPROGRAM
        [[pragma]] vertex vert
        [[pragma]] fragment frag
        [[pragma]] multi_compile_fwdadd
        //...
        ENDCG
    }
    ```

    ```c
    fixed4 frag (v2f i) : SV_Target
    {
        // 计算世界空间下光的方向和视角方向
        float3 worldPos = float3(i.tangentToWorld0.w, i.tangentToWorld1.w, i.tangentToWorld2.w);
    [[if]] defined(_DIRECTIONAL_LIGHT)
        fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz);              // 平行光的光源方向
    [[else]]
        fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz - worldPos);   // 非平行光的光源方向
    [[endif]]
        fixed3 viewDir = normalize(UnityWorldSpaceViewDir(worldPos));
        // 通过法线纹理采样并解压缩，再乘以凹凸系数，得到切线空间下法线数据
        float4 packedNormal = tex2D(_BumpMap, i.uv.zw);
        float3 tangentNormal = UnpackNormal(packedNormal);
        tangentNormal.xy *= _BumpScale;
        tangentNormal.z = sqrt(1.0 - saturate(dot(tangentNormal.xy, tangentNormal.xy)));
        // 将切线空间下法线数据转换到世界空间下
        float3 worldNormal = float3(
            dot(i.tangentToWorld0.xyz, tangentNormal),
            dot(i.tangentToWorld1.xyz, tangentNormal),
            dot(i.tangentToWorld2.xyz, tangentNormal)
        );

        // 根据以上数据计算光照模型颜色
        fixed3 albedo = tex2D(_MainTex, i.uv.xy) * _Color.rgb;  //反射率
        // 漫反射光照计算：这里需要使用已经计算完毕的切线数据和光照方向
        fixed3 lambertColor = _LightColor0.rgb * albedo.rgb * max(0, dot(worldNormal, lightDir));
        // 计算光照和阴影综合衰减值
        UNITY_LIGHT_ATTENUATION(atten, i, worldPos);
        // 最终颜色
        fixed3 color = lambertColor * atten;

        return fixed4(color.rgb, 1);
    }
    ```
7. 加入 `FallBack "Diffuse"`，实现阴影投射

    ```c
    Fallback "Diffuse"
    ```
8. 使用 `Name` 为 基础渲染通道 和 附加渲染通道 命名，方便后续的高级 Shader 可以直接复用

    ```c
    Shader "TeachShader/BumpedDiffuse"
    {
        Properties { /*...*/ }
        SubShader
        {
            Tags { "RenderType" = "Opaque" "Queue" = "Geometry" }

            // 基础渲染通道 Base Pass
            Pass
            {
                Name "BasePass"
    			// ...
            }

            // 附加渲染通道 Additional Pass
            Pass
            {
                Name "AdditionalPass"
    			// ...
            }
        }

        Fallback "Diffuse"
    }
    ```

显示效果：

![[assets/image-20241209025342-yaiindv.png]]

可以看到，这个 Shader 拥有法线带来的凹凸效果，拥有多光源的光照效果，同时可以接收并投射阴影

完整 Shader 代码如下：

```c
Shader "TeachShader/BumpedDiffuse"
{
    Properties
    {
        _Color("MainColor", Color) = (1, 1, 1, 1)
        _MainTex("MainTex", 2D) = ""{}
        _BumpMap("BumpMap", 2D) = ""{}
        _BumpScale("BumpScale", Range(0, 1)) = 1
    }
    SubShader
    {
        Tags { "RenderType" = "Opaque" "Queue" = "Geometry" }

        // 基础渲染通道 Base Pass
        Pass
        {
            Name "BasePass"

            Tags { "LightMode" = "ForwardBase" }

            CGPROGRAM
            [[pragma]] vertex vert
            [[pragma]] fragment frag
            [[pragma]] multi_compile_fwdbase
            // 让Unity全局雾效可以工作
            [[pragma]] multi_compile_fog

            [[include]] "UnityCG.cginc"
            [[include]] "Lighting.cginc"
            [[include]] "AutoLight.cginc"

            struct v2f
            {
                float4 pos: SV_POSITION;
                float4 uv: TEXCOORD0;               // 使用float4同时存储主要纹理的uv（xy存储）和法线纹理的uv（zw存储）
                float4 tangentToWorld0: TEXCOORD1;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第一行
                float4 tangentToWorld1: TEXCOORD2;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第二行
                float4 tangentToWorld2: TEXCOORD3;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第三行
                SHADOW_COORDS(4)                    // 阴影坐标变量宏，因为前面有4个TEXCOORD变量，故这里参数填写4
            };

            float4 _Color;          //漫反射颜色
            sampler2D _MainTex;     //颜色纹理
            float4 _MainTex_ST;     //颜色纹理的缩放和平移
            sampler2D _BumpMap;     //法线纹理
            float4 _BumpMap_ST;     //法线纹理的缩放和平移
            float _BumpScale;       //凹凸程度

            v2f vert (appdata_full v)
            {
                v2f data;
            
                data.pos = UnityObjectToClipPos(v.vertex);  //计算裁剪空间下顶点坐标
                // 分别计算主纹理和法线纹理的缩放平移
                data.uv.xy = v.texcoord.xy * _MainTex_ST.xy + _MainTex_ST.zw;
                data.uv.zw = v.texcoord.xy * _BumpMap_ST.xy + _BumpMap_ST.zw;
                // 得到世界空间下的顶点位置，用于之后在片元中计算视角方向（基于世界空间下）
                float3 worldPos = mul(unity_ObjectToWorld, v.vertex);
            
                // 将模型空间下的法线、切线转换到世界空间下，并计算世界空间下的副切线
                float3 worldNormal = UnityObjectToWorldNormal(v.normal);
                float3 worldTangent = UnityObjectToWorldDir(v.tangent);
                float3 worldBinormal = cross(normalize(worldTangent), normalize(worldNormal)) * v.tangent.w;
                // 将切线空间到世界空间的转换矩阵，以及世界坐标存储到三个贴图变量内
                data.tangentToWorld0 = float4(worldTangent.x, worldBinormal.x, worldNormal.x, worldPos.x);
                data.tangentToWorld1 = float4(worldTangent.y, worldBinormal.y, worldNormal.y, worldPos.y);
                data.tangentToWorld2 = float4(worldTangent.z, worldBinormal.z, worldNormal.z, worldPos.z);
                // 阴影坐标转换宏
                TRANSFER_SHADOW(data)

                return data;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                // 计算世界空间下光的方向和视角方向
                fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz);
                float3 worldPos = float3(i.tangentToWorld0.w, i.tangentToWorld1.w, i.tangentToWorld2.w);
                fixed3 viewDir = normalize(UnityWorldSpaceViewDir(worldPos));
                // 通过法线纹理采样并解压缩，再乘以凹凸系数，得到切线空间下法线数据
                float4 packedNormal = tex2D(_BumpMap, i.uv.zw);
                float3 tangentNormal = UnpackNormal(packedNormal);
                tangentNormal.xy *= _BumpScale;
                tangentNormal.z = sqrt(1.0 - saturate(dot(tangentNormal.xy, tangentNormal.xy)));
                // 将切线空间下法线数据转换到世界空间下
                float3 worldNormal = float3(
                    dot(i.tangentToWorld0.xyz, tangentNormal),
                    dot(i.tangentToWorld1.xyz, tangentNormal),
                    dot(i.tangentToWorld2.xyz, tangentNormal)
                );

                // 根据以上数据计算光照模型颜色
                fixed3 albedo = tex2D(_MainTex, i.uv.xy) * _Color.rgb;  //反射率
                // 漫反射光照计算：这里需要使用已经计算完毕的切线数据和光照方向
                fixed3 lambertColor = _LightColor0.rgb * albedo.rgb * max(0, dot(worldNormal, lightDir));
                // 计算光照和阴影综合衰减值
                UNITY_LIGHT_ATTENUATION(atten, i, worldPos);
                // 最终颜色
                fixed3 color = UNITY_LIGHTMODEL_AMBIENT.rgb * albedo + lambertColor * atten;

                return fixed4(color.rgb, 1);
            }
            ENDCG
        }

        // 附加渲染通道 Additional Pass
        Pass
        {
            Name "AdditionalPass"

            Tags { "LightMode" = "ForwardAdd" }
            Blend One One

            CGPROGRAM
            [[pragma]] vertex vert
            [[pragma]] fragment frag
            [[pragma]] multi_compile_fwdadd
            // 让Unity全局雾效可以工作
            [[pragma]] multi_compile_fog

            [[include]] "UnityCG.cginc"
            [[include]] "Lighting.cginc"
            [[include]] "AutoLight.cginc"

            struct v2f
            {
                float4 pos: SV_POSITION;
                float4 uv: TEXCOORD0;               // 使用float4同时存储主要纹理的uv（xy存储）和法线纹理的uv（zw存储）
                float4 tangentToWorld0: TEXCOORD1;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第一行
                float4 tangentToWorld1: TEXCOORD2;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第二行
                float4 tangentToWorld2: TEXCOORD3;  // 它用来存储变换矩阵和顶点相对于世界坐标的位置的第三行
                SHADOW_COORDS(4)                    // 阴影坐标变量宏，因为前面有4个TEXCOORD变量，故这里参数填写4
            };

            float4 _Color;      //漫反射颜色
            sampler2D _MainTex;     //颜色纹理
            float4 _MainTex_ST;     //颜色纹理的缩放和平移
            sampler2D _BumpMap;     //法线纹理
            float4 _BumpMap_ST;     //法线纹理的缩放和平移
            float _BumpScale;       //凹凸程度

            v2f vert (appdata_full v)
            {
                v2f data;
            
                data.pos = UnityObjectToClipPos(v.vertex);  //计算裁剪空间下顶点坐标
                // 分别计算主纹理和法线纹理的缩放平移
                data.uv.xy = v.texcoord.xy * _MainTex_ST.xy + _MainTex_ST.zw;
                data.uv.zw = v.texcoord.xy * _BumpMap_ST.xy + _BumpMap_ST.zw;
                // 得到世界空间下的顶点位置，用于之后在片元中计算视角方向（基于世界空间下）
                float3 worldPos = mul(unity_ObjectToWorld, v.vertex);
            
                // 将模型空间下的法线、切线转换到世界空间下，并计算世界空间下的副切线
                float3 worldNormal = UnityObjectToWorldNormal(v.normal);
                float3 worldTangent = UnityObjectToWorldDir(v.tangent);
                float3 worldBinormal = cross(normalize(worldTangent), normalize(worldNormal)) * v.tangent.w;
                // 将切线空间到世界空间的转换矩阵，以及世界坐标存储到三个贴图变量内
                data.tangentToWorld0 = float4(worldTangent.x, worldBinormal.x, worldNormal.x, worldPos.x);
                data.tangentToWorld1 = float4(worldTangent.y, worldBinormal.y, worldNormal.y, worldPos.y);
                data.tangentToWorld2 = float4(worldTangent.z, worldBinormal.z, worldNormal.z, worldPos.z);
                // 阴影坐标转换宏
                TRANSFER_SHADOW(data)

                return data;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                // 计算世界空间下光的方向和视角方向
                float3 worldPos = float3(i.tangentToWorld0.w, i.tangentToWorld1.w, i.tangentToWorld2.w);
            [[if]] defined(_DIRECTIONAL_LIGHT)
                fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz);              // 平行光的光源方向
            [[else]]
                fixed3 lightDir = normalize(_WorldSpaceLightPos0.xyz - worldPos);   // 非平行光的光源方向
            [[endif]]
                fixed3 viewDir = normalize(UnityWorldSpaceViewDir(worldPos));
                // 通过法线纹理采样并解压缩，再乘以凹凸系数，得到切线空间下法线数据
                float4 packedNormal = tex2D(_BumpMap, i.uv.zw);
                float3 tangentNormal = UnpackNormal(packedNormal);
                tangentNormal.xy *= _BumpScale;
                tangentNormal.z = sqrt(1.0 - saturate(dot(tangentNormal.xy, tangentNormal.xy)));
                // 将切线空间下法线数据转换到世界空间下
                float3 worldNormal = float3(
                    dot(i.tangentToWorld0.xyz, tangentNormal),
                    dot(i.tangentToWorld1.xyz, tangentNormal),
                    dot(i.tangentToWorld2.xyz, tangentNormal)
                );

                // 根据以上数据计算光照模型颜色
                fixed3 albedo = tex2D(_MainTex, i.uv.xy) * _Color.rgb;  //反射率
                // 漫反射光照计算：这里需要使用已经计算完毕的切线数据和光照方向
                fixed3 lambertColor = _LightColor0.rgb * albedo.rgb * max(0, dot(worldNormal, lightDir));
                // 计算光照和阴影综合衰减值
                UNITY_LIGHT_ATTENUATION(atten, i, worldPos);
                // 最终颜色
                fixed3 color = lambertColor * atten;

                return fixed4(color.rgb, 1);
            }
            ENDCG
        }
    }

    Fallback "Diffuse"
}
```

这里还没加上 Unity 全局雾效相关的代码，相关内容详见：US3S11L5——Unity自带全局雾效


