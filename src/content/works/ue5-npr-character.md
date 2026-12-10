---
title: 'UE5 卡通角色渲染（PBR + NPR）'
summary: '基于 Unreal Engine 5 的 PBR 与 NPR 混合卡通角色着色方案，结合遮罩分区、Kajiya-Kay 头发各向异性高光与皮肤次表面散射。'
category: 'Shader & 渲染'
engine: 'Unreal Engine 5'
year: '2026'
date: 2026-12-10
featured: true
cover: '/images/works/ue5-npr-character.jpg'
role: 'Shader 实现 / 角色渲染'
tags: ['UE5', 'NPR', 'PBR', 'Kajiya-Kay', 'SSS']
order: 1
---

## 实现思路

在 Unreal Engine 5 中构建 PBR 与 NPR 结合的风格化卡通角色渲染管线，兼顾二次元明暗风格与局部真实材质质感。

## 核心技术点

1. **混合着色模型**：采用 `Lambert + 局部 PBR` 的混合光照方案，在保留清晰卡通色块与明暗层次的同时，为金属、配饰等材质保留真实的高光与环境反射表现。
2. **遮罩驱动的分区控制**：通过材质遮罩区分不同部位（皮肤、布料、金属、头发等），实现差异化的着色参数与高光控制。
3. **头发各向异性高光（Kajiya-Kay）**：基于 Kajiya-Kay 模型制作跟随发丝切线方向的各向异性高光带，增强头发丝绸质感与立体感。
4. **皮肤次表面散射（SSS）**：为皮肤区域加入柔和的次表面散射效果，改善明暗交界处的生硬过渡，提升通透感。
5. **描边与后期处理**：配合外轮廓描边与后期调色，统一整体画面风格。
