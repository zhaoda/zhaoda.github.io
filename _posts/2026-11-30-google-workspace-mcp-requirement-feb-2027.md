---
title: Google 给 Workspace Agent 上了门禁：2027 年 2 月 1 日起，不走 MCP 就别想调 Gmail
date: 2026-11-30 08:40:00 +0800
tags: [AI, Agent, MCP, Google]
description: Google 11 月 24 日宣布 Workspace MCP 服务器和官方 CLI 正式可用，同时立下规矩：2027 年 2 月 1 日起，AI Agent 访问 Gmail、Drive 等数据必须走 MCP 或 CLI，直调 REST API 会被限到标准配额。写 Agent 的人，该排期迁移了。
---

11 月 24 日，Google 在 Workspace Updates 博客上发了一篇看着像常规更新、实际是立规矩的公告：Workspace MCP 服务器和官方 Workspace CLI 正式可用（GA）。同一篇公告里藏着一句硬话——**从 2027 年 2 月 1 日起，AI Agent 访问 Workspace 数据，必须走 Google 的 MCP 服务器或 Workspace CLI，不许再直接调 REST API**。技术强制从那天开始。

这不是又一个"建议迁移"，是带截止日期的门禁。你的 Agent 今天调 Gmail、Drive 靠的是什么，决定了它两个月后还能不能正常干活。

<!--more-->

## 到底改了什么：三个日期，先记下来

整件事的时间线很清楚，Google 在同一篇公告里全写了：

- **2026 年 11 月 24 日**：Workspace MCP 服务器和 Workspace CLI GA，覆盖 Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks 八个应用（Keep 还在路上）。同时上线标准用量分级：Standard  tier 免费、带公开配额，Scaled tier 给需要更高配额的项目。
- **2027 年 2 月 1 日**：MCP 或 CLI 要求开始技术强制执行。同一天生效的还有新的《Workspace AI Tools Addendum》（AI 工具附加条款）。从这天起，Agent 继续直调 REST API 的话，不管项目选了哪个 tier，一律按 Standard tier 的配额限流。
- **2027 年 4 月 1 日**：Scaled tier 开始计费——只对超出每日免费额度的用量收费。如果到时什么都没做，项目会自动回到 Standard tier 的配额。

另外还有一个已经生效的细节：从 11 月 11 日起，Workspace MCP 服务器会拒绝来自未标记为 Agent 的 OAuth 客户端的请求。也就是说，光切到 MCP 还不够，你的 OAuth 客户端还得在 Google Cloud 控制台里勾上"Use this client for an AI-powered agent"（is_agentic）这一项。

## Google 为什么要收这道口子

公告里 Google 给的理由有三条，翻译成人话：

**第一，REST API 是给确定性调用设计的，Agent 的调用方式不确定。** 传统应用调一次 API 拿一个固定结果；Agent 是动态探索、来回试探的。用 REST，Agent 得一行一行把原始数据下载下来再自己消化，又费 token 又慢。MCP 工具直接在 Workspace 边界内返回"合成过的摘要"，CLI 则可以在终端里把多个工具串起来。Google 的原话是：两者都能降低 token 成本和延迟。

**第二，管得住。** 以前 Agent 调 REST API，在管理员眼里跟普通应用没区别。现在强制走 MCP 或 CLI，Agent 必须在 OAuth 里自报身份，管理员才能在管理控制台（Security > API Controls）里像管传统应用一样管 Agent：开关访问、设人工确认（HITL）规则、看审计日志。现有的 DLP（数据防泄漏）规则对 Agent 自动生效。

**第三，数据边界写进条款。** 新的 Addendum 禁止用 Workspace 数据训练模型，禁止在接入断开或权限撤销后继续保留数据；按公开解读，基于 Workspace 数据建的 embedding 和记忆索引，保存期限也被压到 30 天。这条对"把用户邮箱喂给向量库做长期记忆"的 Agent 是直接打击。

说白了，Google 在做一件所有平台方迟早要做的事：**Agent 的入口，从谁都能走的后门，收成统一登记的前门。**

## 对写 Agent 的人，到底影响谁

影响分三档，对号入座：

**第一档：个人小工具、自己用的脚本。** 比如你写了个 Agent 每天读 Gmail 帮你筛邮件、往 Sheets 里记账。Google 说超过 99% 的活跃开发者都在 Standard tier 内，免费额度够用。Standard tier 在 MCP 上是每个项目、每个产品每天 5000 次请求（TechRepublic 的报道数据），对个人用量基本够。但你仍然要在 2 月 1 日前做两件事：OAuth 客户端标成 agentic，调用方式切到 MCP 或 CLI。不做，2 月 1 日之后直调 REST 会被限到 Standard 配额——注意是"限到"，不是"封掉"，小用量可能一时半会儿感觉不到，但这就是悬在头上的天花板。

**第二档：只在组织内部用的项目。** 可以请 Workspace 管理员把项目标记为 internal（内部使用），更高的用量额度继续包含在 Workspace 订阅里，不用额外付费。这是 Google 给企业内工具留的口子，别忘了走这一步。

**第三档：对外提供 Agent 服务的 SaaS。** 影响最大。2 月 1 日前必须切 MCP/CLI，否则配额锁死在 Standard；4 月 1 日前要决定是否进 Scaled tier 并绑定账单，否则自动降回 Standard。还要过一遍 Addendum：训练数据、数据保留、30 天记忆上限这几条，有一条没合规就是条款风险。

## 迁移清单：四件事，排进 12 月

按 Google 官方给的步骤，我整理成一份能直接照着做的清单：

1. **先查用量**：用新上线的 Workspace API 用量开发者看板，看每个项目的用量对照 Standard tier 的限额。如果全在限额内，什么都不用改——除了下面两步。
2. **OAuth 客户端标 agentic**：在 Google Cloud 控制台，给 Agent 用的 OAuth 2.0 客户端勾上"Use this client for an AI-powered agent"。注意：非 Agent 的传统功能要用另一个单独的 OAuth 客户端，别混用。
3. **调用方式切到 MCP 或 CLI**：云端和 Web Agent 走 Google 托管的 MCP 服务器，本地终端 Agent 走 Workspace CLI。Google 提供了配置指南，MCP 服务器是托管的，不用自己搭。
4. **超限额的项目二选一**：组织内用 → 请管理员标 internal；对外服务 → 让 Cloud Billing Admin 绑账单、切 Scaled tier。4 月 1 日前没做，自动降回 Standard。

容易踩的坑，我提前说三个：**一是把 Agent 和普通应用共用一个 OAuth 客户端**，Google 明确要求分开；**二是以为切了 MCP 就万事大吉**，忘了 Addendum 里的数据保留和记忆上限条款；**三是 Keep 还没接入**，如果你 Agent 的工作流里有 Keep，先别排期，等它上线。

## 我的判断：MCP 正在从"可选项"变成"必经之路"

这件事值得单独写一篇，不只是因为截止日期近。把它放在今年 11 月的脉络里看，趋势很清楚：

上周 Anthropic 发布 Claude Ship，让 Agent 审 PR、修 PR、批合并，评审这道关也交给 Agent 了；GitHub 把多 Agent 编排做进 Projects；现在 Google 把 Agent 访问企业数据的入口收进自己的 MCP 服务器。**三家在做的其实是同一件事：Agent 从"能跑起来"进入"能被管住"的阶段。** 沙箱、审批、审计、配额、条款——治理的零件正在一件一件补齐。

对开发者来说，这意味着写 Agent 的技能树要加一块：以前你只需要会调 API、会写 prompt；现在你还得会过平台的合规门禁——OAuth 身份、MCP 接入、用量分级、数据保留条款。MCP 这个协议，去年还是"Anthropic 推的一个开放标准"，今年 11 月已经是 Google 强制要求的唯一通道。这个转变的速度，比我预期的快。

好消息是，门禁是统一的：走 MCP 一次，就同时满足了 Google 的身份、审计、DLP 和配额要求，比以前每个企业客户单独做安全评审要省事。坏消息是，窗口只有两个月。2 月 1 日不远，12 月排期吧。

## 来源

- Google Workspace Updates 博客，2026 年 11 月 24 日：《Simplifying agent access while keeping organizations in control: MCP servers, CLI, standardized usage tiers, and admin policies》——https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
- TechRepublic，2026 年 11 月 26 日：《Google Expands AI Agent Access to Gmail, Drive, and Docs — but Tightens the Rules》——https://www.techrepublic.com/article/news-google-workspace-ai-agent-access/
- Google for Developers，Workspace 开发者发布说明，2026 年 11 月 24 日——https://developers.google.cn/workspace/release-notes?hl=en&authuser=1
- Dev.to，2026 年 11 月 27 日：《Google will require AI agents to use Workspace MCP servers or CLI from February 1》——https://dev.to/axrisi/google-will-require-ai-agents-to-use-workspace-mcp-servers-or-cli-from-february-1-what-gmails-och
