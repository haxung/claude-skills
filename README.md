# Claude Skills

个人 Claude Code 技能库，存放可复用的自定义技能。

## 技能列表

| 技能 | 说明 |
|------|------|
| [resume-planner](.claude/skills/resume-planner.md) | 通过对话式交互规划、完善并生成专业简历 |

## 项目结构

```
.claude/
  skills/              # 技能定义文件
    resume-planner.md
  settings.local.json  # 本地配置（不入库）
resume-planner-workspace/  # eval 运行工作目录（不入库）
```

## 使用方式

将本仓库克隆到本地后，Claude Code 会自动识别 `.claude/skills/` 目录下的技能文件。在对话中提及相关关键词即可触发对应技能。

## 添加新技能

在 `.claude/skills/` 目录下创建 `.md` 文件，格式参考：

```markdown
---
name: skill-name
description: 技能的一句话描述
user_invocable: true
---

# 技能标题

技能的详细指令...
```
