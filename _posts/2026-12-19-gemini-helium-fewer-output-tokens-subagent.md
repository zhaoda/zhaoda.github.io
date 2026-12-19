---
title: 'Gemini Helium 发布：价格不变，靠少输出 40% 把 Agent 账单打下来'
date: 2026-12-19 08:38:41 +0800
tags: [AI, Agent, Gemini, 编程工具]
description: Google 发布 Gemini Helium 替代一个多月前上线的 Hydrogen：API 单价不变，但默认档以少 40% 以上的输出 token 追平前代最高智能分，并被定位为并行子 Agent 的主力。模型竞争的账，正在从每 token 价格转向每任务成本。
---

12 月 18 日，Google 发布 Gemini Helium，替代一个多月前才上线的 Gemini Hydrogen。第一眼看价格表，你会觉得什么都没变：输入每百万 token 1.50 美元，输出 7.50 美元，上下文窗口 100 万 token，跟 Hydrogen 一模一样。

但 Google 这次卖的恰恰不是降价。它说 Helium 在默认思考档就能追平 Hydrogen 的最高智能分，同时少用 40% 以上的输出 token；内部实时编程测试里，medium 档的预估成本降了 20% 到 30%，xhigh 档完成编程回合的速度最高快一倍。

我认为这比再降一次单价更值得看：Agent 时代真正决定账单的，从来不是价目表，而是模型为完成一个任务到底要写多少、试多少、返工多少。

<!--more-->

## 单价不变，账单为什么能降

传统聊天场景里，输出 token 大致对应回答长度，少写一点只是少一点。Agent 场景完全不同。输出里混着思考、工具调用、中间计划、失败重试和自我修正；一个模型如果每一步都啰嗦、重复读文件、动不动重写周边代码，成本会被多轮循环放大。

Google 给的数字正好对着这几个痛点：内部评估中，Helium 的未被要求动作减少一半以上，编造说法接近减半；实时编程测试中，重复读文件减少 54%，开发者取消或回滚它修改的比例低了 40%。这些都是 Google 自家测试，没有公开原始数据，要打折看。但方向很清楚——它优化的不是单轮回答，而是少做无用功。

这也是为什么「少输出 40%」不能简单理解成回答变短。如果智能分守得住、返工还更少，省下的是整条任务链的钱。反过来，如果只是把思考截断，表面便宜，后面的人工评审和重试会把账补回来。判断这类模型，不能只看 token 数，要看任务完成率和回滚率。

## 它被明确做成了子 Agent

Helium 的定位写得很直白：高频工作流、并行子 Agent、复杂日常任务。Google 举的用法是让更大的 Gemini Neon 负责规划和协调开放式难题，Helium 并行跑调研、文件查找、局部修改、Bug 修复、后端 PR、UI 迭代和代码库调查。官方演示里，Neon 一次派了 25 个 Helium 测试员去一个实时 3D WebGL2 游戏里找 Bug，再由 Neon 汇总报告、修掉四个真 Bug 并回放浏览器检查。

这套分工说明，大模型厂商自己也承认：不是每个子任务都值得用最贵的脑子。规划、取舍、跨模块判断交给强模型；搜索、定位、执行、验证交给便宜、快、守纪律的模型。以前我们谈多 Agent，常常是把同一个大模型复制很多份；现在产品层开始把「经理」和「执行者」做成不同档位的模型。

对做 Agent 的团队，这意味着架构问题变了。重点不再是选一个模型包打天下，而是把任务拆到可并行、可验证的粒度，再给每一层配模型和预算。拆不细，再便宜的子 Agent 也只会并行制造噪音；验证跟不上，25 个执行者只会让评审瓶颈来得更快。

基准数字也能看出这种定位。Artificial Analysis Intelligence Index v5.1 上，Helium 在 xhigh 档得 55 分，高于 Hydrogen 的 50 分，Google 称其前面只剩更大的前沿模型。SWE-sweep 仓库级找 Bug 修复测试里，Helium xhigh 用 mini-SWE 脚手架得 9.1%，高于 Hydrogen 的 5.3%；换成 Antigravity CLI 并行子 Agent 脚手架，升到 18.9%，Hydrogen 是 13.5%。同一模型换脚手架分数差一倍，这再次提醒我们：Agent 能力从来不是模型一个人的事，调度和工具层能把上限抬多高，同样要算进选型。

## 五档思考，默认档才是生意

Helium 重新带回了 minimal 思考档，加上 low、medium、high（默认）和 xhigh，一共五档。Google 说 minimal 是为了让延迟敏感的路由、打标和高量工作流能从更早的 Flash 模型迁过来。

别小看这一档。很多生产系统里真正高频的调用不是写代码，而是分类、路由、抽取、校验、决定下一步调哪个工具。这些调用单次不贵，量上来就贵；延迟高一点，用户就觉得 Agent 卡。能把这类活收进同一个模型家族，用思考档位而不是换模型来调成本，工程上省很多事。

但五档也把选择题推回给开发者。xhigh 分数最高，不代表默认就该开 xhigh；medium 在 Google 内部编程测试里成本降 20% 到 30%，可能才是日常任务的甜点。我的建议很简单：按任务类型分别测，不要全局一档走天下。路由和打标从 minimal 起步，局部修改和常规子任务试 medium，跨文件难题再上 xhigh；每档都记录完成率、输出 token、耗时和回滚率。没有这张表，所谓省钱只是发布会口号。

可用性方面，Helium 已在 Gemini API、Google AI Studio、Google Antigravity、Gemini 企业版和 Gemini 应用中推出，Google AI Pro 与 Ultra 订阅用户也能在搜索 AI Mode 里用；9to5Google 报道，免费用户可通过 Gemini 应用的 Auto 模型选择触达，它同时成为本周早些时候上线的 Gemini agent 的默认模型。

## 我的判断

Helium 最重要的信号不是又一个模型刷新了分数，而是 Google 把竞争口径从「每 token 多少钱」推进到「每任务多少钱、返工多少」。单价不变、输出大减、纪律指标单独拿出来讲，这三件事放在一起，说明厂商已经知道 Agent 客户真正疼在哪里。

接下来值得盯两件事。第一，第三方在真实代码库里复现时，40% 的输出削减和 40% 的回滚减少还能剩多少；第二，Neon 规划、Helium 执行这种分层，到了企业代码库里会不会被权限、上下文同步和评审流程吃掉收益。在这两件事有答案之前，Helium 值得进子 Agent 的候选名单，但别因为价目表没变就以为它没降价——它降的是任务账单，前提是你的任务拆得足够细。

---

来源：

- [Google 官方发布：Gemini Helium: fast AI for high-volume workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [9to5Google：Google announces Gemini Helium to replace Hydrogen](https://9to5google.com/2026/12/18/gemini-helium/)
- [TalkAndroid：Gemini Helium: Google's Faster Model Replaces Hydrogen](https://www.talkandroid.com/541598-gemini-helium-google-launch/)
