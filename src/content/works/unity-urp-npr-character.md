---
title: 'Unity URP / HLSL 卡通角色渲染'
summary: '基于 Unity URP 与自定义 HLSL 的卡通角色着色器，实现 LightMap + Ramp 色阶阴影、面部 SDF 方向阴影及 C# 工具实时驱动头部朝向。'
category: 'Shader & 渲染'
engine: 'Unity URP'
year: '2026'
date: 2026-12-10
featured: true
cover: '/images/works/unity-urp-npr-character.jpg'
role: 'HLSL Shader / C# 工具实现'
tags: ['Unity URP', 'HLSL', 'NPR', 'SDF', 'C#']
order: 2
---

## 实现思路

在 Unity URP 管线下使用 HLSL 编写风格化卡通角色着色器，针对角色身体与面部各自的光照痛点分别设计着色方案，并搭配 C# 脚本实现头部朝向数据的实时传递。

## 核心技术点

1. **身体着色（LightMap + Ramp 色阶阴影）**：通过 LightMap 通道控制明暗偏移与材质分区，采样 Ramp 贴图实现柔和可控的多段卡通色阶阴影。
2. **面部 SDF 方向阴影**：使用有向距离场（SDF）阴影贴图替代传统法线明暗计算，解决卡通角色面部在不同光照角度下出现杂乱阴影的问题，保持二次元干净的脸部影形。
3. **C# 工具实时驱动头部方向**：编写 C# 脚本实时获取角色头部骨骼的前向与右向向量并传入材质属性，确保 SDF 面部阴影能够随角色朝向与主光源方向正确翻转和过渡。
