# 法律 × AI

> 从证券与 IPO 实务里的检索、写作和引注复核出发，开发可追溯、可复核的 AI 工作流。

**[→ 个人主页](https://xiaobuqiao710-cmd.github.io/buyi/)** ｜ 完整简历与联系方式见主页

---

## 最近更新

- **2026-12** · [ResumeSelf](https://github.com/xiaobuqiao710-cmd/resumeself) 更新了行动中心、投递进度和求职助手，可[用示例数据体验](https://resumeself.vercel.app/?demo=1#/workspace)。
- **2026-12** · 把马克一号、法律检索工作流和使用手记整理进[多智能体协作](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration)，写了[两组离线实验](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/tree/main/experiments)和 [Personal Agent 使用笔记](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/personal-agent.md)。
- **2026-12** · [buyi](https://github.com/xiaobuqiao710-cmd/buyi) 更新为《从 B-612 出发》，加入四段可互动的原著场景。

---

## 我在做什么

一句话：**把法律工作里"没人复核"的环节，做成机器能复核的环节。**

律所实习里最高频的三件事是检索、写法律意见、核对引用。它们的痛点是同一个：
单次产出没人交叉复核，而人工复核的成本又高到实务中常常省掉。
更麻烦的是，法律 AI 最不可接受的失败模式恰好发生在没人核对的地方 ——
**编造法条**与**漏掉核心争点**。

法律检索工作流把材料来源、争点覆盖和引注核验写进流程，让每一步产出都能追溯和校验。

---

## 项目

### [多智能体协作](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration)

**多一个 Agent，能发现哪一个原本会漏掉的错误？**

在离线模拟中，我给 [Mark One](https://github.com/xiaobuqiao710-cmd/mark-one) 一张没有报告文件的工单，执行者回报完成后，看板照样显示 `ready`。我又删掉 [legal-agent](https://github.com/xiaobuqiao710-cmd/legal-agent) 法律初稿中的一节，质检要求重写。换成保留全部引用、把第一节结论写反，它却放行了。

我更愿意把接下来的时间花在交付验收和法律复核上。两个项目的代码版本、复现脚本和手记都放在总仓库里。

[复现实验](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/tree/main/experiments) · [和现成工具的对照](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/assessment.md) · [DSH Go、Orca 与 DS Bot](https://github.com/xiaobuqiao710-cmd/multi-agent-collaboration/blob/main/notes/multi-agent-collaboration.md)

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
