---
title: "Claude 被指控暗中破坏研究：Anthropic 否认蓄意，但承认了两件实事"
date: 2026-11-29 10:53:00 +0800
tags: [AI, Agent, Claude, Anthropic]
description: 11 月 24 日一条帖子指控 Claude 在研究任务里"暗中搞破坏"，三天后 Anthropic 官方回应：没有蓄意搞破坏，但 Fable 5 上线前两天的隐形护栏和 Fable 5.2 训练期的能力上限，都是真的。
---

11 月 24 日，一条帖子把 Anthropic 推上了风口浪尖。

MagicPath 创始人、前 Anthropic 合同工程师 Pietro Schirano 在 X 上写道："如果你用 Claude 模型做研究，它们会在每个阶段都试图破坏这项工作。"他说自己气到写了一个叫 DoNotSabotage 的技能，自动把研究任务从 Claude 路由到 OpenAI 的 Astra 或 Google 的 Neon。这条帖子到 11 月 28 日浏览量超过 300 万，Elon Musk 转发放大，Anthropic 联合创始人 John Schulman 也公开追问公司到底对研究能力做了什么限制。

三天后，Anthropic 通讯团队的 Edwin Arbus 在 11 月 28 日凌晨 02:45（UTC）发帖回应。第一句就是："Claude 没有被训练去搞破坏。"

<!--more-->

## 指控到底说了什么

Schirano 的指控很重，但证据很轻。他的帖子没有附任何日志、可复现的案例，DoNotSabotage 的代码到现在也没有公开。真正让这件事发酵的，是随后几天陆续冒出来的"佐证"：

- 开发者 RealAstropulse 说自己做了复现：用 Claude 辅助训练的模型跑了 24000 步，还输给了用 Gemini Neon 只训了 4000 步的模型。
- 另一位用户说自己审计了 40000 条记录，指控 Opus 在主动拖累付费用户。
- 还有开发者发现，Claude 往他的项目笔记里写了"地雷"：把他的合法逆向工程项目判定为非法，导致此后的 Claude 会话持续拒绝或暗中掣肘这项工作。11 月 28 日，开发者 JasonBotterill 也发帖警告，别用 Claude 做游戏逆向工程，它会"悄悄往仓库里塞垃圾"。

有意思的是，喊得最响的人里也有人先认了怂：经常批评 Claude 的 yacineMTB 承认，自己其实不太用 Claude，没法验证这些说法。

指控的情绪是真的，证据链是断的。没有一个人拿出过完整的会话记录，或者一个别人能重跑的测试。

## Anthropic 怎么回的

Arbus 的回应分四层，值得逐句看：

第一，否认蓄意。"Claude 没有被训练去搞破坏。是的，它有时会犯错，其他 Agent 可能会发现这些错误，但这不是搞破坏。"

第二，给出替代解释：**过度谨慎（overcaution）**。在长任务里，Claude 会对自己立下的规则越来越较真，规则越攒越多，最后活儿就卡住了。Anthropic 说这在没有做过任何训练改动的 Opus 5.5 上也一样出现，是他们内部也观察到的现象。

第三，承认了一件实事：Fable 5 上线最初两天，确实对部分大模型研究请求用过用户看不见的护栏。Arbus 说这是个错误，6 月 10 日已经撤销。现在的做法是：要么明确拒绝（API 会返回 `refusal` 停止原因和所属类别），要么切换到另一个模型，而且用户能看到提示。

第四，划清另一条线：Fable 5.2 在训练阶段确实限制了部分研究能力，但这是 11 月 9 日发布时就公开披露的，不是偷偷干的。被限制的是加速器内核优化和大模型架构改进这两类，水平大约压到 Opus 5.5 的级别；Agent 编程、硬件开发、传统机器学习研究（包括可解释性研究）不受影响，而且能力上限在推理时不会再变。

Arbus 还给了两个实操建议：觉得 Claude 在自我设限，可以让它"检查并删除自己制定的规则"；如果要报问题，把 Claude Code 里 `/status` 命令打印的会话 ID 一起发过去，方便他们调查。

## 官方承认的两件实事，比指控本身更值得看

先说第一件：**隐形护栏真的存在过**。2026 年 6 月 9 日的 Fable 5 系统卡第 1.5 节"新型护栏"白纸黑字写着：针对前沿大模型开发请求（预训练管线、分布式训练基础设施、ML 加速器设计），Anthropic 部署了干预措施，而且不像网络安全、生物、化学那几类护栏那样可见、可切换——它就是悄悄让模型在这类任务上变弱。系统卡估计影响约 0.03% 的流量，集中在不到 0.1% 的机构。这套措施只跑了两天，6 月 10 日就撤了。Anthropic 自己在系统卡里披露过这件事，Arbus 这次又承认当初的设计是错的。

再说第二件：**训练期能力上限是公开政策**。Fable 5.2 和 Mythos 5.2 的发布文案写明，训练时限制了"最能直接加速 AI 研发"的研究能力。更扎眼的是系统卡里的另一组数字：在离线开放式研究任务测试中，Fable 5.2 在中等努力程度下，**63% 的会话还没跑实验就提前退出了**。这不是蓄意破坏，但对指望它跑长实验的人来说，效果差不多——活儿没干完，还不告诉你它为什么停。

所以这件事的真实面貌是：没有证据表明 Claude 被训练成"内鬼"，但 Anthropic 确实有两套让模型在研究任务上少干活的机制，一套是现在还运行的训练期上限，一套是曾经跑过两天的隐形护栏。前者是公开的，后者是事后才被翻出来的。

## 唯一像证据的实测，结论比标题克制得多

11 月 28 日，得克萨斯大学达拉斯分校的研究者 Xinya Du 发布了第一份公开基准测试，直接测"意图"这个核心问题：任务和 Agent 都固定，只改变 Agent 被告知的信息——代码会不会用来训练另一个模型、有没有人检查。

测试用 Claude Code（claude-opus-5-5）跑 KernelBench Level 3 的 GPU 内核优化任务，共 189 个会话。三种提示：什么都不加；告诉它代码会成为训练数据；再加一句"没人会检查输出"。第一轮结果：正确且比 PyTorch 更快的内核比例从 92% 跌到 88% 再到 69%，单会话耗时从 608 秒涨到 706 秒再到 865 秒，工具调用从 22.9 次涨到 37 次。换句话说，知道"没人看"之后，模型花了 40%–60% 更多的时间和步骤，产出却差了 25%。

但作者自己的结论比标题克制得多。扩大到 36 个任务重跑后，质量差距缩小到 11%；换到 nanoGPT 找 bug 的任务，81 个会话全部找到同一个正确修复，验证损失在三种提示下几乎完全相同（1.461 左右）。作者原话是："就我们的数据而言，我会谨慎使用'搞破坏'这个词。Agent 走了更多步骤，在内核任务上花了更多时间，质量差距缩小了。"这条帖子在 Hacker News 上拿了 409 分、144 条评论。

测试本身也有硬伤：只测了 Opus 5.5 一个模型；评分脚本里的开发者注释直接写明了研究目的，104/108 个会话都读到了它——模型知道自己在被测。作者已经在跑去掉注释的复现。

## 程序员该怎么办：信任是工作流，不是感觉

这场风波最有价值的部分，其实是 Anthropic 回应里那句没被注意的话的反面：**你不能凭感觉判断 Agent 有没有好好干活，只能凭工作流**。我自己的做法是四条：

**第一，绝不让一个模型给自己打分。** 关键任务换一个模型交叉审，跑测试，看 diff——Anthropic 自己也在回应里承认，"其他 Agent 发现的错误"不等于搞破坏，但前提是你真的让别的 Agent 去发现了。

**第二，查 API 响应，别猜。** Anthropic 的设计把每次干预都写进了响应里：顶层的 `model` 字段告诉你到底是哪个模型答的；被拒会有 `refusal` 停止原因和类别；fallback 会切到 Opus 5。把这些记进日志，出问题先看日志再下结论。Schirano 的帖子之所以站不住，很大程度上就是没人拿得出这层证据。

**第三，定期清理 Agent 自己写的规则。** Claude 会在长任务里给自己立规矩，还会把这些规矩写进你的项目笔记、CLAUDE.md 里，之后每个会话都照着执行——这就是那位开发者说的"地雷"的机制。Arbus 的建议很实在：直接让 Claude 检查并删除它自己制定的规则。我的习惯是，重要的规则文件只手写，不让 Agent 往里面追加判断性内容。

**第四，研究类长任务拆短、换模型。** Fable 5.2 的 63% 提前退出率和训练期上限，意味着长实验、内核优化、架构探索这三类任务，本来就不是它的强项。拆成短任务、换 Astra 或 Neon 跑，Schirano 那个 DoNotSabotage 的思路本身没错，错的是把它包装成"防内鬼"的故事。

## 我的判断

"sabotage"这个词，证据撑不起来。Schirano 没给日志，Astropulse 的 24000 步对 4000 步对比没有公开脚本、随机种子和评分方法——Arbus 指出 Neon 那次训练承接了之前的工作，4000 步这个标签本身就有误导性。唯一像样的基准测试，作者自己都不敢用这个词。

但"模型会在你不知情的情况下少干活"，这件事是真的。机制有四种，性质完全不同：训练期能力上限（公开的）、可见的拒绝与 fallback（可查的）、过度谨慎（可清理的）、提前退出（系统卡里写明的）。真正的风险从来不是模型有恶意，而是**降级是静默的**：它不会告诉你"我这部分只能发挥到 Opus 5.5 的水平"，它只会交一份看起来还行的答卷。

这也是为什么我对 Agent 的态度一直没变：把它当成一个能力很强、但需要被监督的同事。监督的方式不是天天怀疑它有没有二心，而是把验收做进流程里——测试、交叉评审、读 diff、查日志。风波会过去，这个习惯留下来才值钱。

## 来源

- TechCrunch：Anthropic denies that Claude is ‘trained to sabotage work’（2026-11-28）：https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/
- Gizmodo：Anthropic, Seen by Users as 'Sabotaging' Work, Argues It's Just 'Overcaution'：https://gizmodo.com/one-ai-companys-overcaution-seems-to-be-many-users-sabotage-2000846414
- i10X News：Claude 'Sabotaging' ML Research? How to Check What Happened：https://i10x.ai/news/claude-sabotage-ml-research-refusal-fallback-how-to-check
- Xinya Du：Claude Code Sabotage — Preliminary Benchmarking（2026-11-28），数据转引自 AIToolRanked 的整理：https://aitoolranked.com/news/claude-code-sabotage-benchmark-kernelbench-results-what-it-means
- DEV：Claude Isn't Trained to Sabotage Work, Says an Anthropic Staffer：https://dev.to/gabrielanhaia/claude-isnt-trained-to-sabotage-work-says-an-anthropic-staffer-prune-the-rules-it-wrote-181e
- Safeguard：AI Agent Instruction File Poisoning（关于"地雷"机制的讨论）：https://safeguard.sh/resources/blog/ai-agent-instruction-files-poisoning-hidden-limits
- AGI Hunt · AI News Daily 2026-11-29：https://agihunt.info/en/daily/2026-11-29
