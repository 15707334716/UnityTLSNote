<<<<<<< HEAD
# UnityTLSNote
Unity唐老狮课堂笔记
=======
---
title: README
date: 2024-03-02T18:43:54Z
---

# 唐老狮 Unity 实战就业路线 · 学习笔记

> 作者：文KRIFE齐

本仓库是基于 **[唐老狮 Unity 实战就业路线](https://www.yxtown.com/goods/show/66)** 等系列课程的系统性学习笔记，涵盖从 C# 语言基础到 Unity 高级开发的完整知识体系，采用 Obsidian 双向链接构建"第二大脑"。

---

## 笔记结构总览

笔记按功能领域进行分类，每个系列有独立的代号（用于快速检索与交叉引用）。

### 🟢 前置基础

| 代号 | 系列 | 说明 |
|------|------|------|
| [[CS——CSharp笔记\|CS]] | C# 四部曲 | 入门 → 基础 → 核心 → 进阶 + 知识补充，学习 Unity 的必备前置 |

### 🔵 Unity 核心四部曲

| 代号 | 系列 | 内容概要 |
|------|------|----------|
| [[U1——Unity入门系列\|U1]] | Unity 入门 | 环境搭建、界面基础、脚本基础、GameObject/Transform/Input/物理/音效等核心组件 |
| [[U2——Unity基础系列\|U2]] | Unity 基础 | 3D 数学（向量/四元数）、协程、资源加载、物理射线检测 |
| [[U3——Unity核心系列\|U3]] | Unity 核心 | 2D 开发（Sprite/Tilemap）、动画系统（Animation/Animator/2D骨骼/3D动画）、导航寻路 |
| [[U4——Unity进阶系列\|U4]] | Unity 进阶 | Input System、ScriptableObject、Video Player、Addressables、TextMeshPro |

### 🟡 专项专题

| 代号 | 系列 | 内容概要 |
|------|------|----------|
| [[UG——UI系统笔记\|UG]] | UI 系统四部曲 | IMGUI → NGUI → UGUI → FairyGUI，从调试工具到商业级 UI 方案 |
| [[UD——Unity数据持久化笔记\|UD]] | 数据持久化四部曲 | PlayerPrefs → XML → JSON → 二进制，从小数据到安全高效存储 |
| [[UH——Unity热更新笔记\|UH]] | 热更新方案 | AssetBundle / xLua / toLua / ILRuntime / HybridCLR |
| [[UN——Unity网络开发相关\|UN]] | 网络开发 | Socket (TCP/UDP) / FTP / HTTP / Protobuf 消息协议 |
| [[UP——Unity性能优化笔记\|UP]] | 性能优化 | Profiler 分析 → CPU 优化 → GPU 优化 → 内存管理 |
| [[US——Unity Shader开发入门\|US]] | Shader 开发 | 渲染管线 / ShaderLab & CG / 光照与纹理 / 屏幕后处理 / 实践效果 |
| [[UM——Unity移动平台相关\|UM]] | 移动平台开发 | Android 打包调试 / Java 语法 / Unity-Android 交互 / SDK 接入 |
| [[UED——Unity编辑器拓展\|UED]] | 编辑器拓展 | 菜单拓展 / 窗口拓展 / Inspector 重绘 / Scene 辅助绘制 / 资源管理 |

### 🟣 工程实践

| 代号 | 系列 | 内容概要 |
|------|------|----------|
| [[UFW——程序框架相关笔记\|UFW]] | 程序框架 | 单例/对象池/事件中心等基础模块 → MVC/MVP/MVVM/PureMVC → ZMUI 框架 |
| [[MI——模拟面试题整理\|MI]] | 模拟面试 | 30 套 Unity 面试题整理（MI L1 ~ L30） |
| [[PP——实践项目笔记\|PP]] | 实践项目 | ARPG 独立游戏开发 |
| [[UEX——Unity额外知识\|UEX]] | 额外知识 | A\*寻路算法等散课笔记与课外补充 |

---

## 学习路线建议

```
C# 四部曲 (CS) ──→ Unity 入门 (U1) ──→ Unity 基础 (U2) ──→ Unity 核心 (U3)
                                                                    │
                    ┌─── 数据持久化 (UD) ←──────────────────────────┘
                    │
                    └──→ UI 系统 (UG) ──→ Unity 进阶 (U4)
                                               │
                    ┌──────────────────────────┼──────────────────────┐
                    ↓                          ↓                      ↓
              热更新 (UH)              性能优化 (UP)            Shader (US)
                    │                          │                      │
                    ├──────────────────────────┼──────────────────────┘
                    ↓                          ↓
              网络开发 (UN)           移动平台 (UM)
                    │
                    └──→ 程序框架 (UFW) ──→ 实践项目 (PP)

编辑器拓展 (UED) 可在学习 U2 后随时穿插学习
```

---

## 仓库统计

- **知识系列**: 17 个
- **涵盖从零基础到就业的完整 Unity 开发技能树**
- **工具链覆盖**: C# / Unity Editor / ShaderLab / Lua / Java / Protobuf
- **框架与方案**: MVC / MVP / MVVM / PureMVC / ZMUI / xLua / toLua / ILRuntime / HybridCLR

---

## 待完成

- [ ] HybridCLR 热更新系列（更新中）
- [ ] U4 进阶系列后续内容（Timeline、粒子系统、光照进阶、地形系统、DoTween 等）
- [ ] 独立游戏开发 ARPG 项目笔记（停更）
>>>>>>> 87ca457 (init: Unity唐老狮课堂笔记 vault 初始化)
