---
title: '别再给 Agent 派任务了：Flywheel 开源，让一队 Agent 对一个 KPI 负责几个月'
date: 2026-12-30 11:02:10 +0800
tags: [AI, Agent, 开源]
description: Hindsight AI 开源 Flywheel：不给 Agent 派单个任务，而是让一个 Agent 团队对 KPI 负责数周到数月，靠记忆、实验复盘和审批上限形成闭环；平台免费，但 Claude Code 或 Codex 的账单仍归你。
---

我们用 Agent 的方式，一直有个没说破的问题：任务做完了，函数还是你在跑。

Agent 能写邮件、改代码、回工单，这没错。但结果不达标时，谁决定下一步试什么？谁记得上个月哪条路走不通、这周的数字为什么变了、下一条 prompt 该怎么写？如果这些都是你，那 Agent 干的只是打字，真正难的那部分——判断——还在你手里。

12 月 29 日，Hindsight AI 开源了 Flywheel，冲的就是这个缺口。它不让你给 Agent 派单个任务，而是让你给一个 Agent 团队定一个业务结果，让它自己计划、执行、测量、改计划，一跑就是几周到几个月。平台 MIT 开源，跑在你自己的机器上，底层用 Claude Code 或 Codex CLI。

<!--more-->

## 从“做完这件事”到“对这个数负责”

Flywheel 的用法是先定北极星：比如每周十个合格的销售会议，或者每张支持工单都在回复窗口内得到正确首答。团队里有一个 lead agent，它先提目标和衡量指标，你批准；再写计划、列出需要的角色，你接受之后它才“招人”；然后成员领任务、产出，团队把每次指标读数记成不可编辑的事实——纠正只能追加新事实，历史不许改写；做实验时，lead 先定好改什么、看哪个指标、哪天复盘，到期系统把 lead 唤醒，决定保留改动还是延长测试；最后根据证据改计划，进入下一轮。

官方博客里有个例子很能说明问题：两个受众，一个几乎每封邮件都回、但很少约成会议；另一个很少回复、但约来的人真到场。下一周的精力给谁？这不是执行问题，是记忆加判断的问题。没有记忆的团队，会在每个周一用同样的模型、同样的 prompt，重犯同一个“看起来合理”的错误。

我看重的是它把“实验纪律”做进了框架：变量、指标、复盘日，缺一不可。很多 Agent 系统号称能长期运行，实际上只是把 cron 和 prompt 拼在一起；Flywheel 至少在结构上承认了：长期运行的核心不是醒得勤，而是每次醒来都知道上次学到了什么。

## 记忆是地基，但记忆也会记错

Flywheel 建在 Hindsight 之上——这是该公司开源的 Agent 记忆层，发布稿称下载量已超过 700 万。每个团队有自己的记忆库：一件工作完成后，lead 写一份短复盘，记录发生了什么、你纠正了什么、下一个 Agent 动手前该知道什么，存进记忆库；后面的 Agent 做类似工作前先检索，检索结果能链回原始复盘，证据可查，旧结论在情况变化时也可以被质疑。你纠正草稿，lead 把“为什么改”也记进记忆；团队学错了，你可以直接纠正那条经验。

这套设计方向是对的，但程序员应该立刻想到反面：记忆库是会复利的资产，也是会复利的负债。一条错的经验、一段被污染的上下文、一个不该被记住的密钥，一旦进库，就会被后续每个 Agent 当成前辈的智慧反复引用。第三方分析提到 Hindsight 带了名为 Memory Defense 的机制，目标是把泄露的密钥和恶意内容挡在记忆之外——这类东西在“积累几个月经验”的系统里不是装饰，是必需品。但效果如何，还得看真实使用里它拦得住什么、误伤什么，发布稿阶段我不会替它背书。

## 权限和账单：先把缰绳写清楚

长期团队最怕两件事：失控和烧钱。Flywheel 的控制面做得比较实在：草稿、问题、待决策事项都进一个收件箱，你批准、拒绝、要求修改或追问；北极星、计划、每一个新成员都要你批准，新 Agent 未经批准不能跑；每个连接工具三档权限——allow、ask、off，ask 档每次调用都要你在收件箱里放行；你可以写一句话规则，全队遵守直到你改；每个 Agent 可设每日运行次数和花费上限，每次运行产出了什么、在等什么、花了多少钱都可见。

但有一笔账要算清：Flywheel 不带自己的模型。每一次运行都是你账号下的 Claude Code 或 Codex 会话，用你的订阅额度或 API key。平台免费，劳动力不免费；团队醒得越频繁，账单涨得越快。目录里有 16 个现成团队，覆盖营销、销售、支持、财务、人事和研究，比如约销售会议、答支持工单、运营 YouTube 频道、发 newsletter、竞品情报、付供应商账单；安装前预览会列出它要用的账号、下载和付费服务，这一点值得肯定——先把代价摆在桌上，再让你点确认。

部署也不算轻：需要 Node.js 22.19 或更新，一条命令 `npx @hindsightai/flywheel onboard` 起步，默认单机运行，自带 Postgres 存计划、任务、产出和审批历史，再起一个本地 Hindsight 服务管记忆，首次启动要下载几个 GB；也可以接已有的 Hindsight 或 Hindsight Cloud，团队部署则走 Docker 镜像或 Kubernetes。数据离开本机的情形官方列了三类：脚手架把 prompt 和上下文发给模型厂商、连接器调用你允许的外部服务、你选择用 Hindsight Cloud 存记忆。两套 Postgres 要备份、记忆服务要保活、审批收件箱要有人清——这是自托管软件，不是开箱即用的托管产品，Windows 上它还只能跑在终端里而非后台服务。

## 我的判断：KPI 的质量决定一切

Flywheel 真正的新意不在编排，而在责任单位的切换：从任务换成结果。编排谁都能写，难的是让系统对一个数负责，并且在数不好看时有据可依地改路线。记忆、实验复盘、审批上限，都是为这个切换服务的。

但它救不了一个坏的北极星。团队按“约到的会议数”考核，就会优化会议数，包括那些根本不会到场的人，除非你的指标定义和复盘纪律能把差别抓住。目标越含糊，Agent 在错误方向上越勤奋，最后你得到的是以订阅价格自动化的混乱。已经知道自己要盯哪个数、并且能每周认真复盘的团队，用它才划算；连数都说不清的，先别装，先把指标想清楚。

如果想试，我的建议很具体：只挑一个可测量的职能起步，比如支持首答时效或线索跟进，跑完第一个实验复盘周期再决定要不要扩。观察两件事：一是它的计划修订是不是真的让指标变好，二是你的审批收件箱会不会变成新的瓶颈——毕竟评审瓶颈这事，Agent 时代我们已经见过太多次了。

Agent 的下一站不是更会做题，而是能被托付一个结果、并且记得自己为什么改主意。Flywheel 把这条路开源了出来，答案对不对，接下来几个月会在公开代码里见分晓。

## 来源

- Hindsight AI 官方博客：[Introducing Flywheel: AI Teams That Own an Outcome and Learn From Their Own Work](https://hindsight.ai/blog/introducing-flywheel)
- GlobeNewswire 发布稿（2026-12-29）：[Hindsight AI Launches Flywheel, an Open-Source Platform for Outcome-Driven Agent Teams](https://www.globenewswire.com/news-release/2026/12/29/3428160/0/en/hindsight-ai-launches-flywheel-an-open-source-platform-for-outcome-driven-agent-teams.html)
- ToolsDig 分析（2026-12-30，核对发布稿、仓库与文档）：[Hindsight Flywheel Is Open Source: Agent Teams Own a KPI for Months, but Every Run Still Needs Claude Code or Codex](https://toolscout-e2i.pages.dev/posts/hindsight-flywheel-open-source-agent-teams-own-kpi-claude-code-codex)
