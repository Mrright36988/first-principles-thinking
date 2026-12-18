# First Principles Thinking · 第一性原理思维

**为什么省 2 小时可能不够，省 15 分钟却能早交付一周？**

这个 [Agent Skill](skills/first-principles-thinking/SKILL.md) 帮你看清一个办法到底能改变什么。它会先找出你真正想要的结果，再检验关键假设，给出下一步和改变判断的条件。

*A decision skill for checking whether a plan can actually reach your goal, what it adds over a simpler alternative, and what evidence would change your mind.*

## 安装

在项目目录运行以下命令，按提示选择你使用的 AI 工具：

```sh
npx skills add Mrright36988/first-principles-thinking
```

也可以手动安装：把 [first-principles-thinking](skills/first-principles-thinking) 整个文件夹放进客户端的技能目录。例如在 Claude Code 项目中，文件路径应为 `.claude/skills/first-principles-thinking/SKILL.md`。技能本身只有一份 Markdown，无需额外的脚本或 API 密钥。

## 试一句

> 用第一性原理帮我判断：要不要花两个周末做个自动写周报的 AI？现在每周花 10 小时，想降到不超过 4 小时，准确性不能降。写稿只占 2 小时，其他工作不受这个工具影响。

**先别做。** 目标是每周省 6 小时。即使写稿完全不用人，仍要 8 小时。先拆开这 8 小时，看看能不能少做重复的收集和核对。如果其他环节完全不能动，光换写稿工具就达不到目标。

**只改一个条件：写稿占 8 小时呢？** 那就值得试。拿旧材料给现成工具重写，准备、写稿、核对和返工加起来不能超过 2 小时，错漏也不能增加。换几周材料复测，稳定达标就直接用。

这时如果自建能把总工时从 4 小时进一步降到 3 小时，自建的收益是每周多省 **1 小时**。算回本时，别把现成工具已经省下的 6 小时再算一遍。

## 反过来，15 分钟也可能值一周

假设每周四 17:00 前交表才能赶上当周批次。过去四次送达时间如下：

| | 第一次 | 第二次 | 第三次 | 第四次 | 赶上当周 |
|---|---|---|---|---|---|
| 实际送达 | 16:56 | 17:05 | 17:14 | 17:21 | 1/4 |
| 假设均提前 15 分钟送达 | 16:41 | **16:50** | **16:59** | 17:06 | 3/4 |

两份表能各少等一周。关键在于**操作快了，表也能早到吗？** 第三份只要在交接时多等一分钟，就又错过了。先看交接记录，再用同一批表对照新旧流程的送达时间和填错率。

## 没有数字也能用

> 朋友说没有独立网站，陌生人就不会付费参加我的读书会。要先建站吗？

先用现成平台挂一场真实活动，写清书目、时间、价格和退订规则。一位陌生人付费，就能推翻“必须先有独立网站”。反过来，没人买也不能证明缺的是网站。先问问犹豫的人：“你当时是在哪一步决定不报名的？”

## 想自己练习？

加一句“先别给答案，每次只问我一个问题”。你也可以用英文提问：

> Help me reason from first principles about whether to hire another person. Ask one question at a time and let me reach my own conclusion.

这套方法适合代价较大的选择、反复卡住的问题和没人说得清缘由的惯例。日常小事通常直接沿用有效的办法更省力。

以上为示例。灵感来自 [BookNote 的 First Principles Thinking 图文](https://x.com/BookNoteApp/status/2132830542512943392)。
