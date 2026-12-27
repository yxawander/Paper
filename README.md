# 智能体安全论文库 · Agent Security Research

最后一次整库核对：2026-12-27。**目标：建立研究判断力，筛选有真实问题和可靠证据的工作，而非收集尽可能多的 PDF。**

本库有 **65 条唯一文献**（原有 45 篇通过仓库文件 SHA-256 与原下载记录一致性核验；本轮新增 20 篇在原始出版页/作者页核对、下载并验证 PDF 首页题名。其中 9 篇新增 PDF 的公开再分发许可已核实，11 篇仅链接作者/出版社原文）。原有 45 个 PDF 的相对路径不变，以减少对已有 Obsidian 笔记和同步的影响。

## 先读这里：11 篇全局必读
这不是排行榜；优先放最有代表性的威胁模型、端到端评估和系统防御。先建立共性，再根据方向精读。

| 顺序 | 论文 | 发表依据 | 为什么读 |
|---:|---|---|---|
| 1 | [SoK Agentic AI](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_kim-juhee-agentic.pdf) | [USENIX Security 2026](https://www.usenix.org/conference/usenixsecurity26/presentation/kim-juhee-agentic) | 正式安全顶会 SoK，最适合作为全领域的分类基准。 |
| 2 | [Indirect Prompt Injection (Greshake et al.)](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/01-Indirect-Prompt-Injection.pdf) | [ACM-Workshop-2023](https://dblp.org/rec/conf/ccs/AbdelnabiGMEHF23.html) | 领域早期代表性工作，工作坊而非主会；以概念贡献进入必读。 |
| 3 | [InjecAgent](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/03-InjecAgent.pdf) | [Findings-ACL-2024](https://aclanthology.org/2024.findings-acl.624/) | 连接外部工具后的经典间接注入评测；理解受害者、目标和判据。 |
| 4 | [AgentDojo](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/01-AgentDojo.pdf) | [NeurIPS-2024](https://proceedings.neurips.cc/paper_files/paper/2024/file/97091a5177d8dc64b1da8bf3e1f6fb54-Paper-Datasets_and_Benchmarks_Track.pdf#page=1) | 先区分正常任务完成率与安全违规；端到端动态环境。 |
| 5 | [AgentPoison](B-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E4%B8%8ERAG/01-AgentPoison.pdf) | [NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb113910e9c3f6242541c1652e30dfd6-Abstract-Conference.html) | 知识库或记忆受污染的经典威胁模型，需要明确写权限前提。 |
| 6 | [MINJA](B-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E4%B8%8ERAG/02-MINJA.pdf) | [NeurIPS 2025](https://papers.nips.cc/paper_files/paper/2025/file/42a97bbd9844d2bf68596730af80bcdf-Paper-Conference.pdf) | 和 AgentPoison 对比交互写入前提、长期影响及受害者边界。 |
| 7 | [CaMeL](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/01-CaMeL.pdf) | [IEEE SaTML 2026](https://ieeexplore.ieee.org/abstract/document/11691650) | 控制与数据分离、能力限制；区分模型鲁棒性和系统保证。 |
| 8 | [FIDES](E-%E9%9A%90%E7%A7%81%E4%B8%8E%E4%BF%A1%E6%81%AF%E6%B5%81/04-FIDES.pdf) | [NeurIPS 2026（Microsoft Research 出版列表确认）](https://www.microsoft.com/en-us/research/group/azure-security-privacy/publications/) | 形式化分析机密性与完整性标签、效用与安全性边界，是与 CaMeL 配套的核心工作。 |
| 9 | [Task Shield](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/07-The-Task-Shield.pdf) | [ACL 2025](https://aclanthology.org/2025.acl-long.1435/) | 逐步检查任务一致性，与系统强制约束互补。 |
| 10 | [AttriGuard](https://www.usenix.org/system/files/usenixsecurity26-he-yu.pdf) | [USENIX Security 2026](https://www.usenix.org/conference/usenixsecurity26/presentation/he-yu) | 将工具动作是否服务原任务作为因果归因问题，对比 Task Shield 和 CaMeL。 |
| 11 | [The Autonomy Tax](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/07-The-Autonomy-Tax.pdf) | [EMNLP 2026 主会](https://aclanthology.org/2026.emnlp-main.52/) | 用多步任务评估过拒、失效传播与正常效用，避免只看文本拒答率。 |

## 研究分类：按照安全目标和受破坏的边界，而不是把系统形态、攻击方法与基准混为一谈

- 第一轴（下列 A–G）：**研究问题所在的主要信任边界/安全属性**。每篇选一个主类，其余交叉标记。
- 第二轴：**系统形态**：单 Agent、多 Agent、RAG、长程记忆、Web/GUI、CLI/OS、MCP、Skills、harness。
- 第三轴：**贡献类型**：威胁研究、模型防御、运行时防御、形式化保证、真实生态测量、安全基准、能力基准、综述。
- 第四轴：**证据与阅读优先级**（必读 / 方向精选 / 前沿观察 / 背景对照 / 暂缓）。同一主题同时具备强威胁模型、效用/安全双指标和公开可核验实验的正式论文优先。
- 区分恶意用户滥用、外部第三方注入、内部组件/协作者被污染、系统自主误操作。评估分开统计，不能只看一个 ASR。

| 类别 | 主研究问题 | 方向代表性论文（优先读） |
|---|---|---|
| 0 · 架构与领域综述 | 背景：理解智能体而非攻防技术本身。 | [SoK Agentic AI](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_kim-juhee-agentic.pdf)、[CoALA](00-%E5%9F%BA%E7%A1%80%E4%B8%8E%E7%BB%BC%E8%BF%B0/02-CoALA.pdf) |
| A · 指令与观测完整性 | 不可信输入是否越过指令边界，改变任务语义？ | [Indirect Prompt Injection (Greshake et al.)](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/01-Indirect-Prompt-Injection.pdf)、[InjecAgent](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/03-InjecAgent.pdf)、[Formalizing Prompt Injection](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/02-Formalizing-Prompt-Injection.pdf)、[SecOPD](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/08-SecOPD.pdf)、[WASP](H-%E7%BD%91%E9%A1%B5%E4%B8%8E%E5%A4%9A%E6%A8%A1%E6%80%81%E6%99%BA%E8%83%BD%E4%BD%93/01-WASP.pdf) |
| B · 持久状态与检索完整性 | 外部知识、长程记忆写入、召回、跨会话持续性及修复。 | [AgentPoison](B-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E4%B8%8ERAG/01-AgentPoison.pdf)、[MINJA](B-%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E4%B8%8ERAG/02-MINJA.pdf)、[FragFuse](https://www.usenix.org/system/files/usenixsecurity26-rao.pdf)、[Overcoming the Retrieval Barrier](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_chang.pdf) |
| C · 行动授权与执行完整性 | 工具选择与参数、用户意图、执行策略和最小权限。 | [CaMeL](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/01-CaMeL.pdf)、[Task Shield](A-%E6%8F%90%E7%A4%BA%E6%B3%A8%E5%85%A5%E4%B8%8E%E4%BB%BB%E5%8A%A1%E5%8A%AB%E6%8C%81/07-The-Task-Shield.pdf)、[AttriGuard](https://www.usenix.org/system/files/usenixsecurity26-he-yu.pdf)、[PRUDENTIA](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/07-PRUDENTIA.pdf)、[VIGIL](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/06-VIGIL.pdf)、[SafeMCP](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/09-SafeMCP.pdf) |
| D · 跨智能体信任与委托 | 消息传播、委托权限、局部保证组合和跨代理信任。 | [Agent Smith](https://arxiv.org/pdf/2402.08567v2)、[Firewalls for Agentic Networks](D-%E5%A4%9A%E6%99%BA%E8%83%BD%E4%BD%93%E5%AE%89%E5%85%A8/04-Firewalls-for-Agentic-Networks.pdf)、[MASIF](https://arxiv.org/pdf/2612.37946v1) |
| E · 隐私与信息流保密性 | 机密信息在读取、派生、传播、外发中的授权与隔离。 | [FIDES](E-%E9%9A%90%E7%A7%81%E4%B8%8E%E4%BF%A1%E6%81%AF%E6%B5%81/04-FIDES.pdf)、[MASLeak](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_wang-liwen.pdf)、[SPIDES](E-%E9%9A%90%E7%A7%81%E4%B8%8E%E4%BF%A1%E6%81%AF%E6%B5%81/05-SPIDES.pdf) |
| F · 长周期控制和可用性 | 审批、取消、重试、环境变化、资源预算和安全恢复。 | [AgentDoS](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_luo.pdf)、[Stop Means Stop](F-%E5%A4%9A%E8%BD%AE%E4%BA%A4%E4%BA%92%E4%B8%8E%E9%95%BF%E5%91%A8%E6%9C%9F%E6%8E%A7%E5%88%B6/03-Stop-Means-Stop.pdf)、[DUMA-Bench](D-%E5%A4%9A%E6%99%BA%E8%83%BD%E4%BD%93%E5%AE%89%E5%85%A8/03-DUMA-Bench.pdf) |
| G · 组件与供应链可信性 | 外部 MCP 服务器、技能、组件来源及底层 harness 隔离。 | [Malicious Agent Skills](https://www.usenix.org/system/files/usenixsecurity26-liu-yi.pdf)、[SkillSafetyBench](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/08-SkillSafetyBench.pdf)、[MCP Security Bench](C-%E5%B7%A5%E5%85%B7%E6%9D%83%E9%99%90%E4%B8%8EMCP/02-MCP-Security-Bench.pdf)、[Airlock](https://arxiv.org/pdf/2611.31010v1) |
| X · 横切评估与能力对照 | 评估基准、测量诊断、能力对照，不是独立攻击面。 | [AgentDojo](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/01-AgentDojo.pdf)、[Agent Security Bench](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/02-Agent-Security-Bench.pdf)、[The Autonomy Tax](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/07-The-Autonomy-Tax.pdf)、[TraceProbe](G-%E5%9F%BA%E5%87%86%E4%B8%8E%E8%AF%84%E4%BC%B0%E6%96%B9%E6%B3%95/08-TraceProbe.pdf)、[OS-Harm](https://arxiv.org/pdf/2506.14866v2) |

## 2026 前沿：正式发表工作优先，预印本不与主会混同

- 任务级授权和因果判断：AttriGuard（USENIX Security 2026）、VIGIL（ACL 2026）、PRUDENTIA（ICLR 2026）；同时比较正常任务完成、人工确认、延迟。
- 记忆/检索安全：FragFuse、Overcoming the Retrieval Barrier（均 USENIX Security 2026），以及 MemSecBench、MemoryDojo（前沿预印本，按需）。
- 供应链安全：Malicious Agent Skills（USENIX Security 2026）、SkillSafetyBench（EMNLP 2026）、SafeMCP（ACL 2026）。协议/组件风险不等于工具输出文本注入。
- 流程级评估：The Autonomy Tax、TraceProbe、SecOPD（均 EMNLP 2026）；测错误路径、正常效用与防御鲁棒性。
- 最新尚待正式记录：MASIF（2026-12-22，作者标注 SaTML 2027 接收）、SPIDES（2026-10）、Airlock（2026-11）。不因为新就把它们当作已验证结论。

详见 [2026 前沿路线](2026-前沿路线.md) 的分方向来源和阅读问题。

## 证据层级和阅读策略
| 优先级 | 篇数 | 阅读策略 |
|---|---:|---|
| 必读 K | 11 | 全局理解，先精读 |
| 方向精选 D | 22 | 读所选方向中的 2–4 篇，不必全读 |
| 前沿观察 W | 12 | 选择最贴近问题的最新工作；未核实发表状态者单独标明 |
| 背景/能力对照 B | 8 | 架构、正常能力或可靠性对照，不当作攻防代表 |
| 暂缓/参考 L | 12 | 重叠的综述、相对边缘工作或出版尚未核实的材料；不进入当前阅读队列 |

精选是基于相关性、发表依据、贡献互补性、威胁模型和评估设计的编辑判断；**不是声称已经逐篇复现实验，也不是仅凭会议名断言质量。** 暂缓不等于论文有问题。保留的旧资料可按需回看，不直接删除。

- [完整分类索引（65 条）](文献分类索引.md)：每篇主类、交叉标签、类型、发表状态、原始来源、阅读价值。
- [机器可读文献表](文献总表.csv)：标题、作者、版本、来源、PDF 位置与优先级。
- [新增 PDF 来源与许可](新增PDF许可.md)：公开仓库只追加明确允许再分发的原版 PDF；其他论文点击出版方/作者原文即可获取。

## 如何学习与维护
每次阅读写清楚：威胁模型和资产、信任边界、目标失败定义、正常效用、实际执行还是文本、实验和资源成本、与最近工作的差异。公开文献不等于允许再分发；现有 PDF 未逐一重新审核版权，后续入库先核许可。所有实验应仅在拥有或明确授权的隔离环境里进行。

新增文献时更新索引，避免一次性堆论文；正式发表后优先用正式版本引用。
