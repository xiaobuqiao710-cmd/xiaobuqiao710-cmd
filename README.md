# 法律 × AI

> 从证券与 IPO 实务里的检索、写作和引注复核出发，开发可追溯、可复核的 AI 工作流。

**[→ 个人主页](https://xiaobuqiao710-cmd.github.io/buyi/)** ｜ 完整简历与联系方式见主页

---

## 最近更新

- **2026-12** · [ResumeSelf](https://github.com/xiaobuqiao710-cmd/resumeself) 更新了行动中心、投递进度和求职助手，可[用示例数据体验](https://resumeself.vercel.app/?demo=1#/workspace)。
- **2026-12** · 新增[多智能体协作手记](./notes/multi-agent-collaboration.md)，重点记录 DSH Go 蜂巢、Orca 和 DS Bot 的选用经验。
- **2026-12** · [buyi](https://github.com/xiaobuqiao710-cmd/buyi) 更新为《从 B-612 出发》，加入四段可互动的原著场景。
- **2026-10** · [马克一号](https://github.com/xiaobuqiao710-cmd/mark-one) 公开源码，把长任务交给独立执行会话，支持看板追踪进度。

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

### 🐝 [多智能体协作手记](./notes/multi-agent-collaboration.md) — 蜂巢、工作树与常驻 Bot

从本机开发出发，比较 DSH Go 蜂巢的跨设备协作、Orca 的 Git 工作树，以及 DS Bot 的常驻分工。用 `resumeself` 的状态联动和 `mark-one` 的工单设计举例，记录并行验证的收益，以及上下文、消息、环境和验收带来的开销。我的默认做法是**一个主执行者，按需加一个独立复核者**。

### ⚖️ [legal-agent](https://github.com/xiaobuqiao710-cmd/legal-agent) — 四智能体法律检索工作流

把「检索 → 分析 → 写作 → 质检」拆成四个职责单一的 Agent，用结构化消息协议串起来，
每一步产出在进入下一步之前都必须通过门禁校验；质检 Agent 拥有否决权，
它的否决会打回上一环节而不是直接透传给用户。

- **结构化消息协议**：每条检索材料都要附上定位信息和原文摘录，分析环节按材料 ID 引用
- **每步门禁**：分析引用不存在的材料 ID、文书漏写争点，都会在进入下一步前失败
- **对抗式审计层**（借鉴 [sanjiu-core](https://github.com/silvrblt/sanjiu-core) 三审九方）：承办与对抗异席位强制杜绝自审、对抗轮次硬计数熔断、审计必须给出可执行修订方案
- **引注核验器**：LLM 只做引用抽取，判断完全确定性；编造条号会被标出并列出该法已知条号，退出码 1 可接 CI
- **预设即流程**：agent 的 persona 把「先落地北大法宝检索、再按六阶段走」写死，技能路由（分析 / 引证核验）由预设强制触发，不依赖使用者记得叫它
- 52 项测试全绿：其中 9 项是专门「注入错误输入」验证门禁会拦人，另有 14 项断言的是其它拒绝路径（熔断、打回、席位违规）

`Node.js` · `多智能体编排` · `结构化消息协议` · `MIT`

### 🤖 [mark-one](https://github.com/xiaobuqiao710-cmd/mark-one) — 马克一号

运行在 DeepSeek Harness 上的智能体工单系统。常驻路由器把长任务拆成工单，每张工单交给独立会话执行。路由器和执行器通过工单目录共享计划、来源、报告和状态文件。

- **进度可查**：看板可查看工单状态和中间产物，也能给执行器追加指令。
- **执行可控**：Watchdog 巡检进度，工单并发和自动续推轮次都有上限。

`DeepSeek Harness` · `JavaScript` · `智能体编排`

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
