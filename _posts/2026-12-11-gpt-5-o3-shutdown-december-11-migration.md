---
title: 今天，GPT-5 正式退役了：六个模型同时停服，你的代码可能已经在报错
date: 2026-12-11 08:38:00 +0800
tags: [AI, OpenAI, GPT-6]
description: OpenAI 今天关闭了 GPT-5、o3 等六个模型的 API，调用直接报错；换模型不是改一行名字，参数、工具调用、计费方式都得跟着改。
---

今天，2026 年 12 月 11 日，GPT-5 正式退役了。

不是降级、不是变慢，是直接停服。OpenAI 的 deprecations 页写得很清楚：Shutdown 状态的模型"no longer accepts requests through the standard API"——你的请求会收到 `404 model_not_found`，而不是一个更差的答案。如果你项目里还硬编码着 `gpt-5` 或者 `o3`，今天它就已经在报错了。

<!--more-->

## 今天停服的，是六个模型

OpenAI 在 2026 年 6 月 11 日就发了通知，整整六个月前。按它的政策，一般可用的模型至少提前六个月通知退役，时间给得够长，但架不住很多人根本没看那封邮件。

| 停服模型 | 官方替代 | 通知日期 |
| --- | --- | --- |
| gpt-5（含 gpt-5-2025-08-07） | gpt-6.2-sol | 2026-06-11 |
| gpt-5-mini | gpt-6.1-terra | 2026-06-11 |
| gpt-5-nano | gpt-6-luna | 2026-06-11 |
| gpt-5-pro | gpt-6.2-sol（reasoning.mode: pro，Responses API） | 2026-06-11 |
| o3 | gpt-6.2-sol | 2026-06-11 |
| o3-pro | gpt-6.2-sol（reasoning.mode: pro，Responses API） | 2026-06-11 |

注意两点：第一，带日期的快照版本（比如 `gpt-5-2025-08-07`）跟主 ID 同一天停，别以为锁了快照就安全；第二，微调模型跟着基础模型走——在 gpt-5 上微调的模型，今天也一起停。

GPT-5 是 2025 年 8 月 7 日发布的，o3 是 2025 年 4 月 16 日。算下来，GPT-5 在 API 上只活了一年零四个月。模型一代的寿命，正在从"年"缩到"一年出头"。

## 换模型不是改一行名字

最容易踩的坑，就是以为把 `model="gpt-5"` 改成 `model="gpt-6.2-sol"` 就完事了。OpenAI 的 GPT-6.2 迁移指南里列的改动，比换名字多得多：

**第一，参数要删。** Chat Completions 里传的 `temperature`、`top_p`、`top_logprobs`、`logprobs`，在 GPT-6.2 上要去掉。推理强度 `reasoning_effort` 也得改：GPT-5 接受 `none` 和 `minimal`，GPT-6.2 Sol 直接拒绝 `none`，最低档改成 `low`。

**第二，工具调用要换接口。** Sol 还能回 Chat Completions，但带工具调用（function calling）就不行了，必须走 Responses API。你的 Agent 如果靠工具调用干活，这行不改，换了模型名也一样报错。

**第三，Pro 模型没有同名替代。** `gpt-5-pro` 和 `o3-pro` 没有对应的新模型 ID，替代方案是同一个 `gpt-6.2-sol`，在 Responses API 里把 `reasoning.mode` 设为 `pro`。这是一个设置，不是一个模型——配置里写死模型名的人，这里最容易漏。

**第四，缓存可能悄悄变贵。** GPT-6.2 会把顶层 instructions 追加在输入后面，这部分 token 即使命中缓存也按未缓存价计费。迁移指南的建议是：把可复用的指令挪到输入开头的 developer message 里，让它重新落进缓存前缀。这个细节不改，账单上看不出报错，但每个月会多花钱。

## 账要重算：便宜的档位涨得最狠

按 OpenAI 公布的公开价算一笔账（每百万 token，输入/输出）：

| 退役模型 | 价格 | 替代模型 | 价格 | 变化 |
| --- | --- | --- | --- | --- |
| gpt-5 | $1.25 / $10 | gpt-6.2-sol | $2 / $10 | 输入 +60% |
| gpt-5-mini | $0.25 / $2 | gpt-6.1-terra | $1 / $5 | 输入 4 倍，输出 2.5 倍 |
| gpt-5-nano | $0.05 / $0.40 | gpt-6-luna | $0.10 / $0.50 | 输入翻倍，输出 +25% |
| o3 | $2 / $8 | gpt-6.2-sol | $2 / $10 | 输出 +25% |
| gpt-5-pro / o3-pro | $15–$20 / $80–$120 | gpt-6.2-sol pro 模式 | 按 Sol 价计费 | 取决于用量 |

涨得最狠的恰恰是原来最便宜的档位：mini 的输入价翻了 4 倍。之前我写过一篇，GPT-6.2 发布时 OpenAI 比的是"每任务花多少钱"而不是榜首分数——现在看，这句话的另一面是：按任务算便宜了，但按 token 算，轻量任务的单价其实涨了。如果你之前用 `gpt-5-nano` 跑海量小任务（分类、打标、抽字段），今天换成 `gpt-6-luna` 之后，先别急着全量切，跑一周账单对比一下。

## 三个容易被忽略的连带变化

**Azure 上的日期不一样。** 同一个模型 ID，在不同云上退役时间不同。Azure 上 `gpt-5` 要到 2027 年 2 月 9 日才退，比 OpenAI 晚两个月；但 `o3` 和 `o3-pro` 在 Azure 上 2026 年 11 月 19 日就已经停了，比 OpenAI 早。只盯 OpenAI 官方日期的人，在 Azure 上可能早就断了，或者还以为自己多赚了两个月。模型退役没有"全行业统一日历"，每个平台各算各的。

**Custom GPTs 今天也退役。** OpenAI 帮助中心说，Custom GPTs 从今天起在受影响的企业工作区停止运行，其他套餐随后跟进。ChatGPT 里搭的那些自定义 GPT，不是 API 的事，但同样是今天到期。

**微调自助服务 12 月 15 日关。** OpenAI 把新建自助微调任务的截止日从 2027 年 1 月 6 日提前到了 12 月 15 日，之后 Fine-tuning 标签页直接从控制台消失，历史任务状态也查不到。有微调任务在跑的，四天内处理完，导出训练记录和检查点。

再往后看一个月：2027 年 1 月 14 日，GPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini 也要停，官方替代统一指向 `gpt-6-luna`。今天这六个只是第一批。

## 我的判断：模型 ID 硬编码，是这个时代最常见的技术债

六个月通知期，按说没人应该被打个措手不及。但现实是，每次模型退役都有人当天才发现——原因几乎总是同一个：模型名写死在代码里、写死在配置里、写死在某个没人记得的定时任务里，连告警都没有。

三件事，值得今天就做：

还有一个选型上的提醒：GPT-6 这代的命名第一次把档位写进了名字——sol 是主力、terra 是中档、luna 是轻量。官方替代表基本就是按原档位一一对应：主力换 sol、mini 换 terra、nano 换 luna。但这只是"能跑起来"的对应关系，不是"最划算"的对应关系。原来用 nano 跑的任务，未必非 luna 不可；如果你的任务对延迟不敏感、批量跑，terra 的 Flex 处理可能更便宜。别照着替代表无脑映射，先按任务类型重新分一次档，再决定每个任务落在哪一档。

1. **把模型名从代码里抽出来。** 放配置、放环境变量，别让一次模型退役变成一次全仓库 grep。Agent 的系统提示词里也别写死模型名。
2. **用 API 自己监控退役。** OpenAI 的 `GET /v1/models` 和单个模型查询接口都带 `shutdown_date` 字段，写个定时任务每周扫一遍，比等邮件靠谱。邮件会淹没在收件箱里，字段不会。
3. **迁移先跑影子流量。** OpenAI 官方建议也是这个：拿有代表性的请求同时跑新旧模型，对比输出、延迟和成本，再切生产流量。今天已经停了的没法跑，但 1 月 14 日那批 GPT-4o 还来得及。

模型退役这件事，本身不是新闻——从 GPT-3.5 到 GPT-4，每一代都这么走过。真正值得记下来的是节奏：GPT-5 只活了 16 个月，GPT-6 家族 11 月 18 日才上 Bedrock，12 月 11 日就接管了 GPT-5 的位置。模型换代的速度，正在超过很多团队的迁移速度。

以后每半年，固定做一次模型退役检查。别等到 404 那天，才想起自己代码里写了什么。

## 来源

- OpenAI API Deprecations（官方退役清单与通知政策）：https://developers.openai.com/api/docs/deprecations
- OpenAI GPT-6.2 迁移指南（参数、Responses API 与缓存改动）：见 deprecations 页内链接
- The TechBag：OpenAI API: GPT-5, o3 end 11 December; GPT-4o 14 January（价格对比与迁移细节）：https://www.thetechbag.com/blog/openai-retires-gpt-5-o3-api-11-december-gpt-4o-14-january
- Reference Source：OpenAI gpt-5 and o3 shutdown, December 11, 2026（各云平台退役日期对照）：https://referencesource.org/news/openai-gpt-5-o3-shutdown-december-11-2026/
- AI Daily #14: Six OpenAI models switch off tomorrow（停服总览与 Custom GPTs）：https://theaicontroller.substack.com/p/ai-daily-14-six-openai-models-switch
