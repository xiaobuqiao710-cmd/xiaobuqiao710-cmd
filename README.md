# 法律 × AI

> 从证券与 IPO 实务里的检索、写作和引注复核出发，开发可追溯、可复核的 AI 工作流。

**[→ 个人主页](https://xiaobuqiao710-cmd.github.io/buyi/)** ｜ 完整简历与联系方式见主页

---

## 最近更新

- **2026-12** · [ResumeSelf](https://github.com/xiaobuqiao710-cmd/resumeself) 更新了行动中心、投递进度和求职助手，可[用示例数据体验](https://resumeself.vercel.app/?demo=1#/workspace)。
- **2026-12** · 把法律检索实验整理成 [legal-agent 复核 Skill](https://github.com/xiaobuqiao710-cmd/legal-agent)，写下[我为什么看好 Superagent](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/superagent.md)。
- **2026-12** · [buyi](https://github.com/xiaobuqiao710-cmd/buyi) 更新为《从 B-612 出发》，加入四段可互动的原著场景。

---

## 我在做什么

做检索、写法律意见时，我特别在意两件事。委托人问的问题，有没有一项没答？写进结论的话，原文到底能不能支持？

## 项目与手记

### [legal-agent · 法律复核 Skill](https://github.com/xiaobuqiao710-cmd/legal-agent)

我试着在法律初稿里删掉一节，原来的质检要求重写。保留章节和引注，只把结论改成相反的意思，它却放行了。

现在我把这套方法做成了一个 Skill。它从争点清单查到草稿，再从成稿回到原始依据。脚本标出两稿的差异，复核时还得问一句，如果两版都写错了呢？

[看同稿对照](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/tree/main/experiments) · [看一份复核示范](https://github.com/xiaobuqiao710-cmd/legal-agent/blob/main/skills/legal-agent/references/review.md)

### [Superagent · 为什么我停掉了一个插件，却更看好这个方向](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/superagent.md)

连续两周的任务用了同一个标题，第二周的目录里读到了第一周的报告。这次经历让我更关心，交出去几天的事，助手能否认出哪份材料已经过期，又能否在需要我判断的时候停下来。

[多智能体协作](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration) · [现成工具的对照](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/assessment.md) · [DSH Go、Orca 与 DS Bot](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/multi-agent-collaboration.md)

### [Personal Agent 手记 · dot、Muse 与 Grok Bot](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/personal-agent.md)

用过 dot 以后，我越来越看好能替人持续跟进一件事的个人助手。dot 的进度回看、Muse 的长期计划、Grok Bot 的群内分工，都让我想到同一个问题。事情交出去几天，中途又改了安排，我还得花多少时间盯进度、传话和纠错？手记里用一场读书会把这个问题拆成了三轮练习。

### 🎓 [ResumeSelf](https://github.com/xiaobuqiao710-cmd/resumeself) — 求职工作台

把招聘公告放进行动中心，保留不同来源的截止日期，核实后再加入岗位库。今日总览汇集近期截止和跟进事项，投递记录按类别查看，日历集中展示笔试、面试和 Offer 安排。

早期版本里，投递之后，岗位卡仍可能提醒申请。我把状态联动集中到同一套对账逻辑里。现在通过本地邮件桥识别的通知，也可以逐条核对岗位、日期和阶段后再更新进度。

求职助手可接入 DeepSeek 或 OpenAI，支持查证公告、准备面试和续接中断的任务。可以按对话选择工具权限，查看历史上下文用量估算。

[打开工作台](https://resumeself.vercel.app/) · [预览今日总览](https://resumeself.vercel.app/?demo=1#/dashboard)

`Vite 5` · `React 18` · `TypeScript` · `Supabase (Auth + RLS)` · `PWA` · `MIT`

### 🎨 [buyi](https://github.com/xiaobuqiao710-cmd/buyi) — 《从 B-612 出发》3D 作品集

用 Three.js 把《小王子》的四段故事做成交互场景。在 B-612 移动椅子重看日落，到点灯人的星球点灯，在麦田等待狐狸，最后转动滑轮从沙漠水井提起水桶。

场景由代码建模，支持拖动环顾、滚轮或方向键切换场景和移动端滑动。作品集保留项目、法律实践、教育与荣誉、联系四个阅读入口。

[开启旅程](https://xiaobuqiao710-cmd.github.io/buyi/) · [查看项目](https://xiaobuqiao710-cmd.github.io/buyi/#work)

`Three.js` · `WebGL` · `Vite` · `GitHub Pages` · `MIT`

---

## 技术栈

**法律** 证券法与金融监管 · IPO 与非诉尽职调查 · 法律检索与案例研究 · 法律意见书与尽调报告撰写

**工程** Node.js · React + TypeScript · Supabase（Auth / RLS / Postgres）· Python 自动化 · Web 抓取与定时任务

**工具** DSH · Claude Code · Codex · Qoder · Obsidian

---

## 联系方式

完整简历与邮箱见 [个人主页](https://xiaobuqiao710-cmd.github.io/buyi/)。

> 如果你在做法律科技或合规智能化，欢迎直接写信。

---

<sub>`daily_stock_analysis` 是用于研究行情数据源的上游项目 fork。</sub>
