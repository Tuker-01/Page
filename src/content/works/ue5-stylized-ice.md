---
title: 'UE5 风格化冰材质'
summary: '基于 Unreal Engine 5 材质实例的风格化冰雪融合着色器，包含动态积雪遮罩、视差遮蔽、Simplex 噪声顶点膨胀与 NdotV 边缘光。'
category: 'Shader & 渲染'
engine: 'Unreal Engine 5'
year: '2026'
date: 2026-12-10
featured: false
cover: '/images/works/ue5-stylized-ice.jpg'
role: '材质与着色器实现'
tags: ['UE5', '冰材质', '视差遮蔽', '顶点位移', 'Fresnel']
order: 6
---

## 实现思路

在 Unreal Engine 5 中通过可调参数的材质母球与材质实例（`M_Ice` / `M_Ice_Inst`），构建兼具层次感、厚重感与通透感的风格化冰块材质。

## 核心技术点

1. **动态冰雪融合**：基于世界空间法线朝向计算积雪遮罩，通过对比度与阈值控制边缘软硬，实现 `底色 → 积雪 → 冰层` 的级联 `Lerp` 叠加。
2. **视差遮蔽（Parallax Occlusion）**：以程序化 Noise 作为高度图输入，产生冰层内部的深度视差与自遮蔽层次。
3. **顶点膨胀**：结合 `VertexNormal` 与 Simplex 噪声驱动世界位置偏移（World Position Offset），模拟冰块生长的呼吸感。
4. **NdotV 边缘光**：利用法线向量与相机视向向量点乘（`NdotV`），生成视角驱动的动态菲涅尔边缘发光，强化冰块的晶莹剔透感。
