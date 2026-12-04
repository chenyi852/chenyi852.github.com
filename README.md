# 陈熠的博客 | Chen Yi Blog

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题构建的个人博客。

## 快速开始

### 本地预览

```bash
hugo server --bind 0.0.0.0 --port 1313
```

浏览器访问 http://localhost:1313/

### 创建新文章

```bash
hugo new content posts/2026-12-04-my-post.md
```

文章 front matter 最简格式：

```yaml
---
title: "文章标题"
date: 2026-12-04
draft: false
---
```

- `date`：可以只写日期（`2026-12-04`），也可以省略（Hugo 从文件名自动提取）
- `tags`：可选，不需要标签就不写
- `draft`：`true` 为草稿（不会发布），`false` 为正式发布

### 在文章中插入图片

将图片放到 `static/images/` 目录下，然后在 Markdown 中引用：

```
![图片说明](/images/my-photo.jpg)
```

例如，图片路径为 `static/images/screenshot.png`，则在文章中写：

```markdown
![截图](/images/screenshot.png)
```

> 注意：`static/` 目录下的文件会原样复制到站点根目录，所以引用路径以 `/images/` 开头，不需要写 `static/`。

### 构建生产版本

```bash
hugo --gc --minify --baseURL https://chenyi852.github.io/
```

输出到 `public/` 目录。

## 项目结构

```
├── content/posts/    # 博客文章（Markdown）
├── content/about.md  # 关于页
├── content/archive.md # 归档页
├── static/images/    # 图片资源
├── themes/PaperMod/  # 主题（直接内置）
├── hugo.toml         # 站点配置
├── .github/workflows/hugo.yml  # GitHub Actions 自动部署
└── archetypes/       # 新文章模板
```

## 部署

推送到 `master` 分支后，GitHub Actions 自动构建并部署到 GitHub Pages。

需在 GitHub 仓库 Settings → Pages → Source 中选择 **"GitHub Actions"**。

## 历史

- 2019-2026：Jekyll + Hux Blog v1.7.0
- 2026-12：迁移至 Hugo + PaperMod（备份分支 `backup/jekyll-hux-v1.7.0`）