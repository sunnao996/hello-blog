---
title: "Markdown 元素展示"
description: "这篇文章用于测试和列举各种不同的 Markdown 元素"
publishDate: "22 Feb 2023"
updatedDate: 22 Jan 2024
tags: ["测试", "markdown"]
pinned: true
---

## 这是 H2 标题

### 这是 H3 标题

#### 这是 H4 标题

##### 这是 H5 标题

###### 这是 H6 标题

## 水平分割线

---

---

---

## 强调

**这是粗体文本**

_这是斜体文本_

~~删除线~~

## 引号

"双引号" 和 '单引号'

## 块引用

> 块引用也可以嵌套...
>
> > ...通过连续使用多个大于号...

## 参考引用

一个包含可点击参考引用[^1]的示例,带有指向来源的链接。

第二个包含参考引用[^2]的示例,带有指向来源的链接。

[^1]: 第一个脚注引用,带有返回内容的链接。

[^2]: 第二个引用,带有链接。

如果你查看 `src/content/post/markdown-elements/index.md` 中的这个示例,你会注意到参考引用和 "脚注" 标题是通过 [remark-rehype](https://github.com/remarkjs/remark-rehype#options) 插件添加到页面底部的。

## 列表

无序列表

- 通过以 `+`、`-` 或 `*` 开头来创建列表
- 子列表通过缩进 2 个空格来创建:
  - 更改标记字符会强制开始新列表:
    - Ac tristique libero volutpat at
    - Facilisis in pretium nisl aliquet
    - Nulla volutpat aliquam velit
- 非常简单!

有序列表

1. Lorem ipsum dolor sit amet
2. Consectetur adipiscing elit
3. Integer molestie lorem at massa

4. 你可以使用连续的数字...
5. ...或者将所有数字保持为 `1.`

从偏移量开始编号:

57. foo
1. bar

## 代码

行内 `代码`

缩进代码

    // 一些注释
    line 1 of code
    line 2 of code
    line 3 of code

代码块 "围栏"

```
这里是示例文本...
```

语法高亮

```js
var foo = function (bar) {
	return bar++;
};

console.log(foo(5));
```

### 富表达代码示例

添加标题

```js title="file.js"
console.log("标题示例");
```

Bash 终端

```bash
echo "一个基础终端示例"
```

高亮代码行

```js title="line-markers.js" del={2} ins={3-4} {6}
function demo() {
	console.log("此行标记为已删除");
	// 这行和下一行标记为已插入
	console.log("这是第二个插入的行");

	return "此行使用中性默认标记类型";
}
```

[Expressive Code](https://expressive-code.com/) 可以做的远不止这里展示的,并且包含大量[自定义选项](https://expressive-code.com/reference/configuration/)。

## 表格

| 选项   | 描述                                   |
| ------ | -------------------------------------- |
| data   | 数据文件的路径,提供将传递到模板的数据 |
| engine | 用于处理模板的引擎。默认为 Handlebars  |
| ext    | 目标文件使用的扩展名                   |

### 表格对齐

| 项目     |  价格 | 库存数量 |
| -------- | :---: | -------: |
| 多汁苹果 | 1.99  |      739 |
| 香蕉     | 1.89  |        6 |

### 键盘元素

| 操作             | 快捷键                                      |
| ---------------- | ------------------------------------------- |
| 垂直分割         | <kbd>Alt+Shift++</kbd>                      |
| 水平分割         | <kbd>Alt+Shift+-</kbd>                      |
| 自动分割         | <kbd>Alt+Shift+d</kbd>                      |
| 在分割之间切换   | <kbd>Alt</kbd> + 方向键                     |
| 调整分割区大小   | <kbd>Alt+Shift</kbd> + 方向键               |
| 关闭分割区       | <kbd>Ctrl+Shift+W</kbd>                     |
| 最大化窗格       | <kbd>Ctrl+Shift+P</kbd> + Toggle pane zoom |

## 图片

同一文件夹中的图片:`src/content/post/markdown-elements/logo.png`

![Astro theme cactus logo](./logo.png)

## 链接

[Markdown-it 提供的内容](https://markdown-it.github.io/)
