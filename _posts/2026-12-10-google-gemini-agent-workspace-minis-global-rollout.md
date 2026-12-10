---
title: Google 把 Gemini agent 塞进 Gmail，你的下一个同事自带邮箱和工位
date: 2026-12-10 08:37:00 +0800
tags: [AI, Agent, Google]
description: 12 月 9 日 Google 把 Gemini agent 全球推向企业：直接住进 Gmail 和 Workspace，团队 mini 自带邮箱、日历和 Drive 账号，还能换 Claude 和 OpenAI 的模型跑。Agent 正式从工具变成了同事。
---

12 月 9 日，Google CEO Sundar Pichai 在官方博客宣布：10 月只给部分客户试用的 Gemini agent for business，从今天起全球铺开，并且直接住进了 Google Workspace——Gmail、Docs、Sheets、Slides、Chat，全都有它。

这不是又一次"聊天框升级"。我看下来，这次真正的新东西有三件，而第三件最值得琢磨。

<!--more-->

## 发生了什么：三件新事

**第一，agent 进了收件箱。** Gmail 有了一个 AI Inbox：邮件进来，一键就能让 agent 干多步活——比如把一个月供应商邮件整理成 Sheets 里的预算表，或者先拉 Drive 里的时间线、再起草一封回复等你点发送。入口从"打开一个专门的 agent 应用"变成了"你本来就在处理工作的地方"。

**第二，出了个叫 minis 的新物种。** 这是专门干重复活的 agent，不用写代码，用自然语言就能建，分两种：

- 个人 mini：挂在你自己的身份下，有自己的记忆，只能看你给它的文件，对外发任何东西都要你批准。
- 团队 mini：被当成一个新同事对待——有自己经过验证的 Workspace 账号，邮箱形如 `name@agents.yourcompany.com`，自带 Drive 存储、日历和一台云电脑，可以在 Chat 里被 @，它的改动会以它自己的名字出现在文档版本历史里。

关键细节是：一个全新的团队 mini 默认没有任何数据访问权。你得像给新员工办入职一样，把文件夹、邮件串、Chat 空间一样一样交给它。Logitech 是早期测试客户之一，他们给每个 mini 都配了收件箱和团队聊天席位。

**第三，Google 的 agent 里能跑别人的模型了。** 管理员从今天起可以给员工开 Anthropic 的 Claude Opus 5.5 和 Claude Sonnet 5.5，OpenAI 的模型下周进预览。agent 本身默认用 Gemini 4 Neon，简单的步骤自动路由到更便宜的 Argon 和 Hydrogen。数据那头也一样：Databricks 和 Snowflake 现在可以直接用自然语言问，不用搬表；通过 MCP 还能接 Jira、Salesforce、ServiceNow、Slack、Microsoft 365 这些外部系统。

配套的管理台也上线了（gemini.admin.google.com），IT 可以在里面管 agent、管 mini、管模型权限和开销。分批上线：新订 Business Standard 和 Plus 的客户先拿到 Workspace 内嵌版，个人版 agent 的消费者版本 Pichai 说"很快就来"。

## 我的判断：三点

**第一，agent 的战场从"帮你写"挪到了"替你办"。** 过去两年 agent 拼的是写代码、写文档的能力，入口是一个聊天框。这次 Google 把入口挪到了收件箱和文档里：工作流到哪，agent 就到哪。谁离工作现场最近，谁就先拿到委托权。微软的 Copilot 也是这个路数，区别是 Google 这次把"一键多步"做进了邮件这个最原始的工作入口。

**第二，团队 mini 的身份设计，是企业 agent 治理第一次像管人一样管 agent。** 以前 agent 出问题，责任算在"谁用的工具"头上；现在 mini 有自己的账号、自己的邮箱、自己的版本历史署名，出了事能定位到具体是哪一个 agent 干的，权限也能按"入职"流程一层层收。这比我 11 月 30 日写的那篇 Workspace MCP 门禁（2027 年 2 月 1 日起不走 MCP 就别想调 Gmail）更进一步：Google 一边收紧入口，一边把 agent 变成组织里的正式编制。这对我们做 agent 工具的人是个提醒——权限模型和审计能力，正在变成 agent 产品的标配，而不是加分项。

**第三，模型正在变成可替换的引擎，平台之争变成了入口之争。** Google 敢在自己的 agent 里放 Claude 和 OpenAI，说明它赌的是：用户最后为 Workspace 的入口和数据上下文付费，而不是为某个模型付费。这跟 12 月 6 日那篇 Copilot Fusion 登顶编码 agent 榜单的逻辑是同一条线——赢家不是单模型最强的，而是最会调度和组合的。模型厂商的护城河在变薄，harness 和数据上下文在变厚。

## 给程序员和小团队的四条实战启示

**1. 先列出值得交给 mini 的重复活，再谈用什么工具。** Google 举的例子很实在：员工入职、每周销售管道报告、发版就绪检查。判断标准就一条：这活是不是"每周都做、步骤固定、输入明确"。先有这个清单，再去看哪个 agent 能接，别反过来先买工具再找活干。

**2. 权限设计照着"新员工入职"做。** 团队 mini 默认零权限这个设计值得抄：给 agent 的权限要像给人一样，一项一项给、每一项都能收回、每一次操作都能追溯到它头上。如果你现在就在团队里跑 coding agent，先问自己一句：它改坏了东西，你能在版本历史里一眼认出是它干的吗？认不出来，治理就还没到位。

**3. 别被"全家桶"绑死，harness 和数据才是你的资产。** 模型可以换，意味着你真正该攒的不是对某个模型的调教经验，而是你自己的任务清单、工具连接和评审标准。这些东西换模型、换平台都带得走。今天 Google 能换 Claude，明天你也能换。

**4. 国内团队先看，不用急着换。** 这次铺开针对的是 Workspace 企业版客户，而且 minis 还在预览期，分批上线要几周。价格方面 Google 还没公布新自助计划的定价。如果你团队现在的主力是飞书、钉钉或者自研系统，这波更多是看个方向：入口、身份、模型可替换，这三点会最先被抄到国内产品里。

## 还要再看一眼的地方

有两件事 Google 这次没说透，我会继续盯：

- **成本怎么算。** 模型自动路由听起来省钱，但 Neon、Argon、Hydrogen 三档之间到底怎么分账、mini 跑起来一个月多少钱，官方还没给数。等定价出来，再算它到底比雇人便宜多少。
- **mini 失控了谁负责。** 团队 mini 有自己的邮箱和账号，能发邮件、能改文档，权限给出去之后怎么收回、出了岔子谁担责，这些流程现在只在早期客户手里。等更多公司用起来，这部分一定会有故事。

一句话：agent 正式从"你手里的工具"变成了"你身边的同事"，而 Google 这次赌的是——同事的工位，应该安在收件箱里。

## 来源

- Sundar Pichai，Google 官方博客《Gemini agent for business expands globally》，2026-12-09：https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/
- Neowin《Google rolls out its universal Gemini agent to businesses worldwide》，2026-12-09：https://www.neowin.net/news/google-rolls-out-its-universal-gemini-agent-to-businesses-worldwide/
- PYMNTS《Google Challenges Enterprise Software Rivals With Global AI Agent Rollout》，2026-12-09：https://www.pymnts.com/news/artificial-intelligence/2026/google-challenges-enterprise-software-rivals-with-global-ai-agent-rollout/
- ThinkFacility《Google rolls out its Gemini agent worldwide and gives team minis their own email accounts》，2026-12-09：https://www.thinkfacility.com/blog/google-gemini-agent-minis-workspace/
- i10X《Gemini Agent Goes Global: Minis, Claude and OpenAI Models》，2026-12-09：https://i10x.ai/news/gemini-agent-global-rollout-minis-claude-openai-models-workspace
