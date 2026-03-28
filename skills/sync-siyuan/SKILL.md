---
name: sync-siyuan
description: Sync articles from SiYuan Note to Hexo blog — search, transform, and deploy. Use when the user asks to publish or sync a SiYuan document to the blog.
---

# sync-siyuan — 思源笔记同步到博客

将思源笔记文档同步发布到 Hexo 博客。

## Pre-check

1. 确认思源 MCP 工具可用：`mcp__siyuan-mcp__unified_search` 能正常调用
2. 确认博客目录存在：`source/posts/` 目录可访问
3. 确认 Hexo 已安装：`hexo version`

## Usage

```
/sync-siyuan <文档标题>
```

参数：`$ARGUMENTS` — 思源文档标题

## Workflow

### 1. 搜索思源文档
使用 `mcp__siyuan-mcp__unified_search` 按文件名搜索 "$ARGUMENTS"，类型限定 `["d"]`。
- 无结果 → 告知用户未找到，结束
- 多个结果 → 列出让用户选择

### 2. 读取文档内容
使用 `mcp__siyuan-mcp__get_document_content` 读取选中文档的完整 Markdown。

### 3. 检查博客是否已有该文章
在 `source/posts/` 下查找是否已存在同名或相关 .md 文件。

### 4. 处理内容
- 去掉思源导出的一级标题（Hexo 用 frontmatter 的 title）
- 去掉思源 frontmatter（如果有）
- 清理零宽字符（`\u200b`、`\u200d` 等）
- 图片路径：`assets/` → `post_imgs/`

### 5. 生成/更新博客文章

新文章 — 生成 frontmatter：
```yaml
---
title: <文档标题>
cover:
categories:
tags:
date: <当前时间 YYYY-MM-DD HH:mm:ss>
lastmod: <思源文档的 lastmod>
---
```
写入 `source/posts/<文档标题>.md`，提醒用户补充 cover、categories、tags。

更新已有文章：
- 保留原 frontmatter（title、cover、categories、tags、abbrlink、date）
- 只更新 lastmod
- 替换正文内容

### 6. 部署
询问用户是否立即部署，如果是：
```bash
hexo clean && hexo g && hexo d
```

### 7. 完成
简要告知同步结果（新建/更新，文件路径）。
