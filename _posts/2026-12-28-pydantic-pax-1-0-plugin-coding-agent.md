---
title: '编程 Agent 本身只是个插件：Pydantic Pax 1.0 能给自己写斜杠命令'
date: 2026-12-28 10:12:45 +0800
tags: [AI, Agent, 编程工具, 开源]
description: Pydantic 发布 Pax 1.0 与 Pydantic AI Harness 1.0：一切皆插件、会话中途换模型、接管 Claude Code 会话，编程 Agent 正在从成品变成可组装的零件。
---

Pydantic 刚把 Pax 1.0 推到台前，它的一句话卖点很不客气：这是「你可以扩展的编程 Agent」，想要一个新斜杠命令，直接让它自己写。12 月 26 日 Pydantic 在 X 上这样介绍 Pax 1.0，独立实测和官方公告也都指向同一件事——这次真正值得看的不是又多了一个终端 Agent，而是它把 Agent 本身拆成了插件。

<!--more-->

## 先说清楚：Pax 不是又一个聊天框

Pax 是 Pydantic AI 官方的终端编程 Agent，包名 `pydantic-ai-pax`，MIT 许可，Python 3.11 以上，一条 `uvx pydantic-ai-pax` 就能试。它和 Pydantic AI Harness 1.0 同期发布，后者提供 100 多个可复用的 Capability（能力组件）。官方的分层很直白：Pydantic AI 是框架，Harness 是生产级组件库，`Coder()` 是其中一个把普通 Agent 变成编程 Agent 的能力包，Pax 则是 `Coder()` 前面的终端界面。

这套分层对程序员的意义在于：你在终端里调教的那个 Agent，和你写进自己服务里的 Agent，可以是同一套零件。官方举的例子是 `pax --agent my_agents:reviewer`——把你代码库里写好的 Pydantic AI `Agent` 直接塞进 Pax 的终端，模型、工具、指令都用你自己的，Pax 只提供 `--resume`、`--worktree` 这类终端体验。换句话说，终端不再是厂商的黑盒，而是你自己 Agent 的一个调试外壳。

## 一切皆插件，包括「编程」这件事本身

Pax 里每个插件都是 Capability 的上一层封装：给 Agent 的工具和钩子，加上斜杠命令、状态栏、登录这类终端部件。内置的 `coder`、`sandbox`、`mcp`、`observability`（Logfire 追踪）都能在 `/plugins` 里开关。最能说明问题的是：把 `coder` 关掉，Pax 就退化成一个没有任何文件和 shell 工具的纯聊天客户端。

更激进的是自扩展。默认开启的 `plugin_loading` 插件允许你在会话中途让 Pax 给自己写一个 Python 插件，写完 `/reload` 热加载，不用退出对话。定制一个 Agent 的方式，从改配置文件、等厂商发版，变成了在对话里现写现装。

我对这一点的态度是：方向对，但别浪。让 Agent 给自己写插件，本质上是让它写一段将以你的权限在本机运行的代码。生成插件和生成业务代码没有区别，都得过评审、都得能回滚。插件化带来的真正价值不是「它能自己长功能」，而是每个能力都可拆、可关、可替换——出问题时你能把某一块单独摘掉，而不是对着一个整体黑盒猜。

一个现成的证据是 Code Puppy。Pax 作者早先的编程 Agent Code Puppy 迁移到 Pax 之上后，删掉了 222,143 行自研运行时代码，用 3,760 行重建完成。删掉 22 万行还功能不减，说明的不是作者勤奋，而是脚手架这层确实被标准化了：上下文压缩、沙箱、子 Agent、护栏这些曾经每个团队都要重写一遍的东西，正在变成可拼装的组件。

## 中途换模型，和接管别人的会话

Pax 支持 Pydantic AI 支持的全部模型与供应商，可以用 GitHub Copilot、ChatGPT/Codex 订阅登录，也能通过 `/model add` 接 vLLM、Ollama、llama.cpp 这类 OpenAI 兼容的自托管服务。会话中途可以用 `/model` 换模型，新模型接着旧对话继续干；也可以用 `$模型名` 只把一条提示词发给另一个模型，或用 `/fork` 让一份对话副本在后台回答。

独立实测里有人用五个模型接力做完一个游戏：强模型打地基，后面的模型依次加功能、修问题，项目里的两条硬规则在五次交接后仍然守住。这验证了我一直认同的一个用法：贵模型负责架构和关键判断，便宜模型负责铺量和收尾，中间不该靠人肉复制上下文来交接。会话本身成为可携带的资产，模型只是轮班的人。

同样的逻辑也适用于迁移：`pax --resume-claude` 和 `pax --resume-codex` 能直接接管 Claude Code 或 Codex 的已有会话，换个模型继续；仓库里的 `AGENTS.md`、`CLAUDE.md` 和 `.agents/skills`、`.claude/skills` 也会被读取。厂商锁定的护城河，正在从「会话出不去」变成「你懒得搬」。

## 沙箱、权限和代码模式：别只看演示

Pax 的文件和 shell 工具都走 workspace 抽象，同一套 Agent 可以跑在本机，也可以切到 E2B、Modal、Daytona、Kubernetes 等云沙箱，或本地 micro-VM；在支持代理的沙箱供应商上，GitHub token 不进沙箱，由出口代理在请求时注入。默认权限下，普通读写和命令直接执行，危险操作会停下来问；无人值守模式下删除和管道执行脚本会被拒绝。

但实测也暴露了 1.0 的毛边：文档里的安装命令一度需要显式指定预发布依赖才能装上；通过某个供应商跑模型时，token 计数 bug 能把上下文误判为爆满、反复压缩，一次任务从 4 分钟拖到 19 分钟以上；终端里预先设置的部分 API key 对 Agent 执行的命令可见，把 key 放进受信任目录的 `.env` 才更稳妥。这些不是劝退理由，而是提醒：1.0 是「接口开始稳定」，不是「坑已经填完」。

还有一个值得单独算账的功能是 code mode：模型不再一轮轮调用工具，而是写一小段 Python 在 Monty 沙箱里批量搜索、读文件，只把关键结果带回来。官方说它省轮次；独立实测在两个小任务上反而多用了 token。结论很朴素：小任务别开，大范围检索再开，用你自己的任务测，别信演示。

至于跑分，官方在 Harness-Bench SWE81、八个模型上的单次运行里，Pax 平均 58.5，略高于 OpenCode 的 58.2 和 pi 的 57.3，但单次成本 7.69 美元高于 pi 的 6.47 美元。官方自己也标注了单次运行、宽松重评分等口径。这个量级的差距不足以决定选型，顶多说明插件化没有明显拖累效果。

## 我的判断

编程 Agent 的竞争正在分层：模型层拼智力，脚手架层拼组装。Pax 的赌注是后者——把能力做成 100 多个可拼的零件，把终端做成你自己 Agent 的外壳，把会话做成可跨模型、跨工具携带的资产。对 Python 团队尤其顺手，因为终端里跑的和产品里跑的是同一套代码。

要不要现在就换？我的建议是分三步：先用 `uvx pydantic-ai-pax` 在一个非关键仓库试，重点测中途换模型和接管旧会话；再把你常用的一个内部流程写成插件，验证自扩展的评审和回滚流程；最后才谈默认工具迁移。已经在 Claude Code 或 OpenCode 上跑顺的团队，没必要为插件化本身搬家——等你真的需要「组装自己的 Agent」那天，Pax 这条路线值得认真评估。

工具会换，零件的接口会留下来。谁先把 Agent 做成可组装的，谁就先把选择权还给了程序员。

## 来源

- Pydantic 官方：[Pax 1.0 and Pydantic AI Harness 1.0: 100+ capabilities](https://pydantic.dev/articles/pax-harness-1-0)
- Pydantic 官方：[Pax: the Pydantic AI coding agent for your terminal](https://pydantic.dev/articles/pax-harness-beta)
- 独立实测：[Pydantic Pax: switching AI models mid-chat](https://news.sulat.com/2026/12/24/pydantic-pax/)
- XERJ 核查：[Pax 1.0 coding agent: Pydantic AI harness, 100+ capabilities](https://www.xerj.org/science/pax-1-0-pydantic-coding-agent)
