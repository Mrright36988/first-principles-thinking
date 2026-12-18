# 第一性原理思维 · First Principles Thinking

[English](README.md) · **简体中文**

[![查看 SKILL.md](https://img.shields.io/badge/Agent_Skills-SKILL.md-0F766E?style=flat-square)](skills/first-principles-thinking/SKILL.md)
[![用 npx skills 安装](https://img.shields.io/badge/Install-npx_skills-2563EB?style=flat-square)](#安装)
[![欢迎贡献](https://img.shields.io/badge/Contributions-welcome-6D28D9?style=flat-square)](CONTRIBUTING.md#简体中文)

**就算把这个方案做到极致，能解决你真正的问题吗？**

这是一个帮你做重要取舍的 [Agent Skill](https://agentskills.io/specification)。把你正犹豫的事告诉 AI 助手，它会找出方案能改变的部分，和更简单的办法做比较，再说清楚什么证据会让它改变建议。

## 安装

在项目目录运行 [Skills CLI](https://github.com/vercel-labs/skills)：

```sh
npx skills add Mrright36988/first-principles-thinking
```

也可以把 [技能文件夹](skills/first-principles-thinking) 整个复制到客户端的技能目录。例如在 Claude Code 项目中，文件路径应为 `.claude/skills/first-principles-thinking/SKILL.md`。

技能只有一份 Markdown，不需要额外的脚本或 API 密钥。安装一次即可用中文或英文提问。查看[中文原文](skills/first-principles-thinking/SKILL.md)或[英文译文](docs/skill.en.md)。

## 试一试：只改一个条件

> 用第一性原理帮我判断：要不要花两个周末做个自动写周报的 AI？现在每周花 10 小时，想降到不超过 4 小时，准确性不能降。写稿只占 2 小时，其他工作不受这个工具影响。

| 写稿占用的时间 | 目标能达到吗？ | 下一步 |
| --- | --- | --- |
| **10 小时里占 2 小时** | 就算写稿完全不用人，仍要 8 小时。 | 先别做。查清另外 8 小时花在哪。 |
| **10 小时里占 8 小时** | 其他工作占 2 小时，写稿、核对和返工加起来还有 2 小时。 | 拿过去几周的材料试用现成工具，记录总工时，对比错漏。 |

如果现成工具能稳定把总工时降到 4 小时，自建能降到 3 小时，那么自建每周只能**多省 1 小时**。算回本要用这 1 小时，别把现成工具已经省下的 6 小时再算一遍。

## 再看两个例子

### 为什么省 15 分钟，可能早交付一周？

表格必须在**每周四 17:00 前**送达，错过就得等下周。把其中一步缩短 15 分钟，值得做吗？

| 送达时间 | 第一周 | 第二周 | 第三周 | 第四周 | 按时送达 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 实际记录 | 16:56 | 17:05 | 17:14 | 17:21 | 1/4 |
| 假如每次都早到 15 分钟 | 16:41 | **16:50** | **16:59** | 17:06 | 3/4 |

两份表能各少等一周。关键在于：操作快了，表也能早到吗？第三周只要在交接时多等一分钟，就又错过了。先看交接记录，再用同一批表对照新旧流程的送达时间和填错率。

### 没有数字，怎么验证假设？

> 朋友说没有独立网站，陌生人就不会付费参加我的读书会。要先建站吗？

先用现成平台挂一场真实活动，写清书目、时间、价格和退订规则。**一位陌生人付费，就能推翻“必须先有独立网站”。没人买，却不能证明缺的是网站。** 问问犹豫的人：“你当时是在哪一步决定不报名的？”

## 想自己练习？

> 陪我想清楚该不该再招一个人。先别给答案，每次只问一个问题，让我自己做判断。

默认会直接给简短建议。像上面这样提问，助手就会每次问一句，等你作答。遇到决策卡住、问题反复出现，或没人说得清缘由的惯例时，值得这样拆一次。日常小事通常沿用有效的办法更省力。

## 参与贡献

遇到助手忽略了重要限制，或关键条件变了、建议却没变？欢迎[提交案例](https://github.com/Mrright36988/first-principles-thinking/issues/new?template=decision-case.md)或查看[贡献指南](CONTRIBUTING.md#简体中文)，中英文均可。

以上为示例。灵感来自 [BookNote 的第一性原理图文](https://x.com/BookNoteApp/status/2132830542512943392)。
