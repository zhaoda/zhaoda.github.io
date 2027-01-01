---
title: 'Grok 5 一夜追到前沿：没赢下所有榜，但把编程任务价格打到不到三分之一'
date: 2027-01-01 08:38:00 +0800
tags: [AI, Agent, Grok, 大模型]
description: SpaceXSI 在 2026 年最后一天开放 Grok 5 beta：1.8T 循环 Transformer、编程跑分贴近 GPT-6.3 Astra、单任务成本 4.27 美元。真正值得盯的不是榜首，而是前沿模型的价格战换了打法。
---

2026 年最后一天，SpaceXSI 把 Grok 5 开放了 beta。先说我的判断：这不是一个「全面登顶」的模型，它在好几项硬指标上仍然输给 Claude Opus 5.6；但它把前沿编程任务的单价打到了对手的三分之一以下。2027 年选模型，账本会比榜单更重要——Grok 5 是这条趋势里目前最响的一枪。

<!--more-->

## 先看它到底站在了哪一档

Grok 5 是 SpaceXSI（原 xAI 团队）面向编程、工程和知识工作的前沿模型，12 月 31 日以封闭 beta 形式发布：普通用户要申请，企业客户走客户团队，月费 200 美元的 Ultra 订阅用户据报道已可直接使用，也能在编码应用 Grok Build 里试。

跑分要分两层看。一层是 SpaceXSI 自己的工程基准：模拟特斯拉嵌入式与 Optimus 软件工程师工作的 TeslaBench 上，Grok 5 拿到 85.3%，高于 Opus 5.6 的 82.7%；用 SpaceX 制导导航控制（GNC）工程师真实难题做的评测，它拿到 94.8%，而上一代 Grok 4.7 只有 33.1%。这类内部基准的含金量要打折——出题方、判卷方和考生是同一家——但任务形态本身值得注意：多微控制器、CAN/UDS/以太网通信、实时车辆仿真验证，这是真工程，不是刷题。

另一层是外部口径。Artificial Analysis 的智能指数上 Grok 5 是 60 分，比 Grok 4.7 高 25 分，排在 Gemini 4 Neon（59）之前、GPT-6.3 Astra（61）和 Opus 5.6（65）之后；长时程 Agent 知识工作基准 AA-Briefcase 上它以 1822 Elo 登顶，幻觉率 6% 也是该机构记录里最低的一档。编程基准 CodeBench 4.1 上它 67.5%，几乎贴住 Astra 的 67.7%，高于 Opus 5.6 的 63.9%。

但短板同样清楚：Terminal-Bench 4.1 它 67.7% 对 Opus 5.6 的 73.7%，硬推理 HLE-Diamond 60.2% 对 75.9%，差距不是一星半点。翻译成人话：写代码、做工程任务它已进入第一集团；要在终端里长时间自主干活、或者啃最难的推理题，Opus 5.6 仍是更稳的那一个。

## 1.8T 循环 Transformer：参数没涨，深度涨了

架构上最值得聊的是「循环」（looped）两个字。Grok 5 是 1.8 万亿参数的循环 Transformer，训练数据 100 万亿 token。普通 Transformer 每层只过一遍；循环设计让同一组层反复跑，用同样的参数量换更深的有效计算。上一代 Grok 4.7 是 2.1T，Grok 5 参数反而更少，能力却跳了一大截——这说明这一代的增益主要来自架构和训练配方，而不是堆参数。

代价在推理侧：每个 token 要跑更多层，微秒级的开销会被循环放大。SpaceXSI 的应对是自研推理引擎，热路径全部手写 CUDA 和内联 PTX，不用外部 kernel 库；prefill 和 decode 分离到不同 GPU 池，靠前缀缓存复用长 Agent 会话的上下文。官方说法是整个机群每块 GPU 产出的 token 是 Grok 4.7 时代的 5 倍。这个数字是自报的，但方向可信：循环架构逼着你把推理栈做到极致，做不到，延迟和成本都会爆。

训练侧同样是全自研：新 C++ 训练栈首秀，22 万块 NVIDIA GPU 跑了 11 天，GB300 NVL72 机柜中位功率跑到额定 136 千瓦的 86%。强化学习栈也重写了，循环模型的 RL 规模扩到数千万次 rollout、单次上百万 token，环境来自 SpaceX 和特斯拉二十多个能力团队的真实工程问题。这套打法本质上是把「造火箭和造车的工程现场」变成了训练场——别人很难复制这份数据资产。

## 真正的杀招是每任务成本

价格上，Grok 5 的 API 标准价是输入每百万 token 2 美元、输出 6 美元、缓存输入 0.2 美元，beta 期间全部半价，1M 长上下文要等 beta 结束后以 3 倍标准价上线。

但 token 单价从来不是全部，Agent 场景要看「做完一件事花多少钱」。SpaceXSI 公布的对比里，CodeBench 4.1 的平均编程任务 Grok 5 花 4.27 美元，Opus 5.6 花 15.62 美元——不到三分之一；AA Briefcase 知识工作任务 7.93 美元对 Astra 的 17.58 美元；企业文档问答 OfficeQA Pro V2 上 3.13 美元，比 Gemini 4 Neon 低约四成、比 Claude Fable 5.2 低约六成。哪怕把官方口径打个折，这个量级的差距也足以改变路由策略：批量、可验证、失败可重试的编程任务，完全可以先交给便宜的模型跑，贵模型只做终审和疑难件。

这正是我这几个月反复看到的格局：前沿模型的能力差距在缩小到「一档之内」，每任务成本的差距却拉开到数倍。谁先把 Agent 的单位经济模型做通，谁就先拿到规模化部署的入场券。对团队来说，这意味着模型选型表该换一张了：别再只列跑分和 token 单价，要列你自己任务集上的完成率、平均重试次数、人工返工时长和最终合并成本。便宜但要返工三次的模型不便宜，贵但一次过审的模型也未必贵——账要算到「交付」那一步，而不是算到「生成」那一步。

## 我的三点保留

第一，内部基准只能当参考。TeslaBench、GNC 评测都是自家出题，94.8% 这种数字听听就好；要下结论，等第三方在公开任务集上复现。

第二，beta 不是正式版。半价是临时的，1M 长上下文还没上线，模型卡也还没发布，安全评测细节（生物、网络安全等高风险领域据称有外部评测）要等模型卡出来再看。现在能申请到资格的，值得拿真实仓库任务去测；测的时候记两个数：任务完成率，和每个被合并的 PR 实际花了多少钱。

第三，终端 Agent 能力仍是分水岭。Terminal-Bench 差 6 个百分点，意味着长时间自主执行、多步纠错这类活儿，Grok 5 还不能无脑替代第一梯队。我的用法会是分工而不是替换：Grok 5 做批量生成和初筛，Opus 5.6 做复杂任务和终审，路由层按任务难度和预算自动分配。

## 结尾

Grok 用一代时间从「落后 30 分」追到「落后 5 分」，靠的是循环架构、全自研训练推理栈，和一整套真实工程环境。这条路别人学不来全部，但有一点所有人都能学：把模型做便宜、把每任务成本算清楚。2027 年的竞争，大概率不再是「谁的模型最强」，而是「谁的 Agent 干完一件活最划算」。

## 来源

- SpaceXSI 官方发布：[Introducing Grok 5](https://spacexsi.com/news/grok-5)
- SiliconANGLE：[SpaceXSI opens Grok 5 beta, claiming top results on SpaceX and Tesla engineering tests](https://siliconangle.com/2026/12/31/spacexsi-opens-grok-5-beta-claiming-top-results-on-spacex-and-tesla-engineering-tests/)
- AI Tools This Week：[Grok 5 beta: price, how to get access and benchmarks vs Opus 5.6](https://aitoolsthisweek.com/grok-5)
- Let's Data Science：[SpaceXSI launches Grok 5 beta for coding and engineering](https://letsdatascience.com/news/spacexsi-launches-grok-5-beta-for-coding-and-engineering-d1a277b7)
