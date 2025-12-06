---
title: {{ title }}
date: {{ date }}
updated: {{ date }}
tags:
categories:
# 文章配图配置（可选）
header_image: /images/posts/default-header.jpg
header_image_alt: {{ title }} - 配图
# 首字放大效果已自动启用
---

<!-- 文章开头会自动显示配图（如果设置了header_image） -->
<!-- 首字会自动放大显示 -->

在这里开始撰写您的文章内容。文章的第一个字符会自动放大显示，形成优雅的首字下沉效果。

如果您设置了 `header_image`，文章开头会显示配图。

## 文章内容

这里是文章的正文内容。首字放大效果只应用于文章的第一个段落。

### 代码示例
```python
def example():
    print("代码块不受首字放大影响")
```

### 列表示例
- 列表项1
- 列表项2
- 列表项3

## 使用建议

1. **首字放大**：自动应用于文章第一个段落
2. **文章配图**：在Front-matter中设置 `header_image`
3. **图片优化**：建议使用1200×600像素的图片
4. **响应式设计**：所有效果都支持移动设备

---

*使用 `hexo new post-with-header "文章标题"` 创建带配图模板的文章*