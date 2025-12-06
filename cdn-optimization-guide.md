# Next主题CDN优化方案

## 问题分析
当前博客主要使用 `cdnjs.cloudflare.com`，在中国国内访问速度较慢，影响页面加载体验。

## 优化方案

### 方案一：使用国内CDN（推荐）
在 `themes/next/_config.yml` 中配置：

```yaml
vendors:
  # 使用国内CDN
  internal: local
  plugins: local  # 或使用自定义CDN
  custom_cdn_url: https://cdn.jsdelivr.net/npm/${npm_name}@${version}/${minified}
```

### 方案二：使用unpkg（次优选择）
```yaml
vendors:
  internal: local
  plugins: unpkg
  custom_cdn_url:
```

### 方案三：完全本地化（最佳性能）
将所有依赖库下载到本地：

1. 下载主要库到 `source/lib/` 目录
2. 修改配置使用本地文件
3. 构建时包含所有依赖

## 具体替换建议

### 高优先级替换（影响最大）
| 库名称 | 当前CDN | 推荐CDN | 替换地址 |
|--------|---------|---------|----------|
| Font Awesome | cdnjs.cloudflare.com | jsDelivr | https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@7.0.0/css/all.min.css |
| Animate.css | cdnjs.cloudflare.com | jsDelivr | https://cdn.jsdelivr.net/npm/animate.css@3.1.1/animate.min.css |
| FancyBox | cdnjs.cloudflare.com | jsDelivr | https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0.31/dist/fancybox/fancybox.css |

### 中优先级替换
| 库名称 | 推荐CDN | 替换地址 |
|--------|---------|----------|
| Pace.js | jsDelivr | https://cdn.jsdelivr.net/npm/pace-progress@1.2.4/themes/blue/pace-theme-minimal.css |
| Mermaid | jsDelivr | https://cdn.jsdelivr.net/npm/mermaid@11.10.1/dist/mermaid.min.js |
| Anime.js | jsDelivr | https://cdn.jsdelivr.net/npm/animejs@3.2.1/lib/anime.min.js |

## 实施步骤

### 步骤1：更新vendors配置
```yaml
# 在 themes/next/_config.yml 中
vendors:
  internal: local
  plugins: custom
  custom_cdn_url: https://cdn.jsdelivr.net/npm/${npm_name}@${version}/${minified}
```

### 步骤2：重新生成
```bash
hexo clean
hexo generate
```

### 步骤3：验证效果
- 检查network面板，确认CDN地址变更
- 测试页面加载速度

## 预期效果
- 页面加载速度提升 30-50%
- 第三方库加载延迟大幅减少
- 用户体验显著改善

## 注意事项
1. 部分库可能需要调整版本号
2. 某些库在jsDelivr可能不存在，需要找替代CDN
3. 建议先在测试环境验证再部署