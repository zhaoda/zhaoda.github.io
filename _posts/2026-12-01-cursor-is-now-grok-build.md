---
title: Cursor 没了，Grok Build 来了：改名背后，SpaceX 在下一盘更大的棋
date: 2026-12-01 08:45:00 +0800
tags: [AI, Agent, Cursor, Grok]
description: Cursor 正式改名 Grok Build，不只是换个名字：Agent 窗口彻底重写、终端工具接管 Cursor 的 Agent 编排、第三方模型照常用。SpaceX 收购 Cursor 四个月后，AI 编程工具的竞争从“谁的模型强”变成了“谁的 Agent 体系完整”。
---

11 月 30 日，SpaceXSI 发了一篇只有 3 分钟阅读时间的博客，标题很直白：《Cursor is now Grok Build》。Cursor 这个名字，从今天起正式退役。

我看到消息的第一反应是：改名而已，至于吗？但把博客和 Engadget 的报道放在一起读完，我的判断变了——这不是一次品牌换皮，而是一次产品线的彻底重组。Cursor 不再是一个独立的编辑器品牌，它变成了 Grok 体系里负责“写代码”的那一块拼图。

<!--more-->

## 先说结论：对现有用户，短期什么都没变

官方博客里最重要的一句话其实是这句：

> 核心应用体验不变：IDE、你的 Agent 会话、第三方模型，都和以前一样工作。

也就是说，你的 Cursor 桌面应用、里面的 Agent 会话、习惯用的 Claude、Gemini 这些第三方模型，改名之后照常用。命令行和 API 自动化里调用的 `agent` 也保持兼容，不用改脚本。

真正需要你动手改的只有一个地方：如果你在 Slack、GitHub、Linear、Jira 里用 `@Cursor` 召唤 Agent，从 12 月 7 日起要改成 `@Build`。就这一处，记下来就行。

## 真正变了的，是 Agent 窗口被彻底重写了

这次发布里技术含量最高的部分，是 Agents Window 的重写。

Cursor 时代的 Agent 管理界面是架在 VS Code 内部机制之上的，Agent 一多就卡：切换一个长对话要等好几秒。SpaceXSI 这次把它从 VS Code 的内部机制里彻底剥离出来，从头设计，专门用来管理几十个甚至几百个并行 Agent。

官方给的数字是“3 倍响应速度”，切换长对话“几乎是即时的”。他们在 X 上的说法更激进：3 到 10 倍更快、内存占用更低。实现方式是把重活挪到独立的 worker 线程里，渲染器只负责响应你的操作。

有意思的是，这次重写本身就是用 Grok Build Projects 完成的：一个小团队的工程师、产品经理和设计师在同一个团队项目里，用共享上下文和多 Agent 协同，几周就做完了原本预计几个月的工作。官方拿自己的产品给自己干活，算是吃自己的狗粮，而且吃出了可验证的结果。

网页版 Grok Build 也跑在同一套新底座上，所以云端 Agent 和 Projects 在浏览器里和桌面端一样好用。

## 终端工具才是这次改名的另一半

很多人只注意到了桌面应用改名，但 Grok Build TUI（终端产品）才是这次整合的另一半。

简单说分工是这样的：Grok Build TUI 保留了原来 Grok 终端工具的界面，但底下换成了 Cursor 的 Agent 编排（agent harness）。从 Cursor CLI 迁移过来的用户，这次多了几样东西：

- **第三方模型支持**：Anthropic、Google 的模型和开源模型都能直接在终端里用；
- **Code mode 和 workflows**：大任务自动拆解，几百个 Agent 并行跑，验完收、汇总成一份报告；
- **动态记忆**：Agent 会从你的会话里学习，带着上一次的知识开局；
- **Agent 间消息**：一个会话里的子 Agent 可以直接对话、互相解堵，你可以在任何层级插手 steering；
- **远程控制**：笔记本上开的会话，手机 App 上能继续指挥，命令、改文件、跑测试都在你的机器上执行。

另外它和别的编码 CLI 互通：`/import-claude` 一步导入 Claude Code 的设置（权限、环境变量、MCP 服务器、hooks），`/resume-claude`、`/resume-codex` 能接上你之前在 Claude Code 或 Codex 里的会话。

我的看法是：终端这条线，SpaceXSI 明显是冲着 Claude Code 和 Codex 的用户来的。界面可以不一样，但你的设置、会话、习惯必须能一键搬家——降低迁移成本，才是抢用户的正经打法。

## 品牌拼图：Grok 一家五口

这次改名把 SpaceXSI 的产品线彻底理清楚了：

- **Grok**：通用聊天助手
- **Grok Build**：写代码的应用，面向开发者和企业团队
- **Grok Bot**：通用知识工作的 AI 队友
- **Grok API**：语音、图像等产品接口
- **Grok Origin**：Agent 优先的代码仓库

这张拼图里，Cursor 负责的是“写代码”这一格。8 月份 SpaceX 完成对 Cursor 的收购之后，两个团队的产品和 ML 团队已经合到一起，这次只是把名字也合到一起。

还有一个值得注意的尾巴：官方说 2027 年计划新增 10 GW 的算力容量，并发射第一颗 Starmind 卫星，把“太空算力”变成现实。话放得很大，能不能兑现另说，但至少说明 SpaceX 打算把算力这张牌和 Grok Build 绑在一起打。

## 悬而未决的一件事：OpenAI 的模型还能用多久

有一件事官方博客没提，但 Engadget 的报道点出来了：OpenAI 原计划在 11 月 12 日切断 Cursor 的模型访问，当天又宣布临时延长，但没说延长到什么时候。

这意味着 Grok Build 里 OpenAI 模型的未来还是个问号。好在官方这次反复强调“模型选择”：终端支持 Anthropic、Google 和开源模型，桌面端第三方模型照常用。Michael Truell（SpaceXSI AI 软件高级副总裁、Cursor 联合创始人）在视频里也说，公司要“继续加倍投入模型选择”。

我的判断是：这件事短期内不用慌，但长期看，Grok Build 的模型策略正在从“什么都能接”转向“以自家 Grok 和友商模型为主”。如果你是重度依赖 GPT 系列模型写代码的用户，这段时间值得留个心眼，看看 12 月之后 OpenAI 那边的说法。

## 对我们写代码的人，意味着什么

我把这次改名拆成三条实战启示：

**第一，Agent 工具的竞争焦点变了。** 以前比的是谁的模型强、补全准不准；现在比的是谁能同时管好几十上百个 Agent、谁的上下文和记忆能跨会话、谁的终端和桌面能无缝衔接。Grok Build 这次重写 Agent 窗口、给 TUI 加记忆和多 Agent 协同，都是冲着这个方向去的。

**第二，多 Agent 并行正在从噱头变成默认配置。** 无论是 Grok Build 的 Projects 多人协作，还是 TUI 里“几百个 Agent 并行、验完汇总成报告”，说的都是同一件事：单 Agent 帮你写一段代码已经不够看了，编排一群 Agent 干一个大活才是下半场。

**第三，品牌整合之后，选工具要看体系不看单品。** Cursor、Claude Code、Codex、Grok Build，接下来拼的不再是某一个功能点，而是整个 Agent 体系：编辑器、终端、云端、记忆、模型选择、团队协作。选边站队之前，先看清每家体系的完整度，再决定把自己的工作流押在哪一边。

Cursor 这个名字用了几年，积累了不少口碑，说没就没了，多少有点可惜。但从 SpaceXSI 的角度看，逻辑很清楚：收购花了钱，品牌就得统一；Agent 编排是 Cursor 最值钱的资产，那就把它铺到桌面、终端、网页、云端每一处去。名字可以换，真正要保住的是那套 Agent harness。

至于我们用户，短期照常用、长期看体系——改个名字而已，活还得自己干。

## 来源

- SpaceXSI 官方博客：[Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build?ref=testingcatalog.com)（2026-11-30）
- Engadget：[Cursor Has Been Officially Grok-Ified](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/)（2026-11-30）
