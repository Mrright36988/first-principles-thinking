# Contributing · 贡献指南

[English](#english) · [简体中文](#简体中文)

## English

The most useful contribution is a decision the skill got wrong. You don't need to write code. [Share a case](https://github.com/Mrright36988/first-principles-thinking/issues/new?template=decision-case.md) in English or Chinese. Fictionalized details are welcome.

**A good test changes one fact.** For example, a team needs to cut reporting time from 10 hours to 4. Drafting takes 2 hours. Now try the same prompt with 8 hours of drafting. The first case rules out a writing-only fix. The second makes a trial worth considering, but doesn't justify building a custom tool yet.

For a pull request:

1. Explain what the old answer missed. Include the prompt, the changed fact and what should happen in each case. Remove identifying or confidential details.
2. Keep behavior changes in the [canonical SKILL.md](skills/first-principles-thinking/SKILL.md). Update its [English translation](docs/skill.en.md) when the instructions change. Keep the [English](README.md) and [Chinese](README.zh-CN.md) examples in sync.
3. Run both prompts in fresh chats. Compare the recommendations and the evidence behind them, not the exact wording. For documentation changes, verify the links and calculations instead.

## 简体中文

最有用的贡献，是告诉我们这个技能在哪个判断上出了错。不写代码也可以[提交案例](https://github.com/Mrright36988/first-principles-thinking/issues/new?template=decision-case.md)。中英文都行，人物和背景可以虚构。

**好案例只改一个条件。** 例如，团队想把写周报的总工时从 10 小时降到 4 小时。先说写稿占 2 小时，再把它改成 8 小时。前一种情况光靠写稿工具无法达标，后一种值得试用，但还不足以证明应该自建。

如果想提交 Pull Request：

1. 说清原回答漏了什么。附上提问、变动的条件，以及两种情况下分别期待看到什么。请隐去个人信息和业务机密。
2. 技能行为只在[中文原文 SKILL.md](skills/first-principles-thinking/SKILL.md) 中维护。修改指令时同步[英文译文](docs/skill.en.md)。首页示例也请保持[中文](README.zh-CN.md)和[英文](README.md)一致。
3. 在两个新对话中分别试问，对比建议和依据，不必逐字一致。仅修改文档时，核对链接和计算即可。
