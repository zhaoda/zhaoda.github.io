---
title: 'Google 开源 SpannerCG：编程 Agent 少花 50% token，但账单藏在数据库里'
date: 2026-12-21 08:38:10 +0800
tags: [AI, Agent, 编程工具]
description: Google 开源代码图工具 SpannerCG，称编程 Agent 最高少用 50% token、少 65% 工具调用；但团队版要跑在按月计费的 Spanner Enterprise 上，省不省钱得先算总账。
---

Google 12 月 19 日在 Cloud 博客发布了 SpannerCG（Spanner code graph），一个开源的代码图索引器加 MCP 工具。它的卖点很直白：让 Claude Code、Google Antigravity、OpenAI Codex 这类编程 Agent 别再靠 grep、find 和整文件读取在仓库里摸路，而是先查一张预先建好的代码图。Google 给出的内部 A/B 测试结果是：最高少用 50% 的 token，工具调用最高少 65%。

我看完的第一反应是：方向对，数字要打折，账单要细算。这三件事，恰好是这篇文章要讲的。

<!--more-->

## 先说对的部分：Agent 的钱，大半花在找路上

Google 在发布文里给了一个很扎心的数字：在大型生产代码库里，编程 Agent 往往把 40% 到 60% 的对话轮次和 token 预算，花在「找代码」这件事上，还没开始写一行有用的代码。

更麻烦的是复利效应。Agent 在探索阶段读进来的几万 token 原始文件，不是一次性消费——会话是多轮的，这些内容会在后续每一轮被重新发送、按缓存 token 重新计费。Google 举的例子是 5 万 token：一旦早期探索把它塞进上下文，整个任务期间你都在为它付钱。上下文被无关文件灌满，还有第二个副作用：模型推理被稀释，改动的影响范围（调用链、受影响的测试）反而看不清，盲改的概率上升。

这不是 Google 一家的问题。只要 Agent 的工作方式是「现场探索」，探索成本就会随仓库规模和会话长度一起涨。代码图这个思路，本质是把探索从「每个 Agent、每个会话重复做」变成「平台团队在 CI 里做一次，全队共享」。

## SpannerCG 具体怎么做

机制不复杂。SpannerCG 索引仓库的语法结构、符号定义、调用路径和跨仓库依赖，在 Spanner 里建一张可查询的图。Agent 通过 MCP 连上来，拿到的主要是两个工具：一个用来提问和探索（返回相关源码、调用链和依赖关系），一个用来列仓库。改代码之前先查影响范围，跨微服务查关系时也不用把每个仓库都 checkout 到本地。

部署分两半。平台团队在 CI/CD 里装开源 CLI（`npm install -g @google-cloud/spannercg`），建索引，PR 合并后跑 `spannercg sync` 增量同步；还可以喂 SCIP 文件，拿到编译器验证过的引用关系，而不是靠名字猜。开发者这边给自己的 Agent 装插件，或者用 CLI 的 connect 命令接其他 MCP 兼容工具。源码本身留在你的环境里，解析在本地或 CI 里做，进 Spanner 的只是结构化的图元数据，受你现有的安全策略、加密密钥和区域驻留配置管辖。这一条对企业是实打实的加分。

许可证是 MIT，仓库在 GitHub 的 cloudspannerecosystem/spannercg，CLI 要求 Node.js 22.16 或更高。个人开发者可以先用 SpannerOmni Developer edition 在本地试，Google 的说法是 90 天。

## 数字要打折：50% 是上限，不是平均

这里必须泼冷水。50% 和 65% 都是 Google 内部 A/B 测试的「最高」值，测的是大型多文件开源仓库。Google 自己也写了：节省幅度随代码库结构、语言、模型推理强度和 Agent 框架的输出限制而变化。测了多少个仓库、用的什么模型、什么框架、中位数是多少——发布文里都没说。仓库里有评测代码，但没有公开的基准结果页。

所以我的读法是：把 50% 当作「在最适合的仓库上可能摸到的天花板」，不要拿它做预算。真正该测的是你自己的仓库、你自己的任务集，固定一组任务，开图和不开图各跑一遍，比 token、工具调用和成功率。这也是我对所有厂商自报数字的统一态度：方向可信，幅度自测。

## 账单藏在哪：开源的是客户端，收费的是图

这是整件事最值得算的一笔账。SpannerCG 的代码 MIT 开源，但团队共享的那张图要跑在 Spanner Enterprise 实例上。仓库 README 写的推荐形态是 1 到 3 个节点自动扩缩。海外媒体按 us-central1 的 Spanner 定价算过：1 个节点大约每月 897.90 美元，扩到 3 个节点就是每月约 2693.70 美元，而且实例存在期间按时计费，Agent 闲着也照收。

这不意味着不划算，而是意味着划算与否取决于分母。几百个开发者、上千个 Agent 共用一张图，探索 token 的节省被乘上几百倍，月付几百上千美元的数据库很容易回本。反过来，一个小团队、单个仓库，token 账单本身没多大，再养一个常驻的 Enterprise 实例，很可能省下的 token 还不够付数据库。

还有一个细节值得知道：SpannerCG 是基于 Colby Mchenry 的开源项目 CodeGraph 派生的，LICENSE 里保留了双方的版权声明。CodeGraph 本身是 MIT 许可、纯本地运行、图存在本地 SQLite 里。Google 的发布文没有提 CodeGraph，README 末尾的许可证部分写了。换句话说，「代码图」这个能力本身有免费的本地实现，SpannerCG 卖的是团队共享、跨仓库和企业治理那一层。个人或小团队想先验证代码图对自己有没有用，完全可以先从本地工具测起，不必一上来就开云实例。

另外两个实操提醒。一是图的时效性：图反映的是上次同步的提交，你本地未提交的改动它看不见，同步频率跟不上，Agent 查到的就是旧地图。二是本地试用的细则：SpannerOmni Developer edition 的免费与过期条件和 vCPU 规格挂钩，拿它做长期生产用途之前，先把许可条款看清楚，别把试用当生产。

## 我的结论

SpannerCG 指向的问题是真的，而且会越来越贵：Agent 越能干、会话越长、仓库越大，「找路」的成本占比就越刺眼。把代码结构预先索引成图、让 Agent 查图而不是翻文件，我认为这是编程 Agent 基础设施的必然方向，区别只在于是本地索引、团队共享索引，还是云厂商托管索引。

但选型顺序别反。先量你自己的探索成本占比——如果 Agent 的 token 大半花在写代码和跑测试上，代码图帮不了你多少；如果找代码确实占了四五成，先用本地工具或 90 天试用在固定任务集上测出真实节省，再决定要不要为团队共享的那张图付 Spanner 的月租。省 token 的工具，自己先得过成本这一关。

## 来源

- Google Cloud Blog：[Cut AI coding agent token costs with code graphs on Spanner](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)（2026-12-19）
- GitHub 仓库：[cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg)（MIT 许可，README 含部署形态与要求）
- 海外媒体对 Spanner Enterprise 月费的测算：[aitrove.ai](https://www.aitrove.ai/blog/google-spannercg-code-graph-mcp-coding-agent-token-cost-spanner-pricing-2026)、[thebenchmarque.com](https://thebenchmarque.com/articles/2026-12-20-google-spannercg-coding-agent-token-savings-spanner-cost-audit)（2026-12-20）
