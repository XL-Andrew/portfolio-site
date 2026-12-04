# 刘钦鹏 · 个人作品集

在线版：https://xl-andrew.github.io/portfolio-site/

单文件 HTML 作品集，无构建、无依赖，直接由 GitHub Pages 托管。

## 目录

```
index.html          全部内容与样式（单文件）
assets/
  jx-*.jpg          经纬智学原型截图
  bid-*.jpg         投标智能体原型截图
  chatbi-*.jpg      经营数据 Agent 原型截图
  portfolio.pdf     打印版作品集（Ctrl/Cmd+P 导出，A4 四页）
  resume.pdf        简历
```

## 改内容

全部在 `index.html` 里，按顺序：

1. 首屏：`#hero` — 标语、三组数字、个人名片
2. 工作经历：`#experience` — `<li>` 复制即新增一段
3. 个人优势：`#skills` — 每张卡右下角 `data-goto` 指向项目卡 id
4. 核心项目：`#work` — 每个 `<article class="project-card">` 含卡片版和 `<template>` 完整案例，两处都要改
5. 联系方式：`#contact`

换主色只改 `:root` 里的 `--accent`。
换头像把 `.avatar` 里的文字换成 `<img src="assets/avatar.jpg" alt="">`。

## 发布

```bash
git add -A && git commit -m "update" && git push
```

Pages 从 `main` 分支根目录发布，推送后约 1 分钟生效。

## 打印

浏览器 `Ctrl/Cmd+P` → A4；已有专门打印样式（隐藏导航与按钮，项目卡不跨页，联系页独立成页）。
