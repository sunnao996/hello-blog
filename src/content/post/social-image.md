---
title: "社交图片示例"
publishDate: "27 January 2023"
description: "一篇演示如何在文章前置元数据中添加自定义社交图片卡片的示例文章"
tags: ["示例", "博客", "图片"]
ogImage: "/social-card.png"
---

## 为文章添加自定义社交图片

这篇文章演示了如何为博客文章添加自定义的 [Open Graph](https://ogp.me/) 社交图片,也称为 OG 图片。
通过在文章的前置元数据中添加可选的 ogImage 属性,你可以禁用 [satori](https://github.com/vercel/satori) 为该页面自动生成图片。

如果你打开这个 Markdown 文件 `src/content/post/social-image.md`,你会看到 ogImage 属性被设置为位于 public 文件夹中的图片[^1]。

```yaml
ogImage: "/social-card.png"
```

你可以在[这里](https://astro-cactus.chriswilliams.dev/social-card.png)查看为这个模板页面设置的图片。

[^1]: 图片本身可以放在任何你喜欢的位置。
