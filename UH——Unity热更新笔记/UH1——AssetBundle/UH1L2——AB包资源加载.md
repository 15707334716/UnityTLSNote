---
title: UH1L2——AB包资源加载
date: 2024-01-28T14:54:26Z
---

# UH1L2——AB包资源加载

## 本章代码关键字

```c#
AssetBundle.LoadFromFile()				//指定AB包文件路径，加载AB包
assetBundle.LoadAsset()					//从AB包中加载文件，通过名字加载（不推荐）
assetBundle.LoadAsset(, typeof())		//从AB包中加载文件，通过名字和类型加载（返回Object类型，需要as成对应的类型）
assetBundle.LoadAsset<>()				//从AB包中加载文件，通过名字和泛型加载（热更新无法使用）
AssetBundle.LoadFromFileAsync()			//异步加载AB包，返回AssetBundleCreateRequest
AssetBundleCreateRequest				//AB包创建请求，可以在协程里返回它挂起协程，直到加载结束
assetBundleCreateRequest.assetBundle	//AB包加载完毕后，可以通过它来获取AB包
assetBundle.LoadAssetAsync()			//异步加载AB包中资源，返回AssetBundleRequest
AssetBundleRequest						//AB包请求，可以在协程里返回它挂起协程，直到加载结束
assetBundleRequest.asset				//从AB包中加载资源完毕后，可以通过它来获取资源
AssetBundle.UnloadAllAssetBundles()		//卸载所有AB包。如果传入true还会一并卸载所有AB包中的资源
assetBundle.Unload()					//卸载该AB包。如果传入true还会一并卸载该AB包中的所有资源
```

## 从AB包中加载资源

从 AB 包加载资源非常简单，先加载指定路径的 AB 包，然后从加载出来的 AB 包内加载资源即可

```c#
//加载AB包
AssetBundle ab = AssetBundle.LoadFromFile(Application.streamingAssetsPath + "/" + "model");
//加载AB包中的资源
GameObject obj = ab.LoadAsset<GameObject>("Cube");
Instantiate(obj);
```

其中，`AssetBundle.LoadFromFile` 方法需要指定AB包所在的文件路径  
这也是为何建议在打 AB 包时建议勾选拷贝到 streamingAssetsPath 文件夹的选项，  
因为我们可以直接调用 `Application.streamingAssetsPath` 来直接读取该文件夹下的文件

而`assetBundle.LoadAsset`有三种重载：

- 直接输入名字，返回`Object`类型的加载方法（不推荐，因为可能需要同名不同类型的资源）

  ```c#
  GameObject obj = assetBundle.LoadAsset("Cube");
  ```
- 输入名字再输入类型，返回`Object`类型的加载方法（需要`as`成我们需要的类型）

  ```c#
  GameObject obj = ab.LoadAsset("Cube", typeof(GameObject)) as GameObject;
  ```
- 输入泛型再输入名字，返回泛型的加载方法（很方便，但由于 Lua 不支持泛型而导致它无法用于热更新）

  ```c#
  GameObject obj = assetBundle.LoadAsset<GameObject>("Cube");
  ```

> **注意！同一AB包不能重复加载，否则报错**

## 异步加载AB包资源

AB包的异步加载需要用到协同程序

其中加载AB包和加载AB包中的资源都可以异步加载，也就是让协程挂起后等待加载完成后在继续执行协程内的逻辑

```c#
public Image img;

void Start()
{
    StartCoroutine(LoadABRes("head", "quanlity_0"));
}

IEnumerator LoadABRes(string ABName, string resName)
{
    AssetBundleCreateRequest assetBundleCreateRequest = AssetBundle.LoadFromFileAsync(Application.streamingAssetsPath + "/" + ABName);
    yield return assetBundleCreateRequest;
    AssetBundleRequest assetBundleRequest = assetBundleCreateRequest.assetBundle.LoadAssetAsync<Sprite>(resName);
    yield return assetBundleRequest;
    img.sprite = assetBundleRequest.asset as Sprite;
}
```

其中`AssetBundleCreateRequest`是由`AssetBundle.LoadFromFileAsync`返回的加载AB包请求，  
`yield return`它可以挂起协程直至加载完毕，加载完毕后，就可以通过`assetBundleCreateRequest.assetBundle`来得到AB包

而`assetBundle.LoadAssetAsync`是异步加载其中的资源，  
返回`AssetBundleRequest`的加载资源请求，`yield return`它可以挂起协程直至加载完毕  
加载完毕后，就可以通过`assetBundleRequest.asset`来得到加载的资源

## 卸载所有的AB包资源

卸载所有加载的AB包，参数为`bool`类型，  
如果传入`ture`，则将会把所有的AB包中加载的资源一并也卸载了（很可能会造成场景贴图丢失等问题，因此一般传入false）

```c#
AssetBundle.UnloadAllAssetBundles(false);
```

## 卸载某个AB包资源

将该 AB 包卸载，如果传入 `ture`，则该 AB 包中加载的资源一并也卸载了（很可能会造成场景贴图丢失等问题，因此一般传入 `false`）

```c#
assetBundle.Unload(false);
```


