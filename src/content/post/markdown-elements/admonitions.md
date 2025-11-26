---
title: "Markdown 警告提示"
description: "这篇文章展示了 Astro Cactus 中 Markdown 警告提示功能的使用"
publishDate: "25 Aug 2024"
updatedDate: "4 July 2025"
tags: ["markdown", "警告提示"]
---

## 什么是警告提示

警告提示(也称为"旁注")对于提供与你的内容相关的支持性和/或补充信息非常有用。

## 如何使用它们

要在 Astro Cactus 中使用警告提示,请将你的 Markdown 内容包装在一对三个冒号 `:::` 中。第一对还应包括你想要使用的警告提示类型。

例如,使用以下 Markdown:

```md
:::note
突出显示用户应该注意的信息,即使在浏览时也是如此。
:::
```

输出:

:::note
突出显示用户应该注意的信息,即使在浏览时也是如此。
:::

## 警告提示类型

目前支持以下警告提示:

- `note`
- `tip`
- `important`
- `warning`
- `caution`

### Note 注意

```md
:::note
突出显示用户应该注意的信息,即使在浏览时也是如此。
:::
```

:::note
突出显示用户应该注意的信息,即使在浏览时也是如此。
:::

### Tip 提示

```md
:::tip
可选信息,帮助用户获得更大成功。
:::
```

:::tip
可选信息,帮助用户获得更大成功。
:::

### Important 重要

```md
:::important
用户成功所需的关键信息。
:::
```

:::important
用户成功所需的关键信息。
:::

### Caution 警告

```md
:::caution
某个操作的潜在负面后果。
:::
```

:::caution
某个操作的潜在负面后果。
:::

### Warning 危险

```md
:::warning
由于潜在风险而需要用户立即注意的关键内容。
:::
```

:::warning
由于潜在风险而需要用户立即注意的关键内容。
:::

## 自定义警告提示标题

你可以使用以下标记自定义警告提示标题:

```md
:::note[我的自定义标题]
这是一个带有自定义标题的注意提示。
:::
```

输出:

:::note[我的自定义标题]
这是一个带有自定义标题的注意提示。
:::

## GitHub 仓库卡片
你可以添加链接到 GitHub 仓库的动态卡片,在页面加载时,仓库信息将从 GitHub API 获取。

::github{repo="chrismwilliams/astro-theme-cactus"}

你也可以链接 GitHub 用户:

::github{user="withastro"}

要使用此功能,只需使用 "Github" 指令:

```markdown title="链接仓库"
::github{repo="chrismwilliams/astro-theme-cactus"}
```

```markdown title="链接用户"
::github{user="withastro"}
```
