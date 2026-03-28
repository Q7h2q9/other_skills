---
name: create-skill
description: Guide for writing Claude Code skills — file structure, frontmatter, content template, and deployment. Use when the user asks to create, write, or scaffold a new skill.
---

# create-skill — Skill 编写指南

按此规范编写新的 Claude Code skill。

## Frontmatter

```yaml
---
name: skill-name        # 可选，小写+连字符，≤64字符
description: 一句话描述  # 必需，含触发关键词，≤1024字符
---
```

description 决定自动触发匹配，必须写清「做什么」+「何时用」。

## 文件结构

```
skills/<skill-name>/SKILL.md    # 标准格式，文件夹名 = 调用名
```

备选：`<skill-name>.md` 直接命名（无子文件夹）。

可选附加目录：`scripts/`（脚本）、`reference/`（参考资料）。

## 正文模板

```markdown
# skill-name — 标题

一句话功能概述。

## Pre-check
前置条件检查 + 未满足时的修复指引

## Usage
命令格式、常用选项

## Usage Examples
从简单到复杂的调用示例

## Output Structure
输出目录/文件结构（tree 格式）

## Workflow
推荐步骤流程

## Error Handling
| 症状 | 原因 | 修复 |
常见错误表格

## Integration with xxx
与其他 skill 的联动（可选）

## Notes
补充说明（可选）
```

非所有章节都必需，按实际需要取舍。

## 编写原则

1. 精简：只写 Claude 不知道的领域知识，不解释基础概念
2. Pre-check 必须有：检查依赖工具/数据是否就绪，未满足时给明确修复步骤（纯知识型 skill 可省略）
3. 用具体示例代替抽象描述
4. 错误处理用表格（症状 | 原因 | 修复）
5. 涉及外部工具时写绝对路径
6. 参数用 `$ARGUMENTS` 接收用户输入

## 三层加载机制

| 层级 | 内容 | 加载时机 |
|------|------|----------|
| L1 | name + description | 启动时始终加载 |
| L2 | SKILL.md 正文 | skill 被触发时 |
| L3 | scripts/ + reference/ | 按需读取 |

description 要精准（L1 匹配），SKILL.md 要精简（L2 省 token），详细资料放 reference/（L3 按需）。

## 部署流程

1. 编写好 skill 文件
2. 放到 `/home/user/q7h2q9/tools/skills/` 下对应目录：
   - `reverse-skills/skills/` — 逆向工程类（IDA、JADX、结构体还原、符号恢复等）
   - `other_skills/skills/` — 通用类
   - `2/` — 备用目录
3. 提交到对应 git 仓库，推送 GitHub
4. 通过 `npx skills add <repo>` 安装使用

不要在本地 settings 中直接添加 skill。

本地手动注册详见 [skill-registration.md](../../docx/skill-registration.md)。

## Usage Examples

创建一个分析日志的 skill：
```
/create-skill analyze-logs
```

Claude 会按照上述规范生成 `SKILL.md` 骨架，用户补充具体内容后按部署流程发布。
