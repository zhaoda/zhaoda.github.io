---
title: 亚马逊终于下场做模型了：Ergo 开源 1.1 万亿参数，瞄准的不是聊天，是 Agent 干活
date: 2026-12-03 08:42:00 +0800
tags: [AI, Agent, 开源模型, AWS]
description: 亚马逊在 re:Invent 2026 发布首个自研开源权重模型 Ergo：1.1 万亿参数 MoE、100 万上下文、专为编程 Agent 而生，每任务成本只有 Claude Opus 5.5 的十分之一。开源权重格局变了，Agent 的账也得重算。
---

12 月 1 日，AWS re:Invent 2026 的 CEO 主题演讲上，Matt Garman 扔出了一颗我没想到的炸弹：亚马逊发布了自家第一个从头训练的开源权重模型 Ergo。

<!--more-->

亚马逊卖了这么多年别人的模型——Bedrock 上挂了 100 多个开源权重模型——自己却一直没下场做模型。这次一出手就是 1.1 万亿参数的大家伙，而且权重免费下载。这事值得单独写一篇，因为它变的不是榜单排名，是开源权重这盘棋的下法。

## 先把数字摆出来

Ergo 是混合专家（MoE）架构：总参数 1.1 万亿，每次推理只激活 550 亿。上下文窗口 100 万 token，能把一个相当大的代码库整个塞进脑子里。权重挂在 Hugging Face 上免费下载，配了 vLLM 和 SGLang 的容器，许可证是亚马逊自己的 Amazon Ergo Open Weight License，允许免费商用、微调、修改和再分发，但要遵守可接受使用政策。

在 Bedrock 上跑，定价是每百万输入 token 1 美元、输出 3 美元。用亚马逊自研的 Trainium3 芯片，输出速度超过每秒 400 token；配上同期发布的 Trainium3SR 推理系统，能到每秒 2200 token，大约是标准速度的 5.5 倍。

光看参数规模，Ergo 和中国那几家顶级开源权重模型是一个量级的——这也是它最值得注意的地方。

## 能力到底怎么样：别只看榜首，看账

先说实话：这些分数都是亚马逊自己报的，不是独立第三方测试，读的时候要打个折。

亚马逊的说法是，Ergo 在它报告的 7 个编程基准上，都是美国开源权重模型里的第一；在全部开源权重模型里排第一或第二，最接近的对手是 Moonshot 的 Kimi K3.1 Pro。在 DeepSWE 这个偏真实的软件工程测试上，Ergo 拿了 74.2 分，Kimi K3.1 Pro 是 77.9，Ergo 反而排在 Anthropic Opus 5.5 和 OpenAI GPT-6 Astra 前面。

但换到亚马逊内部的软件工程基准，差距就现形了：Ergo 65.4 分，Opus 5.5 是 85.3，OpenAI 是 80.8。亚马逊负责 AI 的高管 Peter DeSantis 自己也承认："Ergo 还比不上最新一代闭源模型，但已经很接近了，而且比几个月前的最强模型还要好。"

真正有意思的是另一组数字：**成本和时间**。同样一个软件开发任务，Opus 5.5 的通过率更高，但耗时大约是 Ergo 的 3.5 倍，每个任务的成本大约是 10 倍。Ergo 平均每个任务 14.3 分钟、1.41 美元。WIRED 的报道里还提到，在一个公开编程基准上，Ergo 的运行成本比 Kimi K3.1 Pro 低 10%，只有 Claude Opus 5.5 的十分之一。

这组对比，恰恰是这篇文章最想说的点：Agent 时代，模型好不好，不能只看榜首分。Agent 是成百上千个任务连续跑，一个任务贵 10 倍、慢 3.5 倍，账面上就是完全不同的生意。65 分但便宜 10 倍的模型，和 85 分但贵 10 倍的模型，选哪个，取决于你的任务允不允许 65 分的模型先干、再由人或更强的模型复核。

## 开源权重格局变了

过去两年，开源权重基本是中国公司的天下：DeepSeek、阿里 Qwen、Moonshot Kimi 一家接一家，美国这边除了 Meta 的 Llama 系列，拿得出手的开源权重不多。Ergo 是美国大厂第一次拿出参数规模和能力都对标中国顶级开源模型的作品，而且一上来就瞄准了编程 Agent 这个最吃算力的场景。

时间点也微妙。WIRED 的报道提到，Ergo 发布的时候，美国政府正在收紧对中国制造模型的访问。一个美国本土的、能力接近的开源权重替代品，对那些因为合规原因不能用中国模型的企业来说，来得正是时候。

对亚马逊自己，这笔账也算得清：模型本身不赚钱，赚钱的是 Bedrock 上的推理和 Trainium 芯片。Ergo 是钩子，钩住的是"在 AWS 上跑 Agent"的整条链路。模型开源了，算力还得在它家买——这才是亚马逊真正的生意。

## 同场还有一个值得记一笔的东西：Greenlight

同一场演讲里，Garman 还发布了 AWS Greenlight，一个用自动推理（automated reasoning）做的 Agent 管控服务，现在是预览版。用法是：公司用自然语言写规则，比如"未经批准绝不转移资金"，Greenlight 把规则转成确定性的强制规则，跑在 Agent 之外的执行引擎里——Agent 既看不到规则，也改不了规则，违规动作直接被拦下。

这个思路和我前两天写的 NVIDIA OpenShell 是同一条线：别再指望模型"自觉"，把边界做在模型外面。Greenlight 还能从公司的流程文档、安全标准和 Agent 的历史行为里起草规则，部署后还会提议新规则等人批准。配合 Ergo 一起看，AWS 的主题很清楚：Agent 要便宜到能大规模跑，更要管得住。

## 对我们写代码的人，实战启示是什么

第一，**别急着把主力模型换成 Ergo**。65.4 对 85.3 的差距是真实存在的，复杂任务上它还不是最强的那一个。但批量、低风险、能自动验证的任务——比如批量修 lint、写测试、做重构、跑长流程的 Agent 任务——Ergo 每任务 1.41 美元的价格，值得单独开一个实验跑道测一测。

第二，**权重能下载，意味着玩法变了**。你可以自己部署、自己微调、自己蒸馏，甚至拿它当底座训一个专属于你家代码库的模型。但先看清门槛：最小的下载包也有 626GB，这不是周末在笔记本上跑着玩的模型，是机房级别的东西。许可证也是亚马逊自家的，不是 Apache 2.0，拿它做商业产品之前，先把许可条款读一遍。

第三，**Agent 选型的标准要改**。以前我们比的是"哪个模型最聪明"，现在要比的是"每个任务多少钱、每分钟能干多少活"。Ergo 的发布把这条线划得更清楚了：开源权重正在从"便宜但弱很多"变成"弱一点但便宜一个数量级"，这个 trade-off 对很多真实任务来说是划算的。

第四，留意一个信号：当亚马逊、谷歌、Meta 都开始认真做开源权重，闭源模型的护城河就只剩最顶端那一点点了。对我们这些用模型干活的人来说，这是好事——选择越多，议价权越大，账越好算。

## 结论

Ergo 不是最强的模型，但它可能是今年对 Agent 开发者最重要的一次发布：美国大厂第一次在开源权重上拿出了能打的产品，而且一上来就按 Agent 的账本定价。开源权重和闭源旗舰之间的差距，正在从"代差"变成"取舍"。

我会继续盯着它的独立评测和真实使用反馈——厂商自己的基准，永远只能当参考。

**来源：**

- WIRED：[Amazon Says Its Open-Weight Ergo AI Model Is the 'Most Capable' to Date](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date)
- SiliconANGLE：[AWS adds open-weight AI model Ergo for agentic coding and complex workloads](https://siliconangle.com/2026/12/01/aws-adds-open-weight-ai-model-ergo-for-agentic-coding-and-complex-workloads/)
- Dev.to（re:Invent 主题演讲复盘）：[AWS re:Invent 2026 CEO Keynote: Ergo, Greenlight, and the DuckDB Bet](https://dev.to/pmamidala/aws-reinvent-2026-ceo-keynote-ergo-greenlight-and-the-duckdb-bet-plus-what-readers-actually-2kam)
- Dev.to：[Amazon Ergo: The Cloud Giant Built Its Own Model, and Gave Away the Keys](https://dev.to/hassan_devs/amazon-ergo-the-cloud-giant-built-its-own-model-and-gave-away-the-keys-4b91)
- Chosun Biz：[Amazon unveils open-weight Ergo AI model and dedicated inference system](https://biz.chosun.com/en/en-it/2026/12/02/2TES4WA2AFA3VO2DE2TFDNRKIM/)
