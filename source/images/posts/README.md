---
title: 文章配图目录
layout: false
---

# 文章配图目录

此目录用于存放文章的配图，特别是文章开头的匹配图片。

## 目录结构建议

```
posts/
├── atomic-habits-header.jpg      # 《原子习惯》文章配图
├── default-header.jpg            # 默认文章配图
└── category-{分类名}/           # 按分类组织的图片
```

## 使用方法

### 1. 在文章Front-matter中添加图片配置
```yaml
---
title: 文章标题
date: 2025-12-06
header_image: /images/posts/custom-header.jpg
header_image_alt: 图片描述文字
---
```

### 2. 图片命名规范
- 使用小写字母、数字和连字符
- 描述性文件名，如：`atomic-habits-header.jpg`
- 保持一致的命名风格

### 3. 图片规格建议
- **尺寸**：1200×600像素（16:8比例）
- **格式**：JPG或PNG
- **大小**：压缩后不超过300KB
- **风格**：与博客整体风格协调

## 当前可用的默认图片

暂无默认图片，您可以：
1. 添加自己的图片到此目录
2. 使用在线图片并直接引用URL
3. 暂时不使用文章配图功能

## 注意事项
- 确保图片有合适的alt文本
- 考虑图片版权问题
- 优化图片大小以提高加载速度