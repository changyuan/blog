# IFLOW.md - Chang Crazy's Blog

## 项目概述

这是一个基于 [Hexo](https://hexo.io/) 的静态博客系统，托管在 GitHub Pages 上。博客名称为 "Chang Crazy's Blog"，副标题为 "升级自己的操作系统"，主要分享技术文章和个人思考。

### 技术栈
- **静态站点生成器**: Hexo 3.9.0
- **主题**: landscape (配置中显示使用 next 主题，但实际安装的是 landscape)
- **部署**: 通过 hexo-deployer-git 部署到 GitHub Pages 和 Gitee Pages
- **搜索**: 使用 hexo-generator-searchdb 提供站内搜索功能

## 项目结构

```
blog/
├── _config.yml              # Hexo 主配置文件
├── package.json            # Node.js 依赖配置
├── source/                 # 博客内容源文件
│   ├── _posts/            # 博客文章（按年份组织）
│   ├── about/             # 关于页面
│   ├── categories/        # 分类页面
│   ├── tags/             # 标签页面
│   ├── images/           # 图片资源
│   └── schedule/         # 日程页面
├── themes/                # 主题目录
│   └── landscape/        # landscape 主题
├── scaffolds/             # 文章模板
└── docs/                 # 文档目录（用于 GitHub Pages）
```

## 开发环境设置

### 前提条件
- Node.js (根据 package.json 中的依赖版本)
- Git

### 安装依赖
```bash
npm install
```

## 常用命令

### 本地开发
```bash
# 启动本地开发服务器（默认端口 4000）
hexo server
# 或简写
hexo s

# 启动服务器并启用草稿模式
hexo server --draft
```

### 内容管理
```bash
# 创建新文章
hexo new "文章标题"

# 创建新页面
hexo new page "页面名称"

# 创建草稿
hexo new draft "草稿标题"

# 发布草稿
hexo publish "草稿标题"
```

### 构建与部署
```bash
# 清理缓存和生成的文件
hexo clean

# 生成静态文件
hexo generate
# 或简写
hexo g

# 部署到配置的 Git 仓库
hexo deploy
# 或简写
hexo d

# 一键生成并部署
hexo generate --deploy
# 或简写
hexo g -d
```

### 其他实用命令
```bash
# 列出所有文章
hexo list post

# 列出所有页面
hexo list page

# 列出所有草稿
hexo list draft

# 列出所有分类
hexo list category

# 列出所有标签
hexo list tag
```

## 文章格式

文章使用 Markdown 格式，位于 `source/_posts/` 目录下。每篇文章包含 Front-matter 和内容两部分：

```markdown
---
title: 文章标题
date: 2023-01-01
updated: 2023-01-02
tags: [标签1, 标签2]
categories: [分类1]
---

文章内容...
```

## 配置说明

### 主配置 (_config.yml)
- **站点信息**: 标题、作者、语言等
- **URL 设置**: 部署到 `http://changyuan.github.io`
- **部署配置**: 同时部署到 GitHub 和 Gitee
- **搜索配置**: 使用 hexo-generator-searchdb 插件
- **字数统计**: 启用文章字数统计和阅读时间估算

### 主题配置 (themes/landscape/_config.yml)
- **菜单**: 首页、归档、RSS
- **侧边栏**: 分类、标签、标签云、归档、最新文章
- **功能**: 启用 fancybox 图片查看器

## 部署流程

博客配置了双平台部署：
1. **GitHub Pages**: `git@github.com:changyuan/changyuan.github.io.git`
2. **Gitee Pages**: `git@gitee.com:changcrazy/changcrazy.git`

部署分支为 `master`。

## 自定义域名

要使用自定义域名：
1. 在 `source/` 目录下创建 `CNAME` 文件
2. 在文件中写入你的域名
3. 重新生成并部署

## 开发约定

1. **文章组织**: 按年份组织在 `source/_posts/` 目录下
2. **图片管理**: 图片存放在 `source/images/` 目录下，可按主题创建子目录
3. **模板使用**: 使用 `scaffolds/` 目录下的模板创建新内容
4. **搜索功能**: 已配置站内搜索，支持中文内容搜索

## 故障排除

### 常见问题
1. **本地服务器无法启动**: 检查端口 4000 是否被占用，或尝试 `hexo clean` 后重新启动
2. **部署失败**: 检查 Git 配置和部署密钥是否正确
3. **搜索功能异常**: 确保已安装 hexo-generator-searchdb 插件

### 调试命令
```bash
# 显示详细调试信息
hexo server --debug

# 检查配置
hexo config
```

## 扩展功能

### 已安装的插件
- hexo-generator-archive: 归档页面生成
- hexo-generator-category: 分类页面生成
- hexo-generator-tag: 标签页面生成
- hexo-generator-searchdb: 搜索数据库生成
- hexo-deployer-git: Git 部署工具
- hexo-server: 本地服务器

### 可考虑的扩展
- 评论系统（如 Disqus、Gitalk）
- 访问统计（如 Google Analytics）
- 社交分享功能
- SEO 优化插件

---

*最后更新: 2025-12-05*  
*基于项目分析生成，适用于 iFlow CLI 上下文*