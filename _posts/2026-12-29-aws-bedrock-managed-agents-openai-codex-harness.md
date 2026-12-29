---
title: AWS 把 OpenAI 的 Codex 脚手架托管了，Agent 循环正在变成云服务
date: 2026-12-29 08:38:57 +0800
tags: [AI, Agent, AWS, OpenAI]
description: AWS 12 月 28 日推出 Bedrock Managed Agents for OpenAI 预览，把 Codex 的 Agent 循环、会话和上下文压缩做成托管服务，工具执行仍留在客户自己的算力上。
---

做 Agent 的人都知道，模型调用只是冰山一角。真正吃掉工程时间的，是模型外面那一圈：循环怎么跑、会话存哪、上下文涨爆了怎么压缩、工具调用怎么路由、中断了怎么恢复、鉴权和审计怎么接。12 月 28 日，AWS 把这一圈做成了托管服务，而且用的不是自家脚手架，是 OpenAI 的 Codex harness。

<!--more-->

## 发生了什么

AWS 12 月 28 日发布 Amazon Bedrock Managed Agents for OpenAI（简称 BMA）预览。按 AWS 官方博客的说法，BMA 在 Amazon Bedrock 上以托管能力运行 OpenAI 的 Codex harness——也就是 Codex 产品背后的那套 Agent 循环。推理和会话状态留在 Bedrock，工具执行留在客户自己控制的算力上，身份和权限沿用客户现有的 AWS 体系。

这不是两家第一次合作。PYMNTS 的报道提到，AWS 和 OpenAI 今年 4 月就宣布过 Bedrock 上架 OpenAI 最新模型、Codex 和 Managed Agents；这次是把托管 Agent 这条线正式以预览形式推出来，并给了完整的上手指南。GrowthEngineer 的整理显示，预览目前开在四个区域：us-east-1、us-east-2、us-west-2 和 ap-south-1，预览期 BMA 本身不另收费，客户只付 OpenAI 模型推理费和所用 AWS 资源的标准费用。

## 它到底托管了什么

我把官方能力表翻了一遍，托管的正是每个团队都在重复造的那套管线：

- **Agent 循环**：调模型、执行它要求的工具或命令、把结果喂回去，直到这一轮结束；
- **会话状态**：对话存在服务端，跨轮次、跨小时甚至跨天保持上下文，官方建议一个工作单元（比如一张发票、一个工单）一个会话；
- **上下文压缩**：历史太长时自动浓缩，保证长任务塞得进上下文窗口；
- **子 Agent 编排**：可选开启 `multi_agent`，把独立子任务并行拆给子 Agent 再合并；
- **工具协调**：工具调用路由到你的执行环境、本地 MCP server，或经 AgentCore gateway 走远程 MCP；
- **Skills**：自动发现带 `SKILL.md` 的技能文件夹，按需加载；
- **中途转向**：一轮跑到一半可以改方向，也可以取消。

换句话说，你提供模型选择、指令和工具，编排和会话存储不用自己建、不用自己运维。API 刻意对齐 OpenAI 的 Agents API，路径都在 `/openai/v1/` 下面，已经在用 OpenAI 模式的团队迁移成本低。区别在鉴权：不用 OpenAI API Key，改用 IAM 角色加 SigV4 签名，IAM 用户和 root 用户直接被拒，调用可以记进 CloudTrail。

## 边界划在哪：脑子托管，手脚留给你

我最在意的是执行环境的设计，因为它决定了这东西能不能进生产。BMA 给了三种选择：`none`（只对话、结构化输出或走远程 MCP 工具，不跑本地命令）、`self_hosted`（你自己的机器、容器或机群）、`aws_bedrock_agentcore`（AWS 托管的运行时，在你自己的账号里）。后两种模式下，执行环境里跑一个叫 `codex exec-server` 的小进程，它主动向外连 BMA，不需要开放任何入站端口。

这个划分很聪明：思考和记忆在云端托管，真正碰文件、碰内网、碰凭证的命令执行留在你手里。AWS 官方也把话说得很直白——Agent 的命令能触达执行环境身份能触达的一切，所以要给它专用工作区，只给任务需要的文件、凭证、网络目的地和工具，部署凭证别放进运行时。文档、网页内容和工具结果一律按不可信输入处理，防提示注入；有外部副作用的动作保留人在环。官方示例里那个查发票的 Agent 能挂起付款、能解除挂起，但不能付款，付款永远是人来点——这个分工我认为是企业 Agent 的正确姿势。

还有几个细节值得记：会话数据存在会话所在区域的 Bedrock 里，直到你删掉会话为止，默认 AWS 托管密钥加密，也可以换客户自管的 KMS 密钥；Agent 和会话永远不会自动删除，清理是你的责任；模型要用推理配置文件 ID（比如 `global.openai.gpt-5.6-luna`），不是基础模型 ID。

## 我的判断

第一，Agent 的竞争正在从模型层下沉到脚手架层。AWS 愿意在自家 Bedrock 上跑对手的 Codex harness，说明云厂商已经认清一件事：客户要的不是「我们也有个循环」，而是「我熟悉的那套循环，在我的云账号、我的 IAM、我的审计里跑」。谁的 harness 成为事实标准，谁就握着 Agent 的运行时入口。

第二，托管循环不等于托管风险。循环、会话、压缩这些无聊但要命的管线交给云厂商是对的，但执行环境的权限边界、工具白名单、人在环的闸口，仍然是你的工程责任。BMA 把三重身份拆得很清楚——调用方、会话角色、执行环境身份各自最小权限——这套拆法本身就值得抄，哪怕你不用 BMA。

第三，预览期免费别当长期价格。官方明说正式发布时定价可能变，延迟、缓存行为、每任务成本这些关键数字一个都没公布。现在适合拿它验证架构：长任务会话能不能扛住跨天续跑、items 审计记录够不够复盘、执行环境出站连接在你的网络里通不通。等正式定价出来，再算这笔账不迟。

如果团队现在就想试，我的建议是按官方路径小步验证：先用 `none` 模式跑通 API 和会话续跑，确认跨轮次上下文和 items 记录符合预期；再接一个自托管执行环境，只暴露只读工具和专用工作区，观察命令执行的审计粒度；最后才考虑把有副作用的工具经 AgentCore gateway 接进来，并且给每个动作配上人工确认。官方示例的前置条件也不轻：Python 3.12 以上、AWS CLI v2、`openai[bedrock]` 和 boto3，还要准备两套 IAM 身份。这说明 BMA 的目标用户从一开始就是有云治理体系的企业团队，而不是想五分钟跑个 demo 的个人开发者。评估时把这部分接入成本算进去，才不会被「预览免费」四个字带偏。

对我自己来说，这条新闻的信号很明确：以后评估 Agent 方案，先问循环谁跑、会话存哪、手脚在哪、审计怎么查，再谈模型强不强。模型每个月都在换，这四件事决定了系统能不能活过下个季度。

## 来源

- AWS 官方博客：[Introducing Amazon Bedrock Managed Agents for OpenAI (preview)](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)
- PYMNTS：[AWS and OpenAI Launch Managed Agents Service](https://www.pymnts.com/news/artificial-intelligence/2026/aws-and-openai-launch-managed-agents-service/)
- GrowthEngineer：[AWS opens Bedrock Managed Agents for OpenAI preview in four regions](https://growthengineer.ai/news/aws-opens-bedrock-managed-agents-for-openai-preview-in-four-regions)
