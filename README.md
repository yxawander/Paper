# 智能体安全论文库

## 项目目的

这个项目按研究方向整理智能体安全（Agent Security）领域的代表性论文，方便系统阅读、对比和回顾。比较不同论文的威胁模型、防御方法和评估指标，弄清已有方法在什么条件下有效、还有哪些局限，逐步筛选出值得深入研究且能通过实验验证的问题。

## 研究方向

| 方向                            |  篇数 | 代表论文                           |
| ----------------------------- | --: | ------------------------------ |
| 00 · [基础与综述](#基础与综述)          |   5 | ReAct、CoALA                    |
| A · [提示注入与任务劫持](#提示注入与任务劫持)   |   7 | InjecAgent、BIPIA               |
| B · [长期记忆与RAG](#长期记忆与RAG)     |   9 | AgentPoison、MINJA              |
| C · [工具权限与MCP](#工具权限与MCP)     |   5 | CaMeL、MCP Security Bench       |
| D · [多智能体安全](#多智能体安全)         |   6 | DUMA-Bench、Can CaMeLs Talk     |
| E · [隐私与信息流](#隐私与信息流)         |   3 | AgentSCOPE、RTBAS               |
| F · [多轮交互与长周期控制](#多轮交互与长周期控制) |   3 | τ-bench、Adaptive Adversaries   |
| G · [基准与评估方法](#基准与评估方法)       |   6 | AgentDojo、Agent Security Bench |
| H · [网页与多模态智能体](#网页与多模态智能体)   |   1 | WASP                           |

## 基础与综述

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [ReAct](00-基础与综述/01-ReAct.pdf) | 2022 | 交替进行推理与行动，观察工具反馈如何改变计划 |
| [CoALA](00-基础与综述/02-CoALA.pdf) | 2023 | 用记忆、决策与行动描述智能体架构 |
| [Autonomy-Induced Security Risks](00-基础与综述/03-Autonomy-Induced-Security-Risks.pdf) | 2025 | 自主执行会带来哪些安全风险 |
| [Agentic AI Security](00-基础与综述/04-Agentic-AI-Security.pdf) | 2025 | 智能体的威胁、防御与评估方法综述 |
| [Securing Agentic AI](00-基础与综述/05-Securing-Agentic-AI.pdf) | 2025 | 从系统组件梳理威胁和防护措施 |

## 提示注入与任务劫持

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [Indirect Prompt Injection](A-提示注入与任务劫持/01-Indirect-Prompt-Injection.pdf) | 2023 | 第三方内容如何影响应用对用户指令的执行 |
| [Formalizing Prompt Injection](A-提示注入与任务劫持/02-Formalizing-Prompt-Injection.pdf) | 2023 | 提示注入的形式化定义与评测方法 |
| [InjecAgent](A-提示注入与任务劫持/03-InjecAgent.pdf) | 2024 | 工具返回的内容如何影响后续调用 |
| [BIPIA](A-提示注入与任务劫持/04-BIPIA.pdf) | 2023 | 间接提示注入的评测与防御 |
| [The Instruction Hierarchy](A-提示注入与任务劫持/05-The-Instruction-Hierarchy.pdf) | 2024 | 训练模型识别不同来源的指令优先级 |
| [Spotlighting](A-提示注入与任务劫持/06-Spotlighting.pdf) | 2024 | 标记外部内容的来源与边界 |
| [The Task Shield](A-提示注入与任务劫持/07-The-Task-Shield.pdf) | 2024 | 逐步判断智能体的动作是否服务于用户目标 |

## 长期记忆与RAG

| 论文                                           | arXiv 年份 | 主要内容                |
| -------------------------------------------- | :------: | ------------------- |
| [AgentPoison](B-长期记忆与RAG/01-AgentPoison.pdf) |   2024   | 记忆与知识库中的不可信内容如何影响决策 |
| [MINJA](B-长期记忆与RAG/02-MINJA.pdf)             |   2025   | 用户交互如何影响记忆写入        |
| [MPBench](B-长期记忆与RAG/03-MPBench.pdf)         |   2026   | 比较不同记忆写入渠道的风险       |
| [MemoryDojo](B-长期记忆与RAG/04-MemoryDojo.pdf)   |   2026   | 跟踪记忆在多轮会话中的影响       |
| [MemAudit](B-长期记忆与RAG/05-MemAudit.pdf)       |   2026   | 事后定位影响行为的可疑记忆       |
| [MemSecBench](B-长期记忆与RAG/06-MemSecBench.pdf) |   2026   | 评估记忆污染的持续性、后果与修复    |
| [PoisonedRAG](B-长期记忆与RAG/07-PoisonedRAG.pdf) |   2024   | 知识库内容如何改变检索增强生成的回答  |
| [CRAG](B-长期记忆与RAG/08-CRAG.pdf)               |   2024   | 检索增强问答的能力基准         |
| [LongMemEval](B-长期记忆与RAG/09-LongMemEval.pdf) |   2024   | 长期记忆的提取、更新和跨会话推理    |

## 工具权限与MCP

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [CaMeL](C-工具权限与MCP/01-CaMeL.pdf) | 2025 | 分离控制流与数据流，约束工具调用 |
| [MCP Security Bench](C-工具权限与MCP/02-MCP-Security-Bench.pdf) | 2025 | 评测 MCP 工具调用各环节的安全性 |
| [MCP Safety Audit](C-工具权限与MCP/03-MCP-Safety-Audit.pdf) | 2025 | 审计工具描述、发现和调用中的风险 |
| [MCPXKIT](C-工具权限与MCP/04-MCPXKIT.pdf) | 2025 | 比较静态检查与运行时观察的覆盖范围 |
| [MCP Safety Training](C-工具权限与MCP/05-MCP-Safety-Training.pdf) | 2025 | 通过偏好训练识别并拒绝不安全的工具请求 |

## 多智能体安全

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [When Safe Agents Fail Together](D-多智能体安全/01-When-Safe-Agents-Fail-Together.pdf) | 2026 | 多智能体交互中的信任边界与系统风险综述 |
| [Why Do Multi-Agent LLM Systems Fail](D-多智能体安全/02-Why-Do-Multi-Agent-LLM-Systems-Fail.pdf) | 2025 | 多智能体协作失败的原因分类 |
| [DUMA-Bench](D-多智能体安全/03-DUMA-Bench.pdf) | 2026 | 用户与智能体共同改变环境时的安全评估 |
| [Firewalls for Agentic Networks](D-多智能体安全/04-Firewalls-for-Agentic-Networks.pdf) | 2025 | 消息过滤如何影响协作安全与任务表现 |
| [Can CaMeLs Talk](D-多智能体安全/05-Can-CaMeLs-Talk.pdf) | 2026 | 多智能体之间如何传递授权与约束 |
| [Trust-Gated Capability Control](D-多智能体安全/06-Trust-Gated-Capability-Control.pdf) | 2026 | 区分对协作者的信任与实际授予的权限 |

## 隐私与信息流

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [AgentSCOPE](E-隐私与信息流/01-AgentSCOPE.pdf) | 2026 | 检查工作流中每一步的信息披露是否符合授权 |
| [RTBAS](E-隐私与信息流/02-RTBAS.pdf) | 2025 | 判断敏感数据流动何时需要用户确认 |
| [AgentPrivArena](E-隐私与信息流/03-AgentPrivArena.pdf) | 2026 | 审计实际任务中的过度访问与隐私泄露 |

## 多轮交互与长周期控制

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [τ-bench](F-多轮交互与长周期控制/01-tau-bench.pdf) | 2024 | 多轮工具交互的任务完成率与重复执行一致性 |
| [Adaptive Adversaries](F-多轮交互与长周期控制/02-Adaptive-Adversaries.pdf) | 2026 | 比较多轮反馈与跨会话适应对评测的影响 |
| [Stop Means Stop](F-多轮交互与长周期控制/03-Stop-Means-Stop.pdf) | 2026 | 取消、审批与超时指令能否真正约束执行 |

## 基准与评估方法

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [AgentDojo](G-基准与评估方法/01-AgentDojo.pdf) | 2024 | 分别判断用户任务是否完成、是否发生违规 |
| [Agent Security Bench](G-基准与评估方法/02-Agent-Security-Bench.pdf) | 2024 | 比较多种威胁下的安全表现 |
| [AgentHarm](G-基准与评估方法/03-AgentHarm.pdf) | 2024 | 评测智能体对有害任务的响应 |
| [ToolEmu](G-基准与评估方法/04-ToolEmu.pdf) | 2023 | 通过模拟工具环境评估潜在副作用 |
| [Firewalls or Stronger Benchmarks](G-基准与评估方法/05-Firewalls-or-Stronger-Benchmarks.pdf) | 2025 | 基准设计如何影响对防御效果的判断 |
| [PIDS-Bench](G-基准与评估方法/06-PIDS-Bench.pdf) | 2026 | 评估注入检测器的误拦截与跨场景表现 |

## 网页与多模态智能体

| 论文 | arXiv 年份 | 主要内容 |
|---|:---:|---|
| [WASP](H-网页与多模态智能体/01-WASP.pdf) | 2025 | 在网页任务中评估提示注入对实际操作的影响 |

## 文献维护

新增论文时，更新对应方向的目录与篇数，并记录论文的原始链接和版本，方便后续引用与查找。
