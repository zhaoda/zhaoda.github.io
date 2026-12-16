---
title: 'Google 和 NVIDIA 同一天发了「不写字」的模型：Agent 的下一步是学会做选择题'
date: 2026-12-16 08:42:00 +0800
tags: [AI, Agent, Gemini, NVIDIA, 模型路由]
description: 12 月 15 日 Google 发布 Gemini Decision 2、NVIDIA 开源 Nemotron 3.5 Decision，两个模型都不生成文本，只对固定选项返回概率。决策模型正在成为 Agent 架构里独立的一层。
---

12 月 15 日，Google 和 NVIDIA 在同一天发布了同一种东西：不写字的模型。

Google 发布 Gemini Decision 2，NVIDIA 开源了自家第一个决策模型 Nemotron 3.5 Decision（8B）。两者的接口长得几乎一样：你给它一份证据、一道问题和一组固定选项，它不生成任何文本，直接返回每个选项的概率。判断题、多选题、量表打分，就这三种。

这不是又一个聊天模型的版本号。我认为这是 Agent 架构里正在独立出来的一层：生成归生成，判断归判断。

<!--more-->

## 为什么不用大模型顺手判断

现在写 Agent 的人，几乎都在干一件很浪费的事：让前沿大模型做选择题。

这个请求该路由到哪个模型？这个工具调用安全吗？这段检索结果相关吗？这条工单紧急吗？每一步 Agent 都要做几十次这种有界判断。传统做法是把问题丢给大模型，让它「思考」一番，再输出一段 JSON，你还得写解析器去抠答案，抠出来也不知道它有多确信。

NVIDIA 在发布文里把账算得很直白：这类判断如果每次都要大模型写出来，Agent 每多走一步就更慢、更贵。而需求量已经摆在那了——决策模型这个品类 9 月中旬才出现，到 10 月底就占了 OpenRouter 全部请求的 20% 以上，仅次于文本模型。Google 那边的数据更夸张：Decisions API 上个月上线以来，已经处理了超过 300 亿次决策。

三百亿次。说明这不是概念验证，是生产流量。

## 两家的做法：一个拼精度，一个拼开放

Google 走的是闭源 API 路线。Gemini Decision 2 在 Artificial Analysis 的 Decision Index 上拿到 79 分、并列第一，比一代高 13 分；端到端延迟 120–170 毫秒；原生支持文本、图片、音频、视频和 PDF，上下文 256K。定价很有意思：每百万输入 token 0.10 美元，输出 0 美元——因为它根本不输出 token。同一份共享输入不管问多少道题只计费一次，没有 thinking token 这种不可预测的账单。

NVIDIA 走的是开源路线。Nemotron 3.5 Decision 是 8B 开放权重模型，128K 上下文，Decision Index 66 分，在 10B 以下开源决策模型里并列第一。Artificial Analysis 实测平均每任务 98 毫秒，不到全部决策模型中位数（206 毫秒）的一半；NVIDIA 自己的数据是单张 RTX PRO 6000 上中位延迟约 18 毫秒。它有两种模式：fast 模式读一遍证据同时回答所有问题，accurate 模式把证据和每道题一起重读。权重开放意味着你可以拿自己的标注数据后训练——Docusign 一次短 LoRA 就把文档分类 F1 从约 66% 拉到 82%，这类数字在闭源 API 上是拿不到的。

两家分工很清楚：Google 卖的是多模态 + 长上下文的判断精度，NVIDIA 卖的是能塞进自己机房、能微调的判断层。79 分对 66 分的差距也提醒我们，开源版现在还不是平替。

## 真正的变化：概率让升级变成数值策略

我最看重的是概率这个输出形态。

以前 Agent 里「不确定就升级给大模型或转人工」是个 prompt 技巧，靠模型自觉。现在判断结果是一个数：0.98 就自动执行，0.55 就升级，阈值写在你的代码里，可以拿自己的标注集校准，可以做 A/B，可以审计。这是从「求模型听话」到「用工程手段管模型」的转变，和我一直强调的沙箱、断路器是同一个方向——边界要做成机制，不要做成嘱咐。

几个已公开的落地数字能说明这层判断的性价比。Thoughtworks 的银行助手基准里，Nemotron 3.5 Decision 抓出 66 个隐藏提示注入中的 59 个、72 个敏感数据输入全部命中，每条消息的检查耗时 0.48 秒，而用推理模型做同样检查要 14.2 秒。SAP 在发票付款流程里用它做业务规则判断，4062 个留出决策答对 98.7%。Factory 把它放进自家编码 Agent Droid 里选工具和技能。Google 内部则用 Decisions API 给 YouTube 推荐做内容质量信号、给 Shopping 做 offer 排序。

注意这些场景的共同点：判断发生在行动之前。工具调用先过一道安全检查，请求先过一道路由，检索结果先过一道相关性过滤。Agent 越能干，这道前置判断的价值越大——它决定了后面那台昂贵的生成机器该不该启动、往哪个方向启动。

## 该泼的冷水

三点提醒，都是来源里写明的。

第一，概率不等于校准过的置信度。NVIDIA 的模型卡明确警告：返回的 confidence 不是「答对概率」的校准值，它只能补充、不能替代专用护栏模型，阈值必须在你自己的流量上标定。拿 0.9 当 90% 正确率用，是会翻车的。

第二，决策模型只会做你出好的题。选项集是你定义的，它答得再准，也答不出选项之外的问题。路由表里没有的工具、规则里没写的风险，它一概看不见。这一层的上限取决于你出题的质量。

第三，分数口径要看清。79 和 66 是 Decision Index 的分，和大家熟悉的 Intelligence Index 不是一把尺子，不能横向比。Google 公布的延迟和「并列第一」也是自家口径转述第三方榜单，榜单本身才是依据。

## 我的判断

过去两年 Agent 架构的演进，主线是把生成模型外面那圈东西做厚：脚手架、沙箱、记忆、编排。决策模型是这条线上的新部件，而且可能是性价比最高的一个——它把 Agent 循环里数量最多、单价最不该高的那类调用，从前沿模型手里剥了出来。

如果你的 Agent 还在让大模型逐字写 JSON 做路由和安全检查，现在可以认真算一笔账了：这类调用占你 token 账单和延迟的多少？把它们换成 100 毫秒级、输出免费、带概率的判断，剩下的预算留给真正需要生成的部分。

生成模型负责想和写，决策模型负责选和拦。分工明确，系统才好管。

## 来源

- Google 官方博客《Gemini Decision 2: A frontier decision model》（2026-12-15）：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/?authuser=5
- NVIDIA 技术博客《NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents》（2026-12-15）：https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents
- Artificial Analysis 对 Nemotron 3.5 Decision 的独立评测（2026-12-15）：https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision
