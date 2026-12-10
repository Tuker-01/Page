---
title: 'UE5 地形制作（山地与沙漠）'
summary: '结合 Houdini 高度图与 UE5 多层地形混合材质实现山地环境，并通过 UE5 蓝图笔刷噪声程序化生成沙漠地形。'
category: '程序化资产'
engine: 'Unreal Engine 5'
year: '2026'
date: 2026-12-10
featured: true
cover: '/images/works/ue5-terrain-mountain.jpg'
role: '地形生成与材质制作'
tags: ['UE5', 'Houdini', '地形材质', '蓝图笔刷', '程序化']
order: 4
---

## 1. 山地地形与多层混合材质

- **高度图来源**：地形高度图可通过 Houdini 程序化制作并导入 UE5。
- **多材质混合**：整合草地、岩石、泥土、积雪与积水五类地表材质。
- **坡度与距离控制**：
  - 草地与岩石通过坡度遮罩自动混合；
  - 泥土使用 UV 摄像机距离遮罩，实现远近细节动态变化，减弱大尺度平铺感；
  - 积雪与积水结合噪声贴图，并按坡度与高度共同控制分布区域。

## 2. 沙漠地形（UE5 蓝图笔刷）

使用 UE5 蓝图地形笔刷（Blueprint Brush）结合程序化噪声生成连绵起伏的沙丘地貌与地表细节。

![UE5 蓝图笔刷噪声生成的沙漠地形](./images/ue5-terrain-desert.jpg)
