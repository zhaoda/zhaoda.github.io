---
title: 'MiniMax M4 号称开源，权重却还在路上：open-weight 这词正在被玩坏'
date: 2026-12-07 08:40:00 +0800
tags: [AI, 大模型, 开源]
description: MiniMax M4 号称 open-weight，但仓库里只有 README、技术报告和一句“We will release the weights soon”——没有权重、没有 license。2.74T 参数的模型，4-bit 量化也要 1.4TB，就算发了也跟你的电脑没关系。
---

12 月 3 日，MiniMax 发布了新旗舰模型 M4。2.74 万亿参数、66B 激活参数、100 万 token 上下文，原生多模态 MoE，官方说法是“我们训练过的最智能的模型”。同一天，GitHub 上的 MiniMax-M4 仓库也上线了，README 开头就写着 open-weight。

然后我点开仓库看了一眼：里面只有 README、一张 benchmark 图、一份 14.6MB 的技术报告。没有权重文件，没有 LICENSE 文件，没有 Hugging Face 链接。Release Status 那一栏只有一句话：“We will release the weights soon.”

这就是这篇文章要讲的事：一个号称开源的模型，发布的当天，你什么都下载不了。

<!--more-->

## 先说清楚，M4 本身确实不弱

不黑模型本身。按 MiniMax 公布的数字，M4 的配置相当扎实：

- 总参数 2.74T，每 token 激活 66B，384 个路由专家、每 token 选 4 个，68 层全用新的 MSA2 稀疏注意力；
- 上下文 100 万 token，MSA2 让每 token 的 KV 缓存比上一代少 4 倍，MFlashKV 再把 KV 缓存大头 offload 到 SSD 上；
- 自家榜单上，M4 在 30 个 benchmark 里有 27 个压过 Kimi K3.1 Pro、DeepSeek-V4.1-Flash 和 GLM-5.3 这些开源对手；
- 服务端数字也好看：在华为 Ascend 950DT 上，单卡 1589 tokens/s，官方称吞吐是 GB300 上部署的 Kimi K3.1 的 3 倍。

MiniMax 自己在博客里也留了一句实话：“和海外最顶尖的模型相比，仍有不小的差距。”这句我给好评——至少没把自家榜单吹成世界第一。

但这些数字都有一个共同的前提：你得信它。因为权重没发出来，第三方谁也复现不了。Hacker News 的讨论里已经有人翻旧账：M2 和 M3 都被质疑过针对 benchmark 过拟合，M3 的实测表现就没达到它公布的分数。已经有用户连夜跑了 M4 的 API，对比 Kimi 后的结论是“很接近，但说 M4 明显更好，我不同意”。

## open-weight 这个词，正在被玩坏

M4 不是第一个这么干的，但它是最近一周里最典型的一个。把同一周的三件事并排放着看，差别就很清楚了：

**亚马逊 Ergo（12 月 1 日）：** 1.1 万亿参数，权重当天就能从 Hugging Face 下载，license 写得明明白白。我 12 月 3 日那篇文章写过它，Ergo 是真能拉到本地的东西。

**OpenEuroLLM Prelude 9B（12 月 2 日前后）：** Apache 2.0 协议，base 模型、训练前后的 checkpoint、中间 checkpoint、训练数据、训练代码、配置、W&B 日志、评测结果，全套放出来。这才叫开源该有的样子。

**MiniMax M4（12 月 3 日）：** 论文有了，repo 有了，权重“soon”，license 干脆没写。M3 用的还是自家定制的 minimax-community license，不是 Apache、不是 MIT；M4 连这个都没给。

Sebastian Raschka 12 月 3 日发了个统计，专门量开源模型落后闭源模型多少：拿 Artificial Analysis 的指数算，Kimi K3.1 Pro 这个开源头名，相当于 Claude Fable 5.1 在 93 天前达到的水平。开源阵营本来就落后三个月左右，这时候再把“还没发的权重”也算进开源的成绩单，数字只会越来越水。

我的判断很直接：**API 上线不等于开源，论文发布也不等于开源。** 能不能下载权重、有没有 license、能不能自己部署，这三条缺一条，“open-weight”就是个营销词。M4 目前三条全缺。

## 就算权重来了，你也跑不动

退一步说，就算几周后权重真的发了，M4 跟普通开发者的电脑也没什么关系。算一笔账就明白了，2.74T 参数：

- BF16 精度，权重 alone 就要约 5.5TB；
- FP8 约 2.7TB，大概 10 块 GB300；
- 4-bit 量化（NVFP4/Q4）约 1.4TB，大概 5 块 GB300，或者 18 块 80GB 的 H100；
- 压到 2-bit 也要约 0.7TB，仍然超过一台 512GB 的 Mac Studio。

注意 MFlashKV 救不了这个：它 offload 的是 KV 缓存，不是权重。1M 上下文的推理成本是降下来了，1.4TB 的权重还得实打实放在显存里。

所以“本地跑 M4”这个命题，对绝大多数人来说答案从一开始就是租节点、建小集群，或者干脆走 API。这不是模型的问题，是 2.74T 这个量级本身决定的。真正值得本地折腾的 MiniMax 模型，现在还是 M3——428B 总参数，4-bit 大约 214GB，一台高配 Mac Studio 或者多卡机器能 hold 住，`vllm serve "MiniMaxAI/MiniMax-M3"` 就能跑。

## 还有两个小字条款，值得你留意

第一，公开版是阉割版。MiniMax 博客里写了，M4 的网络安全能力在公开版本里被“attenuated”（削弱）了，另有一个“Cyber edition”只提供给“合规的安全研究机构”。也就是说，你将来下载到的权重，和技术报告里那些分数背后的模型，根本不是同一个。这条不写在 README 显眼处，得翻博客才看到。

第二，隐私争议。Hacker News 讨论里有人引用了一封 OpenRouter 的邮件：2026 年 7 月到 10 月期间，一位安全研究员在发给 MiniMax 模型的 prompt 里埋了唯一的测试 URL，结果在请求发出 40 到 130 小时之后，有第三方访问了这些 URL。这件事我没法独立验证，MiniMax 也没有公开回应过，但它提醒了一件事：**在权重没出来之前，你想试 M4 只能走它的 API，prompt 发过去之后会发生什么，你说了不算。** 敏感内容先别往上送，这是比 benchmark 更实在的建议。

## 那 M4 到底值不值得试？

走 API 的话，价格确实便宜：输入每百万 token 0.80 美元，输出 3.10 美元，缓存输入 0.05 美元。上线当天 Vercel AI Gateway 也同步上架了，模型名 `minimax/minimax-m4`。如果你手头有长上下文、多模态或者 Agent 类的任务，想找个比闭源旗舰便宜得多的备选，M4 的 API 值得放进候选名单里实测一下——实测，不是看榜单。

但别急着把它写进你的“开源模型清单”里。等权重真的发了、license 真的写了、第三方真的复现了分数，再改口也不迟。

## 给程序员的三条检查清单

以后再看到“open-weight”发布，先问这三个问题，答案缺一个就先别激动：

1. **权重能不能下载？** Hugging Face 或者官方直链，现在就能拉到才算。写着“soon”的，等于没发。
2. **license 是什么？** Apache 2.0、MIT 这种标准协议，和厂商自定协议完全是两回事。没写 license 的，等于没给使用权。
3. **分数是谁跑的？** 厂商自家榜单看看就好，等第三方复现、等真实用户上手跑，分数才有参考价值。

M4 这三条目前全是待定。模型本身可能很强，MSA2 和 MFlashKV 的工程也确实有东西，但“开源”这件事，MiniMax 这次只交了一半答卷。另一半，写着 soon。

## 来源

- MiniMax-M4 GitHub 仓库（README、技术报告、benchmark 图）：https://github.com/MiniMax-AI/MiniMax-M4
- MiniMax M4 发布博客：https://www.minimax.io/blog/m4
- How to Run MiniMax-M4 Locally（无权重现状、各精度显存测算、Cyber 版说明）：https://dev.to/alanwest/how-to-run-minimax-m4-locally-no-weights-yet-and-4-bit-needs-14-tb-1e5c
- MiniMax M4 arrives as an API, weights still to come：https://tsnmedia.org/minimax-m4/
- MiniMax Announces M4 Open Weight Model and Says Weights Come Soon：https://appdevelopermagazine.com/minimax-announces-m4-open-weight-model-and-says-weights-come-soon/
- MiniMax posts M4 repo for 2.74T-parameter MoE, weights pending：https://aiweekly.co/alerts/minimax-posts-m4-repo-for-274t-parameter-moe-weights-pending
- MiniMax M4: 2.74T Open Model Launches at $0.80：https://openaimaster.com/minimax-m4-launch-2026/
- AI Trending Briefing: December 3, 2026（MiniMax M4、Prelude 9B、Raschka 开源滞后统计）：https://fervorai.dev/briefings/2026-12-03-1509/
