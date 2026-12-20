---
title: 'Anthropic 开源 Rattle：AI 写的代码，第一次要自己交证明'
date: 2026-12-20 08:38:30 +0800
tags: [AI, Agent, 编程语言, 形式化验证]
description: Anthropic 悄悄开源 Rattle，一门类 Rust 语言，要求程序连同机器可检的证明一起交付，证明一路管到 x86 可执行文件字节；它不能上生产，但它指的路值得每个用 Agent 写代码的人看懂。
---

12 月 17 日，Anthropic 在 GitHub 上悄悄放出一个新仓库 `anthropics/rattle`，没有发布会，没有博客。第一行字先泼冷水：研究预览，不维护，不接受贡献。往下翻才发现，这可能是今年对「AI 写代码」这件事最激进的一次回答——它不是又一个编程 Agent，而是一门新语言：Rattle。

它的主张一句话能说清：以后模型写代码，不能只交代码，还得交证明。证明由机器检查，一路管到最终跑在处理器上的 x86 可执行文件字节。过不了证明，编译就别想过。

<!--more-->

## 为什么是现在：评审已经跟不上生成了

我这两年写过好几次同一个判断：Agent 把代码产量抬上去了，瓶颈挪到了评审。生成一行代码只要几秒，人认真看一行、想清楚它在边界条件下会不会炸，要慢得多。量一上来，评审要么变成橡皮图章，要么把交付堵死。

Rattle 的 README 把动机写得很直白：当大模型写了大部分代码时，程序的形式化验证是让软件还能正确、安全地开发下去的关键技术。注意它的分工设计——不是让人去写证明，而是让越来越强的模型去写代码、写契约、写证明，再由一个不信任模型的检查器来裁决。仓库里甚至附了两个 Agent Skills 格式的技能文件，专门教 AI 工具怎么写 Rattle 代码和证明。

这个思路我很认同。过去形式化验证贵，贵在人写证明比写代码还慢。模型把「写」这件事的成本打下来之后，账就反过来了：生成可以随便试错，检查必须严格、机械、不讲情面。Agent 时代真正稀缺的不是生成能力，是可信的验收。

## Rattle 到底长什么样

Rattle 借了 Rust 的语法、类型系统和所有权/借用设计，熟悉 Rust 的人上手门槛不高。区别在函数可以带契约：`requires` 写清调用前必须满足什么，`ensures` 写清返回时保证什么，契约用同仓库的证明助手 AnTT 来写和检查。

README 里有个例子很能说明问题：一个 `Vec` 访问器可以不做边界检查——不是因为它勇敢，而是因为每个调用方都必须先证明下标在范围内。运行时检查被提前成了编译期证明，省掉的不只是几个周期，是「这段代码到底安不安全」这个问题的含糊地带。

编译链条是这样走的：契约被提升为对中间表示 MIR 的证明义务，MIR 有完整的形式语义；然后后端把 MIR 降到 x86-64 Linux 可执行文件，每个后端都必须证明自己保持了原程序的语义。仓库里还有第三块：一个 x86 处理器和 Linux 进程的形式模型，用 Lean 和 AnTT 各写了一遍，模型上能把 Linux 启动到 shell，GCC、Python、nginx 甚至 Doom 都能在上面跑。

演示也不是玩具。一个经验证的 zlib：先用约 500 行 Rattle 写一份参考解码器当规格真源，再给三份实现——包括一份带手写内联 AVX-512 汇编的——全部证明满足同一份规格。Anthropic 说它整文件解压在初步基准里约是 libdeflate 的 1.5 倍。还有一个从物理公式一路证明到浮点、SIMD 和多线程的光线追踪器。AnTT 里还把 Lean 的 Mathlib 几乎整库翻译并检查了一遍：230,940 条定理，只剩 88 条没搬过去。

这组演示想证明的不是「我们很强」，而是「验证不必等于慢和弱」。如果证明过的代码还能跑赢没证明过的，形式化验证就从学术洁癖变成了工程选项。

## 冷水也要喝足：证明在哪里停下

Rattle 最值得学的地方，恰恰是它把自己的边界写得比宣传还清楚。仓库里的威胁模型文件逐项交代了信任链在哪里断开：

- 证明终点是 x86 和 Linux 的形式模型，模型与真实硬件是否一致，是测出来的，不是证明出来的；它还假设处理器和内核没 bug。
- 从源码到 MIR 的前端是「受信任」的，没有被证明——前端要是把你的代码降错了，证明证的就是另一个程序。
- AnTT 的内核是新的，没经过安全审计；Rattle 和 AnTT 都有已知漏洞。Anthropic 原话：不要用于生产。
- 只支持 x86-64 Linux、不用 glibc，没有包管理器；想自己编译引导，构建说明要 32 GiB 内存、12 核跑四到六个小时。

发布第二天就有人在它「已验证的解析器」里找到三个 bug——解析器确实和规格一致，但规格本身在几个边角上写偏了，于是一些合理的程序被误拒。这件事不是打脸，恰恰是全篇最重要的一课：**证明保证代码符合规格，不保证规格就是你想要的。** 规格写错，证明越严谨，错得越理直气壮。

## 对今天写代码的人意味着什么

Rattle 本身大概率不会成为你下个项目用的语言：不维护、没审计、目标平台只有一个。但它把方向标得很清楚，我建议这样落地理解：

第一，把验收从「人读代码」往「机器查证据」挪。哪怕不用形式化验证，给 Agent 的任务附上可执行的规格——契约、属性测试、不变量检查——让它交代码的同时交证据，评审就从逐行读变成查规格写得对不对。人的注意力应该花在规格上，那才是判断所在。

第二，警惕「测试全绿」冒充「证明」。测试是抽样，证明是全称；两者之间隔着所有你没想到的输入。关键路径——钱、权限、数据完整性——值得用更强的手段，哪怕只是把不变量写成断言并让 Agent 去攻它。

第三，记住规格是新的瓶颈。Rattle 解析器那三个 bug 说明，未来出事的地方会从实现挪到规格。谁写规格、规格怎么评审、规格和真实意图怎么对齐，会变成 Agent 工程里最值钱的技能。

Anthropic 这次没有卖产品，它把一个研究工件扔出来，还明说可能不再往下做。但我认为这一步的分量不亚于任何一次模型发布：当所有人都在比谁的 Agent 写得快时，它在问——写出来的东西，凭什么信？

这个问题，迟早每个团队都要回答。早想，早占便宜。

## 来源

- [Anthropic open-sources Rattle, a language that proves code correct to x86（Growth Engineer，2026-12-19）](https://growthengineer.ai/news/anthropic-open-sources-rattle-a-language-that-proves-code-correct-down-to-x86)
- [Anthropic Rattle: Verified Rust-Like Language Explained（explainx.ai，2026-12-19）](https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026)
- [Anthropic Releases Rattle, a Verified Rust-Like Language（KivoRent News，2026-12-19）](https://kivorent.news/stories/anthropic-rattle-verified-rust-like-language)
- [Anthropic Rattle Language Launches, Three Parser Bugs Found（i10X News，2026-12-19）](https://i10x.ai/news/anthropic-rattle-verified-programming-language-three-parser-bugs)
- [Rattle, Anthropic's programming language: what it is, how to try（SmarterThanUs，2026-12-19）](https://smarterthanus.ai/anthropic-rattle-language-verified-code-how-to-try/)
