# AsciiDoc Syntax Quick Reference

> 本参考面向 AI 编写 AsciiDoc 文档。语法优先，简洁示例，无冗余说明。
>
> ⚠️ **关键区分 Markdown**：见最后一节。

---

## 文档头

```asciidoc
= 文档标题
:doctype: book
:imagesdir: images
:toc:

include::01-章节一.adoc[]
include::02-章节二.adoc[]
```

---

## 标题

| 语法 | 说明 |
|------|------|
| `= 标题` | 文档标题（level 0） |
| `== 标题` | 一级章节 |
| `=== 标题` | 二级章节 |
| `[discrete]` + `===` | 离散标题（不参与 TOC 编号） |

**约束**：不要手动编号 `=== 4.4 并发数据`，用 `=== 并发数据`。

---

## 段落与文本格式

### 段落
```asciidoc
普通段落。

 前导空格 = literal 段落（保留格式）。
```

### 文本格式
| 语法 | 输出 |
|------|------|
| `*粗体*` | **粗体** |
| `_斜体_` | _斜体_ |
| `+行内代码+` | `行内代码` |
| `` `反引号` `` | `反引号` |
| `pass:[原始文本]` | 不转义 |
| `^上标^` | <sup>上标</sup> |
| `~下标~` | <sub>下标</sub> |
| `#高亮#` | 高亮 |

---

## 列表

### 无序列表
```asciidoc
* 列表项
** 嵌套
* 列表项
```

### 有序列表
```asciidoc
. Step 1
. Step 2
.. Step 2a（嵌套）
```

### 描述列表
```asciidoc
术语:: 描述在同一行
术语::
  描述在下一行
```

### Checklist
```asciidoc
* [*] 已选中
* [x] 已选中
* [ ] 未选中
```

---

## 链接

| 语法 | 说明 |
|------|------|
| `https://example.com` | 自动链接 |
| `https://example.com[文本]` | 带文本链接 |
| `link:file.adoc[文本]` | 相对文件链接 |
| `xref:document.adoc#section[文本]` | 跨文档引用 |

---

## 图片

```asciidoc
image::images/sunset.jpg[替代文本,width=800]

.图片标题
[#img-id,caption="Figure 1: "]
image::images/sunset.jpg[Sunset,200,100]
```

---

## 代码块

### Listing 块（纯文本）
```asciidoc
....
纯文本内容
保留所有格式
....

.标题
----
代码内容
----
```

### Source 块（语法高亮）
```asciidoc
.标题
[source,ruby]
----
require 'sinatra'
get '/hi' do
  "Hello"
end
----
```

### Callout
```asciidoc
[source,ruby]
----
require 'sinatra' // <1>
----
<1> 库引入
```

### Include
```asciidoc
include::filename.adoc[]

include::filename.adoc[tag=region]
include::filename.adoc[lines=5..10]
```

---

## 表格

### 标准格式
```asciidoc
.标题
|===
|Header 1 |Header 2

|Cell 1 |Cell 2
|Cell 3 |Cell 4
|===
```

### CSV 简化格式
```asciidoc
,===
Artist,Track,Genre

Baauer,Harlem Shake,Hip Hop
,===
```

### 常用属性
| 属性 | 说明 |
|------|------|
| `[%header]` | 第一行作为表头 |
| `cols="1,2,3"` | 列宽比例 |
| `[cols="2*"]` | 两列等宽 |

---

## 警告块（Admonition）

```asciidoc
NOTE: 提示内容

TIP: 技巧

IMPORTANT: 重要

WARNING: 警告

CAUTION: 注意
```

### 块形式
```asciidoc
[NOTE]
====
多行内容
可以包含列表等
====
```

---

## 其他块

| 语法 | 说明 |
|------|------|
| `'''` | 水平线 |
| `<<<'` | 分页符 |
| `****` | 侧边栏 |
| `====` | 示例块 |
| `pass:[<raw>]</raw>]` | 原始内容（不转义） |
| `[quote,作者]` + `____` | 引用块 |

---

## 属性

```asciidoc
:attr-name: 值

使用：{attr-name}
```

### 常用内置属性
| 属性 | 说明 |
|------|------|
| `:toc:` | 生成目录 |
| `:toclevels: 2` | TOC 深度 |
| `:imagesdir: images` | 图片默认目录 |
| `:source-highlighter: rouge` | 代码高亮 |

---

## 注释

```asciidoc
// 单行注释

////
多行注释
在输出中不可见
////
```

---

## ⚠️ Markdown 语法禁区

**以下写法在 AsciiDoc 中无效，禁止使用：**

| Markdown（❌ 禁用） | AsciiDoc（✅ 正确） |
|---------------------|---------------------|
| `# 标题` | `= 标题` |
| `**粗体**` | `*粗体*` |
| `- 列表项` | `* 列表项` |
| `` `代码` `` | `+代码+` |
| `[链接](url)` | `link:url[文本]` |
| `---` 分割线 | `'''` |
| `> 引用` | `[quote]` 块 |
| GitHub Flavored 表格 | `|===` 表格 |

**表格正确语法**：
```asciidoc
|===
| 表头1 | 表头2
|---
| cell1 | cell2
|===
```
