# TA.FOLIO — 作品集与笔记网站

基于 **Astro** 构建的零成本个人网站模板：
- **设计感 + 结构感兼备**：柔和护眼的深/浅双色主题、首页实时程序化视口、16:10 作品集展示画廊、带实时搜索/分类筛选/右侧固定目录大纲（TOC）的技术笔记系统。
- **开箱支持 TA 写作需求**：内置 HLSL / GLSL / C# / Python / VEX 代码高亮与一键复制，以及 KaTeX 数学公式渲染（支持 `$...$` 和 `$$...$$`）。
- **零成本自动上线**：内置 GitHub Actions 配置，配合 **GitHub Desktop** 推送即自动更新网站。

---

## 一、平时怎么修改内容？

### 1. 修改「首页」内容（对照表 + 示例）

首页上的内容分布在两个文件里：**全局配置 `src/config/site.ts`** 和 **首页模板 `src/pages/index.astro`**。

| 首页显示位置 | 当前内容示例 | 修改文件 | 对应字段 / 位置 |
| :--- | :--- | :--- | :--- |
| 左上角站点名称 | `TA.FOLIO` | `src/config/site.ts` | `brand` |
| 顶部导航菜单 | `首页 / 作品 / 笔记 / 关于` | `src/components/Header.astro` | `navItems` 数组（第 9–14 行） |
| 标题上方蓝色胶囊标签 | `Technical Art · Graphics & Pipeline` | `src/config/site.ts` | `heroTag` |
| 首页大标题 | `个人网站` | `src/config/site.ts` | `heroHeading` |
| 首页简介文字 | `这里记录我的作品与笔记。` | `src/config/site.ts` | `heroSubtitle` |
| 两个主按钮文字 | `浏览作品集 →` / `阅读技术笔记` | `src/pages/index.astro` | 第 38–45 行 `hero-actions` |
| 右侧 3D 视口标题与底部小字 | `VIEWPORT · PROCEDURAL MESH` / `Shader / Wireframe` | `src/pages/index.astro` | 第 49–59 行 `hero-viewport` |
| 下方 3 张方向卡片 | `01 实时渲染与 Shader` 等 | `src/pages/index.astro` | `focusPillars` 数组（第 20–24 行） |
| 下方区块标题 | `Selected Works / 精选作品`、`Technical Notes / 最新技术笔记` | `src/pages/index.astro` | 第 80–106 行 |

#### 示例 A：修改首页标题、标签与简介（`src/config/site.ts`）
```ts
export const SITE = {
  brand: 'TA.FOLIO',                            // 左上角网站名称
  heroTag: 'OpenGL · C# · Technical Art',       // 蓝色胶囊小标签
  heroHeading: '好bu 的学习与作品空间',           // 首页大标题
  heroSubtitle: '记录图形学、OpenGL、C# 与渲染管线的学习笔记和作品。', // 副标题简介
  // ...
};
```

#### 示例 B：修改首页底部 3 张方向卡片（`src/pages/index.astro` 第 20–24 行）
可以直接改文字，也可以按相同格式增删卡片：
```ts
const focusPillars = [
  { code: '01', name: '图形学与 OpenGL', desc: '渲染管线、着色器基础、矩阵变换与光照模型' },
  { code: '02', name: 'C# 与引擎开发', desc: 'C# 编程基础、Unity URP 与编辑器工具脚本' },
  { code: '03', name: 'Shader 与美术管线', desc: 'NPR 风格化渲染、水体植被、程序化资产' },
];
```

---

### 2. 修改「关于」页面内容（对照表 + 示例）

「关于」页面的**具体数据**集中在 `src/config/site.ts`，**区块大标题**写在 `src/pages/about.astro`。

| 「关于」页显示位置 | 当前内容示例 | 修改文件 | 对应字段 / 位置 |
| :--- | :--- | :--- | :--- |
| 顶部名字（大标题） | `好bu` | `src/config/site.ts` | `author` |
| 名字下方蓝色头衔 | `Technical Artist · 技术美术` | `src/config/site.ts` | `role` |
| 头衔下方简介 | `这里记录我的作品与笔记。` | `src/config/site.ts` | `heroSubtitle`（默认与首页共用；想单独写可直接改 `src/pages/about.astro` 第 12 行） |
| 区块标题「学习方向」 | `SKILL MATRIX / 学习方向` | `src/pages/about.astro` | 第 21–22 行 |
| 4 张学习方向 / 技能卡片 | `图形与着色器`、`引擎与渲染管线` 等 | `src/config/site.ts` | `skills` 数组（第 24–41 行） |
| 区块标题「经历」 | `TIMELINE / 经历` | `src/pages/about.astro` | 第 45–46 行 |
| 经历时间线内容 | `2026/11/24 — 至今` 等 | `src/config/site.ts` | `timeline` 数组（第 44–55 行） |
| 底部联系卡片标题与说明 | `Contact / 交流 / 此处发邮件` | `src/pages/about.astro` | 第 67–69 行 |
| 邮箱与社交链接按钮 | `发送邮件` / `GitHub ↗` 等 | `src/config/site.ts` | `social` 对象（第 16–21 行，留空 `''` 自动隐藏） |

#### 示例 A：修改个人署名、头衔与联系方式（`src/config/site.ts`）
```ts
export const SITE = {
  author: '好bu',
  role: 'Technical Artist · 学习中',

  // 留空字符串 '' 的平台按钮会自动隐藏
  social: {
    github: 'https://github.com/Tuker-01',
    artstation: '',
    bilibili: 'https://space.bilibili.com/你的ID',
    email: '1249448394@qq.com',
  },
  // ...
};
```

#### 示例 B：修改或新增「学习方向」卡片（`src/config/site.ts` 的 `skills`）
每组 `{ group, items }` 对应页面上的一张卡片，可以自由修改条目或新增一张卡片：
```ts
  skills: [
    {
      group: '图形学与着色器',
      items: ['OpenGL / GLSL', 'HLSL / Shader Graph', 'PBR & 风格化渲染 (NPR)'],
    },
    {
      group: '编程与引擎基础',
      items: ['C# 基础与面向对象', 'Unity URP / HDRP', 'RenderDoc 抓帧分析'],
    },
    // 按相同格式继续添加新的卡片...
  ],
```

#### 示例 C：修改或新增「经历」时间线（`src/config/site.ts` 的 `timeline`）
```ts
  timeline: [
    {
      period: '2026/11 — 至今',
      title: '系统学习 OpenGL 与 C#',
      detail: '跟随 LearnOpenGL 搭建渲染管线基础，同时巩固 C# 语法并持续输出学习笔记。',
    },
    {
      period: '2026/10',
      title: '搭建个人作品集与笔记站',
      detail: '基于 Astro + GitHub Pages 完成个人站点搭建与自动部署。',
    },
  ],
```

#### 示例 D：修改「关于」页的区块标题或单独写简介（`src/pages/about.astro`）
```astro
<!-- 第 12 行：把 {SITE.heroSubtitle} 换成自定义文字，即可与首页简介区分开 -->
<p class="page-desc">正在学习实时渲染、OpenGL 与 C# 的技术美术新人，欢迎交流。</p>

<!-- 第 21-22 行：修改区块英文小标与中文标题 -->
<p class="section-eyebrow">Learning Path</p>
<h2 class="section-title">学习方向</h2>
```

---

### 3. 新增一个作品集项目
1. 把作品封面图（PNG / JPG / WebP）或演示视频（MP4）放到 `public/images/works/`。
2. 在 `src/content/works/` 目录下新建一个 `.md` 文件（例如 `my-shader.md`），开头写好元信息：
   ```markdown
   ---
   title: '你的作品标题'
   summary: '一句话概括亮点与技术方案'
   category: 'Shader & 渲染'   # 可选：Shader & 渲染 / 程序化资产 / 工具与管线 / 特效 VFX
   engine: 'Unity URP'         # 例如：Unreal Engine 5 / Houdini / Blender
   year: '2026'
   date: 2026-11-24
   featured: true              # 设为 true 会出现在首页精选
   cover: '/images/works/你的封面图.png'
   video: '/images/works/你的演示视频.mp4' # 可选，不需要可以删掉这一行
   role: 'Shader 编写 / 独立实现'
   tags: ['HLSL', 'URP']
   order: 1                    # 数字越小排序越靠前
   ---

   ## 项目目标
   这里用 Markdown 写你的作品拆解……
   ```

### 4. 新增一篇技术笔记
在 `src/content/notes/` 目录下新建一个 `.md` 文件（例如 `my-note.md`）：
```markdown
---
title: '你的笔记标题'
summary: '这篇笔记讲了什么'
category: 'OpenGL'          # 可自由填写任意分类名（如 OpenGL / C# / 渲染管线等）
date: 2026-11-24
tags:
  - OpenGL
---

## 正文标题
正文里的 `##` 和 `###` 标题会自动生成右侧目录大纲。
```
> 笔记中的图片建议放到 `src/content/notes/image/`（或 `images/`），并用相对路径引用（例如 `![说明](./image/xxx.png)`），这样本地预览、Obsidian 和 GitHub Pages 都能正常显示。

---

## 二、本地预览（修改时实时查看效果）

在 `D:\ta-portfolio` 目录下打开终端，运行：

```bash
npm run dev
```

打开终端里显示的 `http://localhost:4321` 即可实时预览。

---

## 三、用 GitHub Desktop 免费上线（GitHub Pages）

1. **在 GitHub Desktop 添加本项目**：
   - 打开 GitHub Desktop → 菜单栏 `File` → `Add local repository...` → 选择 `D:\ta-portfolio`。
   - 如果提示还不是 Git 仓库，点击提示里的 **`create a repository`** 初始化本地仓库。
2. **提交并发布到 GitHub**：
   - 在左下角写一句提交说明（例如 `Initial commit`），点击 **Commit to main**。
   - 点击顶部 **Publish repository**：
     - 仓库名推荐填 **`你的GitHub用户名.github.io`**（这样网址最简洁，就是 `https://你的用户名.github.io`）。
     - 也可以填任意名字如 `ta-portfolio`（网址会是 `https://你的用户名.github.io/ta-portfolio`，本项目已自动适配路径，无需改代码）。
     - **取消勾选** "Keep this code private"（GitHub Pages 免费版需要公开仓库）。
3. **开启 GitHub Pages（只需设置一次）**：
   - 打开你在网页上的 GitHub 仓库 → 点击 **Settings** → 左侧 **Pages**。
   - 在 **Build and deployment → Source** 下拉框中，选择 **GitHub Actions**。
4. **以后日常更新**：
   - 写完新笔记或放好新作品 → 打开 **GitHub Desktop** → Commit → **Push origin**。
   - 等待约 1 分钟，网站就会自动重新构建并上线！
