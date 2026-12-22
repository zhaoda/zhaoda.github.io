---
title: '同一天，两种前沿：Claude 5.6 人人可用，GPT-Ada 只给受邀者'
date: 2026-12-22 08:38:30 +0800
tags: [AI, Agent, Claude, OpenAI]
description: 12 月 21 日 Anthropic 公开 Claude Opus 5.6 与 Sonnet 5.6，同价、免费版也升级；OpenAI 同日推出邀请制 Voyager，首个模型 GPT-Ada 不公开售卖。前沿模型第一次在同一天走出两条完全相反的路。
---

12 月 21 日，前沿模型圈发生了件很有意思的事：Anthropic 和 OpenAI 同一天交卷，答案却完全相反。

Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6：价格不变，Sonnet 直接成为免费版默认模型，付费用户假期用量上限最高翻倍。OpenAI 则推出 Voyager 计划，首个模型 GPT-Ada 只给受邀的企业和研究机构，不进 ChatGPT，没有公开价格，登记意向也不保证能用上。

一边把前沿往下放，一边把前沿往上收。这不是发布节奏的巧合，这是两种产品哲学的正面相撞。

<!--more-->

## Anthropic 这边：同价升级，但缰绳收紧

先看公开的这一边。Opus 5.6 是每百万 token 输入 4 美元、输出 20 美元，Sonnet 5.6 是 2 美元和 10 美元，都和 5.5 代同价。两个模型都是 100 万 token 上下文、12.8 万最大输出，知识截止到 2026 年 10 月。Sonnet 5.6 成了 claude.ai 免费版的默认模型，Anthropic 的说法是把「接近前沿的智能」带给所有账号；12 月 21 日到 1 月 3 日，符合条件的付费计划用量上限最高提高到 2 倍。

跑分上，按 Anthropic 自己的表，Opus 5.6 在 FrontierCode 2.0 拿到 57.6%（Opus 5.5 是 47.3%），Terminal-Bench 4.1 拿到 73.0%。路透的报道还提到，Anthropic 称半价的 Sonnet 5.6 在编程上已经超过 OpenAI 的 GPT-6.3 Astra。当然，这是厂商自报的数字，AutomationBench 这类业务流测试上 Gemini 4 Neon 仍然领先，Opus 5.6 也不是每一项都赢——榜单看看就好，别当圣经。

真正值得盯的是另一面：这次升级捆绑了 Anthropic 迄今对公开模型最严的防护。生物、网络安全、密码分析等高风险请求会被分类器转交给更旧的 Claude 模型处理并通知用户；Opus 5.6 还多了一条——大模型预训练研究（预训练数据、分词器、架构、优化器、扩展规律）会被转回 Opus 5.5。Anthropic 承认，Opus 5.6 在没有防护时跨过了它自己定义的 CB-2 化学生物武器阈值，发布还因此推迟过，等生物防护达到更高标准才放行。路透也写了，初期一些无害请求可能被误拦，公司打算随时间放松。

翻译成大白话：模型更强了，但你能拿它干什么，厂商管得更细了。公开可用和可用范围，是两件事。

## OpenAI 这边：前沿先不卖，先选人

Voyager 是另一种逻辑。它不是产品，是一个准入计划：被选中的公司和研究机构能提前用上未公开的模型和能力，首个就是以 Ada Lovelace 命名的 GPT-Ada，通过 Codex、API 和合作伙伴平台提供。早期伙伴包括 AMD、Shopify、Higgsfield、Epic Games 和 Diode Computers，方向覆盖芯片设计、机器人、游戏、软件工程。

OpenAI 给的展示案例确实夸张：Codex 团队一名工程师定好架构、选好测试、要求只用安全 Rust 且零外部依赖，然后约 70 个 GPT-Ada Agent 并行干了两天，累计超过 3000 Agent 小时，写出超过 37.5 万行代码和测试，工程师本人只写了 2130 个词、88 条消息。成品是一个 JavaScript 引擎 jillclimb，仓库和一致性测试结果都是公开可查的，所选测试集通过率超过 98%。

但注意：这个案例证明的是「受邀者 + 大规模并行 Agent」能干什么，不证明你我什么时候能用上、多少钱。没有价格，没有公开时间表，申请表上明说登记不保证获得资格。

## 我的判断：以后要分清「发布」和「能用」

过去两年我们习惯了一个等式：模型发布 = 开发者能调 API。12 月 21 日之后，这个等式至少在前沿层失效了。现在有三种状态：公开可用（Claude 5.6）、公开但部分能力被转交旧模型（还是 Claude 5.6 的高风险领域）、以及只存在于受邀名单里（GPT-Ada）。做技术选型时，这三者的确定性完全不同。

对普通团队，我的建议很实际：

第一，生产系统只押公开可用的模型。邀请制模型再强，也没法写进你的排期和预算——没有价格、没有 SLA、没有退出路径，它只能当情报看，不能当依赖用。

第二，升级 Claude 5.6 前先测自己的真实任务。Sonnet 5.6 在 Claude Code 默认档位会把更多工具拉进上下文，Anthropic 自己说单任务成本大约高 10%。同价不等于同账单，effort 档位才是预算杠杆。

第三，留意「转交旧模型」这类静默降级。如果你的业务沾边安全研究、密码学或模型训练，请求被分类器转走时输出质量会变，日志里要能发现，别等用户投诉才知道模型换了人。

还有一层更长期的：当两家头部厂商一个用「普惠 + 防护」、一个用「邀请 + 伙伴」来分配前沿能力时，竞争的就不再只是模型强弱，而是谁的分配方式更适合你的组织。免费版默认 Sonnet 5.6 意味着初级开发者的基线一夜抬高；Voyager 则意味着大企业可能提前一个世代练兵。夹在中间的团队，最该做的是把自己的评测集和 Agent 脚手架打磨好——模型会换，准入规则会变，能快速验证新模型值不值得用的能力，才是自己的。

同一天，两种前沿。你选哪边不重要，重要的是别再把「发布了」听成「我能用了」。

## 来源

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6（Anthropic，2026-12-21）](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Anthropic launches Claude 5.6 models with tighter safeguards（Reuters，2026-12-21）](https://www.reuters.com/technology/anthropic-launches-claude-56-models-with-tighter-safeguards-2026-12-21/)
- [Claude Opus 5.6 and Sonnet 5.6: Benchmarks, Safeguards and the CB-2 Line（2026-12-21）](https://pjfp.com/claude-opus-5-6-sonnet-5-6-anthropic-release/)
- [OpenAI Voyager and GPT-Ada: What Partners Get First（explainx.ai，2026-12-21）](https://explainx.ai/blog/openai-voyager-gpt-ada-early-access-program-chip-design-december-2026)
- [OpenAI launches Voyager with GPT-Ada for select partners（sysnote，2026-12-21）](https://sysnote.net/news/openai-launches-voyager-with-gpt-ada-for-select-partners-openai-jillclimb-the-js)
- [OpenAI's Voyager Opens GPT-Ada to Select Firms（SiliconPost，2026-12-21）](https://siliconpost.tech/articles/openai-voyager-gpt-ada-select-partners/)
