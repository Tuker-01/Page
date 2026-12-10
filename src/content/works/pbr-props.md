---
title: 'PBR 道具制作与材质烘焙'
summary: '基于 3ds Max、RizomUV 与 Substance Painter 的完整 PBR 道具制作流程，包含高低模烘焙、多图层纹理绘制与实景质感还原。'
category: '程序化资产'
engine: '3ds Max / Substance Painter'
year: '2026'
date: 2026-12-10
featured: false
cover: '/images/works/pbr-prop-barrel.jpg'
role: '模型、UV 与 PBR 材质制作'
tags: ['PBR', '3ds Max', 'Substance Painter', 'RizomUV', '贴图烘焙']
order: 8
---

## 制作流程

1. **高低模制作**：在 3ds Max 中完成道具的高模与低模搭建（规范流程由中模雕刻高模、高模拓扑低模）。
2. **UV 展开**：使用 RizomUV 进行 UV 拆分与排布，将 UV 信息保存至 FBX 模型文件（复杂资产采用多象限 UV）。
3. **高模烘焙低模**：烘焙法线（Normal）、环境光遮蔽（AO）等基础贴图，并导出 PBR 所需贴图通道（基础色、法线、金属度、粗糙度、AO 等）。
4. **Substance Painter 纹理绘制**：参考现实世界材质照片，通过多层材质与遮罩叠加表现锈蚀、磨损、污渍与做旧质感。

## 作品展示

### 锈蚀煤油灯
![锈蚀煤油灯 PBR 渲染](./images/pbr-prop-lantern.jpg)

### 做旧木凳
![做旧木凳 PBR 渲染](./images/pbr-prop-stool.jpg)

### 古井亭材质图层（Substance Painter）
![古井亭 Substance Painter 材质制作界面](./images/pbr-prop-well-sp.jpg)
