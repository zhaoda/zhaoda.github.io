---
title: 'Perplexity 不做搜索了，它来抢你的终端：一个 Agent 里塞进所有前沿模型'
date: 2026-12-18 08:38:40 +0800
tags: [AI, Agent, 编程工具, Perplexity]
description: Perplexity 发布编程 Agent「Perplexity for Engineering」：上下文归脚手架不归模型，可在任务中途换模型、双模型一写一审，任务按需派到笔记本、远程服务器或 GPU 机上，Teammates 合上电脑继续干。它的赌注很明确——编程 Agent 的价值正在从模型转向调度层。
---

12 月 17 日，Perplexity 发布了 Perplexity for Engineering。名字听着像企业版套餐，实际上它是一个完整的编程 Agent，跑在 Mac 应用和 Perplexity CLI（macOS 与 Linux）里，Pro 和 Max 订阅用户直接可用。

我对这件事的判断先放在前面：Perplexity 没有自己的前沿编程模型可卖，所以它卖的是别的东西——调度层。把所有前沿模型装进一个工作区，把每个任务派到合适的机器上，让 Agent 在你合上笔记本之后继续干。这三件事，恰好是模型厂商自家工具结构上做不到的。

<!--more-->

## 上下文归脚手架，不归模型

Perplexity for Engineering 的所有任务都跑在同一个脚手架 Code Mode 上。所谓脚手架，就是给模型提供工具、文件和指令的那层软件。关键设计是：对话记录、对代码库的理解、重要的产品决策，都存在脚手架里，而不是锁在某一家厂商的会话里。

于是工程师可以每个任务选不同的模型，甚至在同一个任务里、两条消息之间换一家厂商的模型，历史不丢；也可以双模型配对，一个写代码、一个做评审；新模型发布当天，就能在同一个任务里切过去，之前积累的上下文还在。

这看着是便利功能，实质是权力转移。模型厂商做自家编程工具时，上下文天然是锁定机制：会话历史、项目记忆、技能配置都在它的工具里，换模型等于搬家。Perplexity 没有自家模型要护，它甚至把 Gemini 和 Claude 摆在发布页当卖点，所以它有全部动力把上下文做成可迁移的。它还提供了从 Claude Code 和 Codex 迁移对话、技能和远程 MCP 服务器的路径——意图很直白：先把你的上下文搬进来，之后模型就成了可替换件。

但可迁移不等于无损。不同模型读同一份上下文的方式不同，工具调用习惯也不同；脚手架能保存历史，不保证换模型之后行为一致。Perplexity 没有公布跨模型切换时的压缩策略、信息丢失率或任何一致性测试。这套设计成不成立，不看演示里切换有多顺滑，看的是换完模型三天后，Agent 还记不记得当初为什么否决了某个方案。

## 算力按任务选，不绑在笔记本上

第二块是 Connected Devices：笔记本、工作站、远程 Linux 或 GPU 服务器都能连到 Mac 应用和 CLI，现有的 SSH 配置可以直接导入，每个任务由工程师指定跑在哪台机器上。官方给的例子很具体：只需要代码检出的单元测试跑在笔记本上；要连无公网地址的预发数据库的集成测试，只能跑在能触达那个数据库的机器上；GPU 负载测试可以放到 NVIDIA DGX 上。任务在 Mac 或 CLI 里启动后，可以在网页、Slack、iOS 或 Android 上跟踪进度、看 diff——合上电脑回家，通勤路上用手机确认 Agent 还在正轨上。

这打的是并行跑 Agent 时最先崩掉的资源：你自己的电脑。多个 worktree、多份开发环境同时跑，笔记本很快吃不消；纯云端 Agent 又够不着内网预发数据库，也没有本地 GPU。把机器当可调度池子，按任务选本地、远程或云端，比全云全本地二选一更接近真实工程环境。

代价同样真实。把远程机器接入 Agent 平台，凭证、网络边界、权限模型都要重新审一遍。Perplexity 说这套设计让部署「简单、快速、安全」，但没有公布连接如何认证、命令执行如何隔离、审计日志长什么样。企业版提到了身份、治理、共享和资源管理控制，细节要联系销售。在安全团队签字之前，Connected Devices 对个人开发者是便利，对企业是一个待审项，这两个判断要分开下。

## Teammates：任务不再随会话结束

第三块是 Perplexity Teammates，常驻型 Agent。工程师给它一个长期指派，它住在侧边栏的项目和历史旁边，合上笔记本之后继续推进长任务；在 Perplexity 或 Slack 里交接，它会主动汇报进度，重大动作之前先要批准，并保留自己做过什么、何时做的历史记录。Shared Projects 把团队和多个 Teammates 放进同一个带实时仓库状态的工作区。

Perplexity 为此给的理由值得一读：多数工程流程围绕单个任务、单段时间构建，通常以 PR 合并收尾。但用过 Agent 的人都知道，三个月后回到旧会话修一个新问题是什么滋味——上下文凉了，当初的推理忘了，只能重读代码。它的主张是，Agent 承担的编码越多，就越需要为产品的整个生命周期自己跟进，远超单个会话。这是把 Agent 从一次性外包重新定位成长线同事，Teammates 这个名字不是随便起的。

重新定位也带来新问题：常驻记忆会过期、会记错、会把昨天的决定当今天的规则；什么算需要批准的「重大动作」，官方只给了原则、没给清单。常驻 Agent 的价值不在第一天多聪明，在第三个月还值不值得信任。

## 榜首 60.2 分，但要看清配置

发布里最响的数字是 Artificial Analysis Coding Agent Index 第一名，60.2 分。这个指数平均三个基准、共 322 个任务，覆盖开源仓库的软件工程改动、终端操作和代码库问答，评分对象是「模型加脚手架」的组合。必须看清的是 Perplexity 的参赛配置：双模型配对，Gemini 4 Carbon 写代码、Claude Opus 5.5 做评审。这两个模型在各自厂商的工具里分别得 55 分和 58 分。换句话说，60.2 不是任何单个模型的分数，是 Perplexity 的脚手架加一写一审分工的分数。

这恰恰是发布里最诚实也最聪明的一步。Perplexity 不假装自己有最强模型，而是把论点摆上台面：脚手架和分工本身就能榨出分数。但账要算全：双模型配置的成本和延迟没有随分数一起公布。指数来自独立第三方 Artificial Analysis（v2.1，12 月 17 日），比自报基准可信，但选什么配置参赛仍是厂商自己的选择。拿 60.2 直接跟单模型工具比，是拿苹果比果盘。

第二组数字来自 Perplexity 自家的 Terminal-Bench 4.1 测试，66 个命令行任务。Anthropic、OpenAI、Google 的前沿模型分别在 Computer 和各自的原生脚手架（Claude Code、Codex、Antigravity）里跑低、中、高三档努力程度。结果是 Computer 的通过率在每个模型上都落在原生脚手架的两个百分点以内，API 成本与 Antigravity 持平、比 Codex 低 21%、比 Claude Code 低 28%。具体例子：Claude Opus 5.5 高努力档，Computer 通过率 56%、平均成本 3.04 美元，Claude Code 是 55% 和 4.31 美元。这是厂商自测，方法论和复现条件未公开，要打折看。但它支撑的论点和指数一致：把同一个模型放进别人的脚手架，质量守得住、成本还降了。如果这成立，模型厂商通过自家工具收的「脚手架税」就很难再收下去。

内部使用数据方面，CEO Aravind Srinivas 说，发布的门槛是等自家工程师自发从旧工具迁移过来，12 月第一周 Perplexity 内部 80% 的 PR 由 Perplexity 创建。官方还举了 CobbleDB 的例子：两个工程师带几百个 Agent，两个月建起核心基础设施，迁移后中位读延迟从 31.4 毫秒降到 5.6 毫秒。这类自用数据要打折：这是最熟悉工具的人在自家代码库干活，80% 没有分母，延迟改善也不能直接记在 Agent 头上。真正的信息是，Perplexity 敢把生产基础设施押在这套工作流上——但离你的团队能复制，还隔着代码库规模、评审文化和预算三道坎。

## 价格和可用性：含在订阅里，额度没说清

可用性说得很清楚：Mac 应用和 CLI（macOS 与 Linux），Pro 和 Max 计划可用，一份订阅拿到全部前沿模型。企业版有身份、治理、共享和资源管理控制。Srinivas 表示浏览器、Windows 和企业支持即将推出——Windows 工程师现在只能等。

没说清的同样重要。Agent 用量在 Pro 和 Max 里怎么计量、额度多少、用完会怎样，发布里一字未提。企业定价和部署形态要找销售。Connected Devices 的安全模型、Teammates 的批准边界、跨模型切换的上下文保真度，都没有公开细节。这些空白不构成否定这个产品的理由，但合在一起意味着：它现在适合个人和小团队试用，不适合企业级全面铺开。

## 我的判断

Perplexity for Engineering 真正的赌注是：编程 Agent 的价值中心正在从模型转向调度——可迁移的上下文、可调度的算力、常驻的任务。模型厂商的自家工具在单模型体验上仍有真优势，模型和工具一起调优是实打实的好处。但它们结构上给不出「换模型不搬家」，因为那等于亲手拆自己的锁定。Perplexity 站在锁的另一边：模型越可替换，它的调度层越值钱。

风险也在同一处。调度层的价值建立在持续的模型供给上，前沿厂商会不会继续把最好的模型和最新能力在第一天就给第三方脚手架，悬在每一个聚合者头上。双模型分工如果成本算不过来，榜首就只是发布日的标题。常驻记忆如果治理不好，Teammates 会从同事变成需要盯着的实习生。接下来值得盯三件事：订阅计量公布后，一个任务到底花多少钱；Connected Devices 的安全故事能不能过企业评审；三个月后，Teammates 的长期记忆在真实团队里是资产还是负债。在这三个问题有答案之前，把它称为「最值得试的第三方脚手架」是对的，称它为赢家还太早。

---

来源：

- [Perplexity 官方发布：Introducing Perplexity for Engineering](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)
- [TestingCatalog：Perplexity launches Perplexity for Engineering coding agent](https://www.testingcatalog.com/perplexity-turns-into-coding-agent-perplexity-for-engineering/)
- [VibeFix：Perplexity for Engineering: Selling the Scheduling Layer, Not the Model](https://vibefix.work/en/explore/perplexity-for-engineering-coding-agent-december-2026)
