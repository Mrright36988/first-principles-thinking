# First Principles Thinking

**English** · [简体中文](README.zh-CN.md)

[![Agent Skills: SKILL.md](https://img.shields.io/badge/Agent_Skills-SKILL.md-0F766E?style=flat-square)](skills/first-principles-thinking/SKILL.md)
[![Install with npx skills](https://img.shields.io/badge/Install-npx_skills-2563EB?style=flat-square)](#install)
[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-6D28D9?style=flat-square)](CONTRIBUTING.md)

**If your plan worked perfectly, would it solve the problem?**

An [Agent Skill](https://agentskills.io/specification) for decisions that are expensive to get wrong. Tell your AI assistant what you're considering. It checks what the plan can actually change, compares it with a simpler option, and tells you what evidence would change the recommendation.

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills) in your project directory:

```sh
npx skills add Mrright36988/first-principles-thinking
```

For a manual install, copy the [skill folder](skills/first-principles-thinking) into your client's skills directory. For example, in a Claude Code project the file should be at `.claude/skills/first-principles-thinking/SKILL.md`.

It's one Markdown file, with no scripts or extra API keys. The same installation works for English and Chinese. Read the instructions in [English](docs/skill.en.md) or [Chinese](skills/first-principles-thinking/SKILL.md).

## Try it: change one fact

> Use first principles to decide whether I should spend two weekends building an AI writer. Our weekly report takes 10 hours. We need to get it down to 4 without losing accuracy. Drafting takes 2 hours. The tool can only speed up drafting.

| Time spent drafting | What follows from the numbers | Next step |
| --- | --- | --- |
| **2 of 10 hours** | Even instant drafting leaves 8 hours of work. | Skip the build. Find out where the other 8 hours go. |
| **8 of 10 hours** | The other work takes 2 hours. That leaves 2 hours for drafting, review and corrections. | Try an existing tool on past reports. Time the whole process and compare errors and omissions. |

If the existing tool reliably gets you to 4 hours and a custom one could get you to 3, building it would save **1 extra hour a week**. Use that hour to work out the payback period. The existing tool already saved the other six.

## Two more ways to use it

### When 15 minutes can save a week

Forms must arrive **before 17:00 on Thursday** or wait until next week. Is a 15-minute speedup worth pursuing?

| Arrival time | Week 1 | Week 2 | Week 3 | Week 4 | On time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Recorded | 16:56 | 17:05 | 17:14 | 17:21 | 1/4 |
| If each arrived 15 minutes earlier | 16:41 | **16:50** | **16:59** | 17:06 | 3/4 |

Two forms would have avoided a week's wait. But does finishing earlier mean the form arrives earlier? In week 3, one extra minute waiting for a handoff would erase the gain. Check the handoff timestamps before automating, then compare arrival times and error rates on the same forms.

### When you can't put a number on it

> A friend says strangers won't pay to join my reading group unless I have my own website. Should I build one first?

List one real session on an existing platform with a book, a date, a price and a refund policy. **One stranger buying a ticket disproves the claim. Zero sales don't prove it.** Ask someone who hesitated, “At what point did you decide not to sign up?”

## Want to work it out yourself?

> Help me decide whether to hire another person. Ask me one question at a time, and let me reach my own conclusion.

By default, the skill gives a short recommendation. Ask for guided practice and it pauses after each question. Use it for stuck decisions, recurring problems and inherited rules. Routine tasks rarely need the full exercise.

## Contribute

Have a case where the assistant missed a constraint or gave the same advice after a key fact changed? [Share a case](https://github.com/Mrright36988/first-principles-thinking/issues/new?template=decision-case.md) or read the [contribution guide](CONTRIBUTING.md). English and Chinese are both welcome.

Examples are illustrative. Inspired by [BookNote's illustrated guide to first principles thinking](https://x.com/BookNoteApp/status/2132830542512943392).
