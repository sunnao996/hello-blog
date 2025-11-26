---
title: "标签唯一性验证"
publishDate: "30 January 2023"
description: "这篇文章用于验证是否删除了重复的标签,无论字符串大小写如何"
tags: ["博客", "博客", "博客", "测试", "博客", "测试", "博客"]
---

## 此文章用于测试 Zod 转换

如果你打开文件 `src/content/post/unique-tags.md`,标签数组中有许多不同大小写的重复博客字符串。

这些重复项作为 `src/content/config.ts` 中的 removeDupsAndLowercase 函数的一部分被删除。
