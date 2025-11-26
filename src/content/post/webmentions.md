---
title: "在 Astro Cactus 中添加 Webmentions"
description: "这篇文章介绍了如何在你的网站中添加 webmentions 功能"
publishDate: "11 Oct 2023"
tags: ["网络提及", "astro", "社交"]
updatedDate: 6 December 2024
pinned: true
---

## 快速上手

1. 在你的主页上添加一个链接,指向你的 GitHub 个人资料和/或电子邮件地址,按照 [IndieLogin](https://indielogin.com/setup) 的说明操作。你_可以_通过 `src/components/SocialList.astro` 来完成此操作,如果这样做,请确保为相关链接添加 `isWebmention` 属性。
2. 在 [Webmention.io](https://webmention.io/) 创建账户,输入你的网站地址。
3. 将链接源和 API 密钥添加到 `.env` 文件中,分别使用键名 `WEBMENTION_URL` 和 `WEBMENTION_API_KEY`,你可以重命名模板中找到的 `.env.example` 文件。你也可以在这里添加可选的 `WEBMENTION_PINGBACK` 链接。
4. 访问 [brid.gy](https://brid.gy/) 并登录你想要关联的每个社交账户。
5. 发布并构建你的网站,记得添加 API 密钥,现在它应该已经准备好接收 webmentions 了!

## 什么是 webmentions

简而言之,这是一种通过社交媒体在你网站的各个页面上显示用户的点赞、评论、转发等内容的方式。

此主题显示每篇博客文章收到的点赞、提及和回复数量。还有一些其他的 webmentions 类型我没有包含,比如转发,这些目前被过滤掉了,但应该不难添加。

## 在你自己的网站上添加的步骤

你需要创建几个账户才能让一切运行起来。但首先,你需要确保你的社交链接是正确的。

### 添加指向你个人资料的链接

首先,你需要在网站上添加一个链接来证明所有权。如果你查看 [IndieLogin](https://indielogin.com/setup) 的说明,它给你提供了两个选项,电子邮件地址和/或 GitHub 账户。我创建了组件 `src/components/SocialList.astro`,你可以在其中将详细信息添加到 `socialLinks` 数组中,只需为相关链接包含 `isWebmention` 属性,这将添加 `rel="me authn"` 属性。无论你使用哪种方式,请确保你的标记中有一个链接,如 IndieLogin 的[说明](https://indielogin.com/setup)所示。

```html
<a href="https://github.com/your-username" rel="me">GitHub</a>
```

### 在 Webmention.io 注册

接下来,前往 [Webmention.io](https://webmention.io/) 并使用你的域名创建账户,例如 `https://astro-cactus.chriswilliams.dev/`。请注意,.app 顶级域名无法正常工作。登录后,它会给你几个链接供你的域名接受 webmentions。记下这些链接并创建一个 `.env` 文件(这个模板包含一个示例 `.env.example`,你可以重命名)。使用键/值 `WEBMENTION_URL` 和 `WEBMENTION_API_KEY` 分别添加链接源和 API 密钥,如果需要还可以添加可选的 `WEBMENTION_PINGBACK` 网址。请尽量不要将其发布到代码仓库!

:::note
你不必包含 pingback 链接。可能是巧合,但在添加它之后,我开始在邮箱中收到更多的垃圾邮件,告诉我网站可以做得更好。说实话,他们说得没错。我现在已经删除了它,但这取决于你。
:::

### 在 Brid.gy 注册

现在你需要使用 [brid.gy](https://brid.gy/)。顾名思义,它将你的网站连接到你的社交媒体账户。对于你想设置的每个账户(例如 Mastodon),点击相关按钮并连接你希望 brid.gy 搜索的每个账户。需要再次注意的是,brid.gy 目前对 .app 顶级域名存在问题。

## 测试是否一切正常

设置好一切后,现在是构建和发布网站的时候了。**记住**要在你的托管服务中设置环境变量 `WEBMENTION_API_KEY` 和 `WEBMENTION_URL`。

你可以通过 [webmentions.rocks](https://webmention.rocks/receive/1) 发送测试 webmention 来检查一切是否正常工作。使用你的域名登录,输入验证码,然后输入你想测试的页面网址。例如,要测试本页面,我会添加 `https://astro-cactus.chriswilliams.dev/posts/webmentions/`。要在你的网站上查看它,重新构建或在本地(重新)启动开发模式,你应该会在页面底部看到结果。

你还可以通过他们的 [API](https://github.com/aaronpk/webmention.io#api) 在浏览器中查看任何测试提及。

## 需要添加的内容,需要考虑的事项

- 目前,只有在重新构建或重启开发模式时才会获取新的 webmentions,这显然意味着如果你不经常更新网站,你就不会获得很多新内容。添加一个 cron 作业来运行 `src/utils/webmentions.ts` 中的 `getAndCacheWebmentions()` 函数并用新内容填充你的博客应该相当简单。这可能是我接下来要添加的内容,作为一个 GitHub action。

- 我看到有些提及有重复。不幸的是,它们很难过滤,因为它们有不同的 ID。

- 我不太喜欢那个用于链接到评论/回复的小外部链接图标。它在移动设备上由于尺寸原因不太好,将来可能会更改它。

## 致谢

非常感谢 [Kieran McGuire](https://github.com/chrismwilliams/astro-theme-cactus/issues/107#issue-1863931105) 与我分享此功能和有用的帖子。我以前从未听说过 webmentions,现在通过这次更新,希望其他人也能使用它们。此外,[kld](https://kld.dev/adding-webmentions/) 和 [ryanmulligan.dev](https://ryanmulligan.dev/blog/) 的文章和示例在设置和集成方面真的很有帮助,如果你想了解更多信息,这两个都是很好的资源!
