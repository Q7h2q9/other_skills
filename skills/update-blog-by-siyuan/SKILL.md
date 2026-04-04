---
name: update-blog-by-siyuan
description: Sync articles from SiYuan Note to Hexo blog — search, transform, copy images, and deploy. Use when the user asks to publish or sync a SiYuan document to the blog.
---

# sync-siyuan — 思源笔记同步到 Hexo 博客

将思源笔记文档同步发布到 Hexo Butterfly 博客，包括正文转换和图片复制。

## Pre-check

1. 思源 MCP 可用：`mcp__siyuan-mcp__unified_search` 能正常调用
2. 博客目录存在：`source/_posts/` 可访问
3. 图片目录存在：`source/post_imgs/` 可访问
4. 思源数据目录可访问：`D:/299792458/Q7h2q9/data/assets/`

未满足时：提示用户检查思源是否运行、MCP 是否配置、路径是否正确。

## Usage

```
/sync-siyuan <文档标题>
```

参数：`$ARGUMENTS` — 思源文档标题（支持模糊匹配）

## 关键路径

| 用途 | 路径 |
|------|------|
| 思源 assets | `D:/299792458/Q7h2q9/data/assets/` |
| 博客文章目录 | `D:/299792458/blog/butterfly/source/_posts/` |
| 博客图片目录 | `D:/299792458/blog/butterfly/source/post_imgs/` |

## Workflow

### 1. 搜索思源文档

使用 `mcp__siyuan-mcp__unified_search`：
- `filename`: "$ARGUMENTS"
- `types`: `["d"]`

无结果 → 告知未找到，结束。
多个结果 → 列出让用户选择。

### 2. 读取文档内容

使用 `mcp__siyuan-mcp__get_document_content` 读取完整 Markdown。

### 3. 处理正文

按顺序执行：
1. 去掉一级标题（`# xxx`）— Hexo 用 frontmatter title
2. 去掉思源 frontmatter（如果有）
3. 清理零宽字符：`\u200b`、`\u200d`、`\u200c`、`\uFEFF`
4. 提取所有图片引用，收集图片文件名列表（用于步骤 4）
5. 替换图片路径：`assets/xxx.png` → `post_imgs/xxx.png`

图片引用格式示例：
- 思源原始：`![image](assets/image-20260305161734-22rhrm8.png)`
- 转换后：`![image](post_imgs/image-20260305161734-22rhrm8.png)`

### 4. 复制图片

对步骤 3 收集的每个图片文件名：

```bash
cp "D:/299792458/Q7h2q9/data/assets/<filename>" "D:/299792458/blog/butterfly/source/post_imgs/<filename>"
```

- 复制前检查源文件是否存在，不存在则警告用户（不中断流程）
- 目标已存在则跳过（避免重复复制）
- 批量复制，一条命令处理多个文件

### 5. 检查博客是否已有该文章

在 `source/_posts/` 下查找同名或相关 .md 文件。

### 6. 生成/更新博客文章

#### 新文章

生成 frontmatter：
```yaml
---
title: <文档标题>
cover:
categories:
tags:
date: <当前时间 YYYY-MM-DD HH:mm:ss>
lastmod: <思源文档更新时间>
---
```

写入 `source/_posts/<文档标题>.md`。
提醒用户补充 cover、categories、tags。

#### 更新已有文章

- 保留原 frontmatter（title、cover、categories、tags、abbrlink、date）
- 只更新 lastmod
- 替换正文内容
- 新增图片同样复制

### 7. 部署（可选）

询问用户是否立即部署。如果是：
```bash
cd D:/299792458/blog/butterfly && hexo clean && hexo g && hexo d
```

注意：部署会推送到 GitHub Pages，确认用户意图后再执行。

### 8. 完成

简要告知：
- 新建/更新
- 文件路径
- 复制了几张图片（如有缺失也列出）

## Error Handling

| 症状 | 原因 | 修复 |
|------|------|------|
| MCP 工具调用失败 | 思源未运行或 MCP 未配置 | 启动思源笔记，检查 MCP 配置 |
| 图片源文件不存在 | 思源中已删除或文件名变更 | 警告用户，继续处理其余图片 |
| frontmatter 解析异常 | 文档格式不标准 | 手动检查思源文档格式 |
| hexo d 失败 | Git 认证或网络问题 | 用户手动执行 `hexo d` |

## Notes

- 思源图片文件名格式：`image-YYYYMMDDHHmmss-随机ID.png`
- 不要修改 `themes/butterfly/` 下的任何文件（submodule）
- abbrlink 由 hexo-abbrlink 插件自动生成，新文章不需要手动填写
- 部署前建议 `hexo s` 本地预览确认
