# AI Agents Wiki

## Anthropic 企业 Agent 落地手册：5 阶段 13 步骤（2026-12-13 新增）

> Anthropic FDE 团队的企业落地方法：两关筛选需求、验收标准提前与签字人共定、快照评测集省专家时间、影子模式过渡上线。核心是把专家的判断沉淀成可复用的考题。

- [[01-ai-agents/Datawhale-Anthropic企业Agent落地手册-5阶段13步骤]] - **核心命题**"做原型只要几天，申请权限和约专家评审才是真的耗时"；8 节点覆盖两关筛选、验收标准前置、ARD 需求文档、流程逐项对照、快照评测集、hillclimbing 与回归、影子模式、评测集版本化。
- [[01-ai-agents/Datawhale-Anthropic企业Agent落地手册-5阶段13步骤-digest]] - 五阶段动作表、八条核心观点与 Seetong 可借鉴动作速读。

## 让 Agent 看懂业务数据：本体在搜索运营中的落地（2026-12-11 新增）

> 美团用本体（实体、关系、指标口径）把领域知识固化成 Agent 可读资产，取数链路从周级压到分钟级；幻觉靠脚本硬门禁加独立 Verifier 兜底，评测对象从答案扩到执行轨迹。

- [[01-ai-agents/美团技术团队-让Agent看懂业务数据-本体在搜索运营中的探索与实践]] - **核心命题**“Agent 不会取数，和新人不会取数是同一个问题”；8 个知识节点覆盖本体三重表达、实体边界判断、关系三要素、三级按需加载、指标口径注册、脚本硬门禁、独立 Verifier、轨迹评测。消融实验：完成率 31.7% → 85%，幻觉率 38.3% → 8.3%。
- [[01-ai-agents/美团技术团队-让Agent看懂业务数据-本体在搜索运营中的探索与实践-digest]] - 五项硬门禁、四类评测指标与 Seetong 可借鉴动作速读。

## Greg Isenberg：搭建可迁移的个人 Agent 工作系统（2026-12-04 新增）

> Greg Isenberg 将 Brief、文件化记忆、Skill、Eval、Taste、多 Agent 审阅和计划任务组成个人 Agent 工作系统。阈值与效果数字属于作者建议或自述，未由原文提供对照实验。

- [[01-ai-agents/Greg-Isenberg-AI-Agent-七步工作系统]] - **核心命题**“把个人工作方式写成 Agent 可读、可复用、可检查的文件和流程”；8 个知识节点覆盖任务简报、文件记忆、任务技能化、评测、品味、授权、隔离并行和草稿优先自动化。
- [原文拆解](../../raw/Greg-Isenberg-AI-Agent-七步工作系统-digest.md) - 5 个核心观点、7 个分析角度与 21 个开头钩子，标明建议性数字和图片未 OCR 的限制。
- [[01-ai-agents/非著名程序员-AI-Agent实战指南-从Brief到自动化]] - 中文二次整理，按 Brief、记忆、Skill、Eval、品味、并行和自动化编排；与 Greg 原指南高度重合，并加入分步启动提示词。数字保留为未经独立验证的作者建议。

## Karpathy HackerTube：社区共识替代平台算法（2026-11-03 新增）

> Karpathy 用 Claude Code + Opus 5.5 花 2 小时处理 HN 20 年 4300 万条评论，筛出 6454 个视频；人类提意图、AI 完成从 0 到 1 全部实现。

- [[01-ai-agents/AgenticHub-Karpathy用Claude做HackerTube-社区共识替代平台算法]] - **核心命题**“社区共识过滤 + few-shotted 开发 + 数据开放复用”；8 节点（HackerTube / 社区共识过滤 / few-shotted 开发 / ClaudeCode 全流程 / 数据可复用性 / 人类意图与 AI 执行分工 / HackerNews 信号源 / 无登录设计）；与 [[01-ai-agents/51CTO技术栈-Agent能力不足维护代码库-HumanLayer创始人质疑无人值守软件工厂]] 形成正反对照。
- [速读](./AgenticHub-Karpathy用Claude做HackerTube-社区共识替代平台算法-digest.md) - 三组数字、两个反直觉点与 Seetong 团队借鉴速读。

## Agent 维护代码库的能力边界（2026-11-03 新增）

> HumanLayer 创始人德克斯·霍西用 SlopCodeBench 分阶段评测实证：最优 Agent 仅通过 16.3% 检查点，"关灯软件工厂"在复杂长期项目中尚未成立。

- [[01-ai-agents/51CTO技术栈-Agent能力不足维护代码库-HumanLayer创始人质疑无人值守软件工厂]] - **核心命题**“Agent 能加速单次实现，但无法在长期迭代中自动维持架构质量”；8 节点（关灯软件工厂 / 架构退化延迟 / SlopCodeBench / 分阶段迭代评测 / 规划前置 / Agent 可视化验证 / 会话记录留存 / 测试与可维护性鸿沟）；与 [[01-ai-agents/Datawhale-DeepSeek-Super-Agent架构-Router-Worker双层]]、[[透明玻璃-写作的最高境界]] 互补。
- [速读](./51CTO技术栈-Agent能力不足维护代码库-HumanLayer创始人质疑无人值守软件工厂-digest.md) - SlopCodeBench 数字、四个反直觉点与 Seetong 团队借鉴速读。

## Super-Agent 底座：Router + Worker 双层与事件驱动（2026-11-01 新增）

> **微信公众号「Datawhale」2026-10-31**：DeepSeek 开源 `dsh-superagent-prototype`，把「全局连续性」与「高并发干活」拆成常驻 Router 与隔离 Worker；四个经典计算机系统设计回应同一约束——上下文窗口稀缺。性能数字转述自官方长文，仓库为原型。

- [[01-ai-agents/Datawhale-DeepSeek-Super-Agent架构-Router-Worker双层]] - **核心命题**「Router 不配 Bash、Worker 只汇报」，10 个节点（Router / Worker / Batch 合并 / 两级过滤 / 订阅直通 / Inline & Spill / 链式召回 / 投机执行 / 异步双工 ReAct / Watchdog）；与 [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[01-ai-agents/LangChainCEO-Agent越复杂-越需要自建Harness-恰恰不是]] 可对照。
- [拆解](../../raw/2026-10-Datawhale-DeepSeek-Super-Agent架构-Router-Worker双层-digest.md) - 四组硬数据、五个金句、证据边界。

### 注意力、授权与恢复：工程常识的另一视角

- [[01-ai-agents/范冰-dsh-superagent-主动型Coding-Agent工程常识]] - 范冰基于同一原型补充注意力纪律、Thread 顺序、异步任务、Policy / Mandate 与 Stored Work，并用五个痛点反观个人自动化。5 秒、30 分钟等设计参数为文章转述；record-only 影子模式仍属蓝图。
- [拆解](../../raw/范冰-dsh-superagent-主动型Coding-Agent工程常识-digest.md) - 5 个核心观点、7 个分析角度与 21 个开头钩子、关联页面和证据边界。

### 原型定位、长期记忆与规模化边界

- [[01-ai-agents/知乎日报-崔添翼-Super-agent构想-双层架构与边界]] - 崔添翼解释 Super-agent 是“位于执行 Agent 上方”的协调层，并非能力等级；双层设计针对跨任务连续性与吞吐量的权衡。回答者称其原型只在小规模受信环境运行，长期记忆、安全、上下文边界和 Session 外协作仍有开放问题。
- [拆解](../../raw/知乎日报-崔添翼-Super-agent构想-双层架构与边界-digest.md) - 5 个核心观点、7 个分析角度与 21 个开头钩子，区分任务恢复、会话历史与语义记忆。

## Agent Skills 工具栈：按缺口分层（2026-10-20 新增）

> 「AI大模型观察站」将 20 个仓库归入 Research、Engineering、Create、Grow + Ship 四层，主张按 Agent 工作流的能力缺口逐层补充。星数是发布时的近似快照，不能替代效果或安全验证。

- [[01-ai-agents/AI大模型观察站-Agent-Skills-完整技术栈]] - **核心命题**“Skill 是工作方法和验证边界的可复用封装；应按缺失能力补齐，而非堆叠热门仓库”；**9 节点**（能力缺口选择 / 技能化工作方法 / 证据先行 / 仓库知识图谱 / 简洁决策阶梯 / 仓库级错误记忆 / 可检查创作 / 确定性执行分层 / 技能依赖治理）；与 [[01-ai-agents/agent-skills-systematic-survey]]、[[01-ai-agents/perplexity-agent-skills-design]]、[[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] 和 [[01-ai-agents/Skill-Self-Evolution]] 互补。列表与星数为文章选集，未独立核验。
- [拆解](../../raw/AI大模型观察站-Agent-Skills-完整技术栈-digest.md) - 5 个核心观点、20 项工具与作者报告的近似星数、7 个分析角度与 21 个钩子、治理建议和证据边界。

## Agent 系统架构全景（2026-10-19 新增）

> 叶小钗从客户跟进任务串联 Agent 的判断循环、Harness/Runtime/业务系统分工、工具反馈、上下文、Skill、多 Agent、长任务恢复与评测。文章中的作者实践未独立复现，消息版本与订单行数是解释性示例。

- [[01-ai-agents/叶小钗-2026-Agent年中总结-系统架构全景]] - **核心命题**“Agent 系统要把模型动态判断接入有权限边界、有状态恢复和外部验收的执行闭环”；**9 节点**（Agent任务循环 / 任务适配条件 / Harness控制层 / Runtime执行环境 / 工具反馈契约 / 上下文治理 / Skill业务方法 / 任务状态恢复 / Agent评测闭环）；与 [[01-ai-agents/Agent技术演化新范式-2026]]、[[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[01-ai-agents/叶小钗-Agent评测-维度方法与落地实践]] 互补。职责图不等于服务拆分；作者案例和性能数据未独立验证。
- [拆解](../../raw/叶小钗-2026-Agent年中总结-系统架构全景-digest.md) - 5 个核心观点、7 个分析角度与 21 个开头钩子、最小实践和证据边界。

## Anthropic AAR：自动化对齐研究与独立评估（2026-09-28 新增）

> Datawhale 解读 Anthropic 自动化对齐研究：候选生成须接独立评估、预算与防刷分隔离；“6 小时对比 28 名研究员”只在特定实验条件下成立，不能外推为通用研究能力。

- [[01-ai-agents/Datawhale-AAR自动化对齐研究员]] - 九节点、研究循环与 Seetong 验证门禁；与 [[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]] 的分层评估互补。
- [[01-ai-agents/Datawhale-AAR自动化对齐研究员-digest]] - 三个判断和最小试点速读。

## Meta Muse：个人 Agent 执行环境（2026-09-27 新增）

> 若飞梳理 Muse Spark、Hatch、Runtime Cell、Sentinel、客户端审批与状态恢复。Meta 官方说明、作者推断和社区逆向须分级采信；外部副作用以权威服务回执确认。

- [[01-ai-agents/若飞-Meta-Muse-个人Agent执行环境]] - 九个节点与 Seetong 任务状态、权限和群投递回执的借鉴动作；与 [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]] 的控制面设计互补。
- [[01-ai-agents/若飞-Meta-Muse-个人Agent执行环境-digest]] - 模型提议、独立授权、执行及完成证据的速读版。

## 语音 AI 与真实业务可用性（2026-09-09 新增）

> 深思圈对 Navana.ai 与 Ujjivan Hello Ujjivan 的案例分析：语音 AI 的价值不在于一次识别成功，而在于用户能否借助语音、图示、固定流程和首次教学独立完成真实业务；融资、下载、交易和用户数据均保留文章转述边界。

- [[01-ai-agents/深思圈-Navana-让不会用App的人自己办业务]] - **核心命题**“任务完成比识别演示更重要”；**9 节点**（任务完成率 / 多模态引导 / 有限对话 / 真实业务验证 / 首次使用教学 / 语音识别边界 / 伙伴交付 / 双用户上下文 / 语音闭环）；**6 个 Seetong 借鉴动作**（预览/回放任务完成、领域词表、有限语音 + 确定性动作、部分结果与恢复、首次使用支持、真实闭环指标）；与 [[01-ai-agents/源泉TheFountainhead-从GUI到AI-Native-产品接目标界面换职责]]、[[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]]、[[01-ai-agents/字节跳动质量保障团队-测试用例生成Agent落地-我们做对了什么]] 强关联。
- [[01-ai-agents/深思圈-Navana-让不会用App的人自己办业务-digest]] - 任务完成率、多模态引导、真实业务验证、首次教学和语音边界速读。

## 测试用例生成 Agent：从 QA 意图到可运行回归资产（2026-09-09 新增）

> 字节跳动质量保障团队与复旦大学软件工程实验室 CodeWisdom 的实践总结：先选边界清晰的“用例转译”场景，再用确定性逻辑、任务拆解、上下文治理、受约束生成和稳定断言，把 Agent 接入 CI/CD。85.4%、25%、50%+、30.7% 和 30 人天等指标均为原文自述，未独立审计。

- [[01-ai-agents/字节跳动质量保障团队-测试用例生成Agent落地-我们做对了什么]] - **核心命题**“Agent 不替代 QA，而是把测试意图可靠转译为可运行回归资产”；**9 节点**（场景转译 / 全流程闭环 / 确定性边界 / 任务拆解 / 上下文治理 / 受约束生成 / 稳定断言 / 测试资产沉淀 / QA协作）；与 [[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]]、[[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[02-ai-coding/研发工程化升级-Coding-Agent-AI-Testing与Verification-First]] 强关联。
- [[01-ai-agents/字节跳动质量保障团队-测试用例生成Agent落地-我们做对了什么-digest]] - 场景转译、确定性边界、稳定断言和方法链速读。

## YC Harness 研讨会（2026-09-08 新增）

> 小宇宙《AI智识录》对 YC Paper Club 的 AI 生成二次解读：模型提供潜在能力，Harness 负责上下文、工具、持久状态、恢复、权限和外部验收。完整音频已取得并自动转写；原视频逐字稿未取得，案例与数字待核验。

- [[01-ai-agents/YC研讨会-为什么Harness比模型更重要]] - **核心命题**“模型决定上限，Harness 决定能力能否持续工作”；**9 节点**（Harness / Agent-Loop / Context-Engineering / 三层状态缓存 / Tool-Calling / Persistent-State / Multi-Agent-Protocol / Self-Evolving-Harness / External-Evaluation）；与 [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[01-ai-agents/DataFunTalk-Graph-Engineering-从Harness到Ontology]]、[[06-ai-tech/Agent Harness 与 OpenClaw：从工具到系统的中文解读]] 强关联。
- [[01-ai-agents/YC研讨会-为什么Harness比模型更重要-digest]] - Harness、持久状态、多 Agent 反模式与证据边界速读。

## Agent 循环：人负责选山、回写经验与发现价值（2026-09-07 新增）

> **微信公众号「晚点再听LaterCast」Capihom，整理 Lenny's Podcast 对话 a16z 合伙人 Anish Acharya，2026-09-06**：Agent 循环可在明确目标下执行、验证、审批并持续优化；人仍负责选择目标、跳出局部最优、设定风险和价值尺度、将人工教练介入沉淀为可复用经验。案例、数字与引语均为二手转述，未独立核验。

- [[01-ai-agents/LaterCast-a16z-Anish-Acharya-Agent循环与人类判断]] - **核心命题**“循环擅长爬已选的山，人负责选山、判定平台期、调整约束与目标、把人工介入回写为下一轮系统能力”；**9 节点**（两层AI采用 / 可审查循环 / 局部最优平台 / 目标换山 / 教练式回写 / 价值驱动品鉴 / 消费价值 / 发现式护城河 / 项目化试用）；与 [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[01-ai-agents/源泉TheFountainhead-从GUI到AI-Native-产品接目标界面换职责]]、[[01-ai-agents/Datawhale-Warp-CEO-Claude自我改进Agent]]、[[03-productivity/宝玉AI-AI原生思维-像训练大模型一样训练自己]] 强关联。
- [拆解](../../raw/LaterCast-a16z-Anish-Acharya-Agent循环与人类判断-digest.md) - 5 个核心观点、7 个分析角度、21 个开头钩子、最小实践与证据边界。

## TiDB：用数据库可靠性做厚 Agent 控制面（2026-09-07 新增）

> **微信公众号「InfoQ」Tina 对话 TiDB 唐刘，2026-09-06**：将变化快的 Agent Loop 置于可替换层，把 Workspace、权限、状态、副作用、证据、隔离与 Failover 置于稳定 Control Plane；多 Agent 默认依赖隔离状态和清晰 I/O，少用高频通信。架构与规模均为受访方自述，未独立复现。

- [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]] - **核心命题**“生产 Agent 的可靠性不靠加厚单一 Loop，而靠独立的 Control Plane 治理持久 Workspace、权限、验证、错误传播和可信恢复”；**9 节点**（薄Agent-Loop / 厚Control-Plane / 持久Workspace / 外部不变量 / 声明式目标 / 版本化并行探索 / 通信即复杂度 / Fail-Fast / 可信恢复）；与 [[01-ai-agents/DataFunTalk-Graph-Engineering-从Harness到Ontology]]、[[01-ai-agents/lencx-Agent开发指南-技术太多-该怎么学]]、[[01-ai-agents/2026-07-29-人月聊IT-通用AI-Agent平台-Harness技术底座]]、[[01-ai-agents/源泉TheFountainhead-从GUI到AI-Native-产品接目标界面换职责]] 强关联。
- [拆解](../../raw/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness-digest.md) - 5 个核心观点、7 个分析角度、21 个开头钩子、最小实践与证据边界。

## AI Native 产品：从操作面板转向控制面（2026-09-07 新增）

> **微信公众号「源泉TheFountainhead」巫師Sorcerer，2026-08-31**：AI Native 的关键不是聊天入口，而是将目标、意图校准、计划、授权、行动回执、结果追踪和人工接管做成可见的任务回路；GUI 随之从操作面板转为控制面。案例为作者叙述，未独立核验。

- [[01-ai-agents/源泉TheFountainhead-从GUI到AI-Native-产品接目标界面换职责]] - **核心命题**“动作型 AI 产品应在受约束的目标契约下理解、规划、行动并以外部证据验收；界面负责状态、审查、授权、编辑与接管”；**9 节点**（目标契约 / 意图校准 / 持续协作 / 三层结果 / 角色能力权限 / 状态记忆分离 / 恢复与接管 / 自治分级 / 控制面）；与 [[01-ai-agents/若飞-Agent如何理解业务-把对象-状态和权限接进执行流程]]、[[01-ai-agents/lencx-Agent开发指南-技术太多-该怎么学]]、[[01-ai-agents/phodal-面向人机交互设计Harness-产物中心Agent-Loop]]、[[06-ai-tech/腾讯研究院-兰小欢-AI责任权力与验证]] 强关联。
- [拆解](../../raw/源泉TheFountainhead-从GUI到AI-Native-产品接目标界面换职责-digest.md) - 5 个核心观点、7 个分析角度、21 个开头钩子、最小实践与证据边界。

- [[01-ai-agents/AI启蒙小伙伴-Grok-Bot产品最佳实践]] - Grok Bot 工作坊：以 Chief of Staff、PM、分析、设计和工程 Bot 组织研究到交付；注意力清单、例程、引用、账号边界和人工审批共同决定可用性。

## Graph Engineering：从任务图走向运行时控制面（2026-09-05 新增）

> **微信公众号「DataFunTalk」2026-09-04，解读 Feng 等人综述**：Graph Engineering 的重点不是增加 Agent 数量，而是将任务、能力、运行时状态、证据、权限与恢复做成显式、动态、可演化的系统图；Graph-Native Agent OS 因而更像面向 Agent 的控制面。文中研究与系统主张均为二手转述，未独立复现。

- [[01-ai-agents/DataFunTalk-Graph-Engineering-从Harness到Ontology]] - **核心命题**“复杂 Agent 的可靠性来自任务组织、能力路由、状态事务与故障恢复等系统能力，而非继续堆叠单 Agent 上下文或工具”；**8 节点**（系统智能 / 任务组织 / 动态任务图 / 运行时状态 / 提议验证提交 / 故障恢复 / 能力路由 / 图生Agent-OS）；与 [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]]、[[01-ai-agents/储旭-从Prompt到Harness-企业级Agent工程的完整演进之路]]、[[01-ai-agents/2026-07-29-人月聊IT-通用AI-Agent平台-Harness技术底座]] 强关联。
- [拆解](../../raw/DataFunTalk-Graph-Engineering-从Harness到Ontology-digest.md) - 5 个核心观点、7 个分析角度、21 个开头钩子、最小实践与证据边界；已删除原文广告与引流内容。

## Warp：双 Skill 将反馈转成可审查的 Agent 改进（2026-09-01 新增）

> **微信公众号「Datawhale」2026-08-31；Warp CEO 在 Anthropic Claude Blog 的客户案例**：让 base skill 执行具体任务，improver skill 周期性读取带理由的人类反馈、提出最小 Skill PR；人工 review 与验证决定该经验是否成为下一轮默认行为。

- [[01-ai-agents/Datawhale-Warp-CEO-Claude自我改进Agent]] - **核心命题**“自我改进的持久化单位应是受版本控制的最小 Skill 变更，而非消失在会话中的反馈或可自由漂移的 Memory”；**8 节点**（反馈蒸发 / 双Skill闭环 / 最小变更PR / 程序性知识 / 解释型反馈 / 渐进披露 / 验证门禁 / 共享改进器）；与 [[01-ai-agents/一篇讲透Agent自进化飞轮怎么搭-评测→记忆→落地→控制]]、[[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计]]、[[01-ai-agents/Skill-Self-Evolution]]、[[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] 强关联。
- [[raw/Datawhale-Warp-CEO-Claude自我改进Agent-digest]] - 5 个核心观点、7 个分析角度、21 个开头钩子、最小实践与证据边界。

## Moxt：AI Native Team 的可信 Context 与责任 Workflow（2026-08-28 新增）

> **微信公众号「Founder Park」；Moxt 团队供稿，2026-08-27**：Agent 进入团队核心工作，依赖的不只是能力，而是可共享且有信任结构的 Context、按长期责任划分的团队角色、显式的人机交接 Workflow 与以真实后续任务验证的改进闭环。

- [[01-ai-agents/Moxt-半年复盘-人和Agent组成团队到底需要什么]] - **核心命题**“AI Native Team 是把可信 Context、责任单元、显式编排、异步审阅、任务回写和改进闭环嵌入团队日常运行”；与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]]、[[01-ai-agents/腾讯程序员-Agent的上限可能不在模型而在团队知识]]、[[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计]]、[[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联。
- [[raw/Moxt-半年复盘-人和Agent组成团队到底需要什么-digest]] - 5 个核心观点、7 个分析角度、21 个开头钩子和落地检查清单。

## Agent 评测平台运行闭环（2026-08-25 新增）

> **微信公众号「叶小钗」叶小钗，2026-08-25**：Agent 评测应从 PRD 的任务边界和发布门禁开始，落入版本化数据集、分层评分器和完整 Run 快照；失败不止出现在报告中，还要进入问题中心、重测和持续回归。

- [[01-ai-agents/叶小钗-Agent评测-维度方法与落地实践]] - **核心命题**“评测不是上线前的一次打分，而是从 PRD 写清任务边界与门禁，将用例和评分器版本化，复用生产 Run 证据，再由问题中心和持续回归把失败接回优化”；**8 节点**（评测前置 / 任务分型 / 多维评测 / 数据集分层 / 评分器编排 / 运行快照 / 问题中心 / 持续回归）；与 [[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]]、[[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]]、[[03-productivity/Z-Finance-Anthropic-Dianne-Penn-评测就是新的PRD]] 强关联。
- [[raw/叶小钗-Agent评测-维度方法与落地实践-digest]] - 七个分析角度、21 个钩子、最小闭环与证据边界。

## 产物中心 Harness 与人机协作（2026-08-24 新增）

> Phodal 将 Agent Loop 的工作现场从单一对话扩展到可持续演化的产物：用户选区、批注和直接编辑也是任务状态；Harness 负责把意图、版本、操作、回执与验证证据连成闭环，各领域运行时仍保留自己的结构和验证方式。

- [[01-ai-agents/phodal-面向人机交互设计Harness-产物中心Agent-Loop]] - **核心命题**“当人直接操作产物时，对话不再拥有完整工作现场；Harness 应以产物的语义对象、版本绑定、操作回执和验证证据组织协作，而非试图统一所有领域模型”；**8 节点**（产物中心 / 对话盲区 / 语义选区 / 版本绑定 / 领域运行时 / 协作协议 / 操作回执 / 验证证据）；与 [[01-ai-agents/phodal-Better-Harness-任务级证据评估]]、[[01-ai-agents/phodal-Harness-Inspector-Agent交付可观察可检查可追溯]]、[[01-ai-agents/Harness工程AgentLoop]]、[[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 构成“证据评估 - 交付审查 - 产物协作 - 验证闭环”链条。
- [[01-ai-agents/phodal-面向人机交互设计Harness-产物中心Agent-Loop-digest]] - 产物中心速查表 + 三个反直觉点 + 证据边界。

## 新增（2026-08-18）

- [[01-ai-agents/叶小钗-DeepSeek-Harness-实测]] - DeepSeek Harness 的服务依赖、Capability Seam、Inbox 消息时机、Session 重建与工具策略拆解；Codex/V4 结果仅保留为单任务作者观察，非通用评测。
- [[01-ai-agents/腾讯程序员-Agent的上限可能不在模型而在团队知识]] - 腾讯安全中心团队的知识供给实践：把团队知识从“存得多”的静态仓库，改为“流程自动生产、人机共读、按场景主动注入、注入即记账、有效期保鲜”的 Agent 质量系统；8 节点覆盖知识四层、准入双门禁、三层分级、退场复活与消费反馈。原文效果数据均保留团队自述边界。

## 早期迁入页

- [[01-ai-agents/2026-llm-engineer-roadmap]] - LLM 应用工程师的能力路线图。
- [[01-ai-agents/QQ音乐HarnessEngineering实践]] - QQ 音乐的 Harness Engineering 实践。
- [[01-ai-agents/agent-skills-systematic-survey]] - Agent Skills 生命周期综述。
- [[01-ai-agents/how-to-build-personal-ai-system-with-claude]] - 个人 AI 系统的分层方法。
- [[01-ai-agents/multi-agent-collaboration-survey]] - 多智能体协作调查。
- [[01-ai-agents/multi-agent-delegation-principles]] - 多 Agent 分工与路由原则。
- [[01-ai-agents/perplexity-agent-skills-design]] - Perplexity Agent Skills 设计规范。
- [[01-ai-agents/you-dont-know-agent-principles-architecture-engineering]] - Agent 原理、架构与工程实践。

## 核心概念

- [[01-ai-agents/agent-architecture]] - 代理架构设计
- [[01-ai-agents/tool-use]] - 工具调用机制
- [[01-ai-agents/memory-systems]] - 记忆系统
- [[01-ai-agents/workflow-vs-agent]] - Workflow 与 Agent 的区别
- [[01-ai-agents/harness-engineering]] - Harness Engineering 工程化落地指南 ⭐
- [[01-ai-agents/Harness工程AgentLoop]] - Agent Loop 从Demo到工业级：20行伪代码+5大工程决策+4大失效场景 ⭐
- [[01-ai-agents/HarnessEngineering企业级实战]] - 阿里实战：从25%到90% AI代码率，10阶段Pipeline + 四要素架构 ⭐
- [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] - X 长文 0xCodez 14 步路线图：Harness 是 Loop 地基 + 3 段 14 步 + 8 反模式 check list + 对 Seetong 5 个优先动作 ⭐⭐
- [[01-ai-agents/agent-architectures]] - Agent 架构模式（ReAct/Plan-and-Execute）⭐
- [[01-ai-agents/deep-research-stack]] - Deep Research Stack：开源深度研究方案 ⭐
- [[01-ai-agents/吴恩达提示词课-协作原则]] - AI协作核心原则：从"控制"变"一起想" ⭐
- [BDD+ADR+PRD：让 Agent 遵守规范的闭环方法](./bdd-adr-prd-agent-closed-loop.md) — Michal Cichra 四件套：PRD 三件事 + ADR+Linter 强校验 + BDD 双轨 + 闭环执行，让规范跨 20-50 次 context compaction 存活
- [BDD+ADR+PRD - Digest](./bdd-adr-prd-agent-closed-loop-digest.md) — 9 节点速查表 + 4 关键数字 + 5 关键金句 + 3 反直觉 + 4 Seetong 借鉴动作 + 强关联

## Agent 基础设施 / 可信完成专题（2026-07-29 新增）

> **微信公众号「浮之静」lencx，2026-07-28**：一份不以框架或语言为中心的 Agent 技术趋势研究。它把看似分散的 Harness、Gateway、浏览器、桌面宿主、语言重写与 Skills 放回同一问题：如何把不完全可靠的推理者放入可证明完成、可恢复、可审计、可接管的执行系统。

- [[01-ai-agents/lencx-Agent开发指南-技术太多-该怎么学]] - **核心命题**“Agent 不缺代码，缺可信完成”；9 节点（可信完成 / 动作回执 / Harness边界 / Goal契约 / 五类记忆 / 状态合流 / 浏览器能力平面 / Agent-readable surface / Skill供应链）。它补完本分区既有 Harness、Loop、Memory、Skill、Gateway 与浏览器条目之间缺少的“跨层责任地图”。
- lencx-Agent开发指南-技术太多-该怎么学-digest - 5 个核心观点 + 9 节点速查 + 7 个分析角度 + 21 个写作钩子 + 证据边界。

## Agent 评测 / 长程 Agent 评测基础设施专题（2026-08-06 新增）

> **微信公众号「美团技术团队」图灵Agent评测，2026-08-06**：Agent 评测从“答案打分”升级为对模型、系统、工具和流程的持续验证；核心链路是观测 Trace、结果与轨迹评测、Rubric 对齐、Good/Bad Case 飞轮，以及长程 Agent 的回放、沙箱、归因、回归和流程门禁。

- [[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]] - **核心命题**“评测对象从最终答案变成任务系统”；**8 节点**（Response Evaluation / Trajectory Evaluation / 评测搭桥 / Rubric 二元化 / Good-Bad Case 飞轮 / Task 评测 / Evaluation Harness / 长程评测基础设施）；与 [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]]、[[02-ai-coding/用Agent评测思路管理AI-Coding-31万行代码重构实践]]、[[02-ai-coding/研发工程化升级-Coding-Agent-AI-Testing与Verification-First]] 强关联。
- [[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测-digest]] - 5 个核心观点 + 8 节点速查 + 7 个分析角度 / 21 个钩子 + 长程评测清单。

## Better Harness：任务级证据评估专题（2026-07-30 新增）

> **微信公众号「phodal」2026-07-28 推送；开源项目 QoderAI/better-harness**：本文把 Harness 诊断从“仓库配置清单”改成“真实任务是否可信完成”的判断系统。关键不是项目有没有 AGENTS.md、测试或 Skill，而是它们是否在当前任务中被使用、与改动相关，并留下可复验的交付证据。

- [[01-ai-agents/phodal-Better-Harness-任务级证据评估]] - **核心命题**“Better Harness 以一次具体任务为评估单位，分离采集会话、项目与 Agent 配置证据，在任务理解、可控执行、改动验证、可靠交付、经验沉淀五维中输出可追溯 Finding；修复后的后续可比较任务才可证明工作流改善”；**8 节点**（任务级证据 / 证据边界 / 三类证据 / Agent-Work-Loop / 可追溯Finding / 前馈反馈 / 评估校准 / 纵向复验）；与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计]] 强关联。
- [Better Harness - Digest](../../raw/phodal-Better-Harness-开源-digest.md) - 5 个核心观点 + 三层架构与三类证据速查 + 7 个分析角度、21 个钩子 + 可执行最小闭环 + 证据边界。
- [[01-ai-agents/phodal-Harness-Inspector-Agent交付可观察可检查可追溯]] - **核心命题**“Skill 自动沉淀先要把 Intent（Story/Issue/Spec）、Process（Session）和 Output（Commit）连成保留证据边界的交付图；Workbench 看关系、Trace 看结构、Replay 看顺序，只有被产出与验证支持的稳定路径才是 Skill 候选”；**8 节点**（交付证据链 / 意图过程产出 / 证据图 / Workbench / Trace / Replay / 证据边界 / 稳定工作路径）；与 [[01-ai-agents/phodal-Better-Harness-任务级证据评估]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[02-ai-coding/phodal-项目记住-Coding-Agent-5步法]] 强关联。
- [Harness Inspector - Digest](../../raw/phodal-Harness-Inspector-Agent交付可观察可检查可追溯-digest.md) - 5 个核心观点 + 7 个分析角度、21 个钩子 + 三视图边界。
- [[01-ai-agents/腾讯程序员-DeepSeek-Harness-可逆插件运行时]] - **核心命题**“DeepSeek Harness 将模型、工具、会话、loop 和 UI 放入以 Cordis 为中心的插件生命周期；`ctx.effect()` 让副作用携带逆操作并按 LIFO 级联清理，Scope 复用、Code Mode 隔离与工具遮蔽共同把 Agent 可塑性下放到运行时”；**8 节点**（一切皆插件 / 可逆副作用 / Fiber生命周期 / effect撤销栈 / 系统边界 / Scope继承 / Code-Mode隔离 / 工具遮蔽）；与 [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/2026-07-29-人月聊IT-通用AI-Agent平台-Harness技术底座]] 强关联。**证据边界**：为公众号二手源码解读，未独立复核源码、生态统计或 Codex 对比。
- [DeepSeek Harness 可逆插件运行时 - Digest](../../raw/腾讯程序员-DeepSeek-Harness-可逆插件运行时-digest.md) - 5 个核心观点 + 7 个分析角度、21 个钩子 + 证据边界。

## Agent 运维 / 漂移防御专题（2026-07-30 新增）

> **微信公众号「51CTO技术栈」2026-07-29；编辑：姜篇；整理 Mark Cuban 与 Jason Calacanis 访谈**：首次跑通只说明 Agent 可以演示；生产可靠性取决于模型、Prompt、工具和数据变化后，工作流是否仍可观测、可回归、可人工接管、可回滚。

- [[01-ai-agents/2026-07-29-51CTO-马克库班-Agent漂移与长期维护]] - **核心命题**“生产级 Agent 的交付物是一条长期工作流，不是一次成功回答”；**8 节点**（上线鸿沟 / Agent漂移 / 部署工程 / 任务回归 / 模型隔离 / 运行证据 / 人工接管 / 维护责任）。它把 Better Harness 的任务级证据延展到模型升级、工具迁移与长期维护的运行控制。
- [[01-ai-agents/2026-07-29-51CTO-马克库班-Agent漂移与长期维护-digest]] - 五项运行控制速查：固定任务回归、版本日志、模型外权限与网关、预算与审批、降级与回滚。

## Harness 完整演进 + Agent OS 五层架构专题（2026-07-21 新增 ⭐⭐⭐）

> **微信公众号「阿里妹」2026-07 推送；作者 储旭(槿柏)**：本文给出企业级 Agent 平台完整四阶段演进（Prompt→Context→Harness→Agent OS）+ L1-L5 五层 OS 架构 + 9 节点系统化方法论（LLM 四大先天约束 / 四层上下文防线 L1-L4 / 三层记忆 State+WM+Transcript / 单一表示原则 / 从防御到赋能 / Capability Runtime / 五层认知模型），核心命题"裸 LLM = 高性能 CPU，缺操作系统"。

- [[01-ai-agents/储旭-从Prompt到Harness-企业级Agent工程的完整演进之路]] - 完整 4 阶段演进 + 9 节点 + 5 大关键洞察("LLM 越跑越蠢是工程问题不是模型问题" 等) + 7 个 Seetong 借鉴动作(OpenClaw 阶段定位 / send_qiwei_message 强约束 / parameterBindings 迁移 / 三层记忆 / L1 数据清洁 / 注意力经济 / 5 大洞察提炼) ⭐⭐⭐ - 2026-07-21
- [[01-ai-agents/储旭-从Prompt到Harness-企业级Agent工程的完整演进之路-digest]] - 9 节点速查表 + 5 句核心金句 + 3 反直觉点 + 7 借鉴动作速查 + 备注与限制
- [[01-ai-agents/2026-07-29-人月聊IT-通用AI-Agent平台-Harness技术底座]] - 微信公众号「人月聊IT」何明璐的通用平台能力图：**10 节点**（分层记忆 / 会话快照 / 上下文调度 / Skill生命周期 / MCP运行时 / 异步任务 / 浏览器桥接 / 多Agent隔离 / 安全沙箱 / 全链路追踪）。它把 Agent OS 的抽象层次落到状态、能力、控制和证据四个可建设面。
- [[01-ai-agents/2026-07-29-人月聊IT-通用AI-Agent平台-Harness技术底座-digest]] - 四层速查与建议建设顺序；Abu-Cowork 实现细节未独立复核。

## 关键论文

- [[01-ai-agents/Skills驱动推理新范式]] - TRS：用技能卡片降低推理 Token 成本 ⭐
- [[01-ai-agents/Skill-Self-Evolution]] - 阿里妹飞樰 2026-06-09 深度综述：Agent Skill 自进化三大学派（Trace2Skill 归纳法 / EvoSkill 自验证 / SkillOpt 训练范式）+ 可验证性=飞轮 + Skill 即参数；与 [[02-ai-coding/买了一样的AI为什么别家的比你的强]] [[01-ai-agents/agent-skills-systematic-survey]] [[02-ai-coding/从Prompt-Context到Harness-工程的三次进化与终局之战]] 强关联 ⭐⭐⭐
- [[01-ai-agents/Skill-Self-Evolution-digest]] - 上一篇的速读摘要版
- react-paper - ReAct: 推理+行动
- autogpt-analysis - AutoGPT 深度分析
- openclaw-analysis - OpenClaw 分析

## 记忆系统专题

- [[01-ai-agents/记忆是-agent-基建]] - 记忆是 Agent 基建（对话 Calvin@Vida）⭐
- [[01-ai-agents/llm-agent-unified-memory-framework]] - LLM Agent 统一记忆框架综述 ⭐
- [[01-ai-agents/ai-personal-knowledge-base-problems]] - AI 个人知识库：为什么还是那么难用 ⭐

## Agent Memory / Self-Harness / 验证晋升专题（2026-07-20 新增）

> **微信公众号「架构师（JiaGouX）」2026-07-19 推送；作者 若飞**：这篇文章把 Agent Memory 从“存信息”推进成“经验变更系统”——核心不是记得多，而是**历史怎样进入当前任务、一次结果怎样升级成长期经验、什么东西绝不能让 Agent 自己改**。它用 **读取链 + 写入链 + 六层资产 + 五道门 + 四阶段试点**，补完 01-ai-agents 现有主线里“记忆治理 / Self-Harness / 验证控制面”的空白；与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] 的 Self-Harness 理论、[[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 的验证主线、[[01-ai-agents/记忆是-agent-基建]] 的记忆基建视角形成闭环。

- [[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计]] - 微信公众号「架构师（JiaGouX）」2026-07-19 推送（作者 若飞）：**核心命题**"生产级 Agent Memory 不是资料袋，而是经验变更系统——历史要先过读取链 / 写入链，再经过证据门 / 归因门 / 回归门 / 权限门 / 发布门，才有资格从 observation 变成长期记忆、Skill 或 Harness"；**8 节点**（经验变更系统 / 读取链 / 写入链 / 六层资产 / 候选经验晋升单 / 状态感知检索 / 五道门 / 四阶段试点）；**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[01-ai-agents/记忆是-agent-基建]] [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] 强关联**；**分类理由**：本文不是泛谈“记忆重要”，而是直接回答 Memory 如何准入、如何失效、如何晋升、如何回滚，属于 01-ai-agents 的“记忆治理 / Self-Harness / 验证控制面”补完。
- [[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计-digest]] - 8 节点速查 + 5 道门 + 4 阶段试点 + 6 个对 Seetong 借鉴动作 + 备注与限制

## 核心案例

- [[01-ai-agents/good-ai-pm-bad-ai-pm|Good AI PM / Bad AI PM：AI 时代，PM 藏不住了]] - AI 压缩协调成本后，真正稀缺的是客户洞察与判断力 ⭐ - 2026-05-13
- [[01-ai-agents/Agent时代架构师系统能力]] - 筛选/上下文分层/工具契约/评估/Harness/状态管理 ⭐ - 2026-05
- Agent时代的生产力悖论 - 阿里AoneCopilot：为什么换AI工具不改变研发效率？协作模式变革 ⭐ - 2026-05-08
- [[01-ai-agents/HarnessEngineering企业级实战]] - 阿里实战：从25%到90% AI代码率，10阶段Pipeline + 四要素架构 ⭐
- [[01-ai-agents/openclaw-shi-yong-an-li-ji-qiao|OpenClaw使用案例与技巧]] - 写作助理/Review/主动推送等实际场景 ⭐ - 2026-05-10
- [[01-ai-agents/garry-tan-ai-second-brain|Garry Tan的AI第二大脑]] - 薄路由/厚技能/厚数据，复利型AI系统 ⭐ - 2026-05-10
- [[01-ai-agents/OpenClaw-vs-Hermes-多-Agent-架构设计]] - 从会话边界 vs 进程边界理解多 Agent 架构差异
- [[01-ai-agents/OpenClaw-vs-Hermes-多-Agent-架构设计-digest]] - 上一篇的速读摘要版
- [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] - 从编排、工具治理、记忆、评估、预算到 MCP 接入的全景拆解
- [[01-ai-agents/从零设计生产级-Multi-Agent-Harness-digest]] - 上一篇的速读摘要版
- [[01-ai-agents/make-for-agent-qi-shi-huan-shi-make-for-human|Make for Agent，其实还是 Make for Human]] - Agent 产品设计的核心不是界面，而是责任链、身份与上下文基础设施 ⭐ - 2026-05-27
- [[01-ai-agents/AI-PM核心技能-观测评估与反馈闭环]] - AI PM 的新门槛：反馈源、Trace、Eval 与产品学习闭环 ⭐ - 2026-05-31

- [[01-ai-agents/AI时代给人类留了最后一份工作-是农民]] - AMC 与 Context Farmer：人类最后的工作 ⭐
- [[01-ai-agents/agent-principles-architecture-engineering]] - Agent 原理、架构与工程实践 ⭐

## AI Native 组织专题

- [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] - 腾讯研究院 2026-06-11 张佳圆（Multica 创始人）访谈：4 人 + 几十 Agent 的极端样本 + "人是组织瓶颈，不是 Agent" + 三类角色（Orchestrator/Worker/Validator）+ 最多两层 + 去中间层 + 端到端负责 + Agent idle 率 + 网络效应壁垒 + 思考退化对抗；与 [[02-ai-coding/Claude-Code一周年回顾-Boris-Cat]] [[01-ai-agents/OpenClaw-vs-Hermes-多-Agent-架构设计]] [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] [[01-ai-agents/make-for-agent-qi-shi-huan-shi-make-for-human]] [[02-ai-coding/AI-Coding的顿悟时刻]] [[02-ai-coding/54万行代码的顿悟-Markdown才是新编程方式]] [[02-ai-coding/YC如何进行AI-Native组织改造-Agent能力要向所有人开放]] [[01-ai-agents/AI-PM核心技能-观测评估与反馈闭环]] 强关联 ⭐⭐⭐
- [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点-digest]] - 上一篇的速读摘要版

## AI Native 组织成熟度模型专题（2026-07-02 新增）

> **ThinkingAgent 主理人 Knock 综合 BCG（2025-2026 6 份报告）+ Deloitte（2026 全球人力资本趋势）+ WEF（Future of Jobs 2025）构建"AI Native 组织 5 级成熟度模型"**——核心命题"AI 落地的最大障碍不是技术、不是模型、不是数据——是组织";5% 的 Future-Built 企业收入增长 5 倍 / 成本削减 3 倍 / 人均收入 25-35 倍 vs 95% 卡在 L1-L3;5 级跃迁 + 3 转折点 + CEO 3 关键行动 + 10/20/70 法则。**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 同"AI Native 组织"主线**——Multica 是"为什么组织是瓶颈 + 极端样本"哲学,本文是"5 级数据框架 + 3 转折点 + 落地路线图"实证。

- [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] - 微信公众号「ThinkingAgent」2026-07-01 推送（作者 Knock）:综合 BCG + Deloitte + WEF 3 大权威机构 6 份报告构建 **AI Native 组织 5 级成熟度模型**(L1 试点 40% / L2 扩展 35% / L3 重塑 15% / L4 原生 8% / L5 自主 2%);**关键数据**(5% 规模化价值 / 2.5 倍人机交互设计超额回报 / 25-35 倍人均收入 / 5 倍收入增长 / 3 倍成本削减 / 60% 卡 L1-L2 / 5% 进 L4-L5);**5 大核心框架**(5 级模型 + 10/20/70 法则 + 渐进自主 Tier 1-4 + DRI Deploy→Reshape→Invent + 4 类 AI 人才);**3 个转折点**(加法→乘法 / 成本→价值 / 静态→动态);**CEO 3 关键行动**(优先化 72% CEO 亲任 / 投资能力 60% 预算给 Agentic AI / 提升组织 基础→应用→内化);**8 节点**(5级模型-L1到L5 / 10-20-70-法则 / 渐进自主-Tier1-4 / DRI三阶段 / 4类AI人才 / 3个转折点 / CEO-3关键行动 / AI-Native-7终态特征);**5 句金句**("There is no AI strategy, only business strategy powered by AI"/"Adoption is NOT the goal; making technology valuable for users IS the goal"/"The Widening AI Value Gap"/"AI 落地的最大障碍不是技术,是组织"/"问题不是要不要做,而是你还能等多久");**6 个对 Seetong 借鉴动作**(L 级定位体检 / 10-20-70 重设 AI 投入 70% 在 SOP 翻译 / Tier 1-2 渐进自主试点 反馈分诊+客服 FAQ 3-6 月 / Chief AI Officer 探索 黄松佳+谭伟+张威 三角中选 1 个 / 3 转折点同步推进 人机关系+价值创造+动态编排 / 生物制药级 AI 学习路径 6 月内采用率 20%→60%+);**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联**——同主线"AI Native 组织";**与 [[03-productivity/Laurel-CPO-Jiaona-Zhang-公司OS]] 互补**——本文是"为什么+数据框架",Laurel 是"怎么做+团队 SOP";**与 [[01-ai-agents/清华沈阳-自进化AI新物种]] [[06-ai-tech/Nikesh-Arora-模型过剩与记忆护城河]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 强关联** ⭐⭐⭐
- [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型-digest]] - 8 节点速查表 + 5 关键数字 + 5 句金句 + 3 反直觉 + 6 Seetong 借鉴动作 + 同主线/互补/强关联

## 业务需求 Agent 落地专题

- [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] - 阿里妹 2026-06-15 森叶：业务需求专家 Agent 的 4 层横向架构（上下文输入 / 业务专家编排 / 工具执行 / 反馈学习）+ 8 步纵向流程（需求进入→澄清→方案→实现→CR 协同→验收→发布→结项）+ 3 个关键设计（不直接升级 / 质量门禁硬规则化 / 反馈留痕到平台）+ 3 大现有问题（接入成本 / 效果度量 / 单 Agent→Team）；与 [[02-ai-coding/APPSO-Codex-Claude-Code-Loop-Engineering]] [[02-ai-coding/Addy-Osmani-Loop-Engineering]] [[02-ai-coding/Loop-Engineering-详解-把反馈循环放进工程现场]] [[02-ai-coding/Addy-Osmani-agent-skills-设计哲学-23-技能-7-块骨架]] [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联 ⭐⭐⭐
- [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程-digest]] - 上一篇的速读摘要版
- [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题]] - 陈进/腾讯云开发者 2026-06-16：Agent Loop 范式跃迁 + 8 个真痛点没标准答案（软目标停止 / Maker-Checker 同病 / 护栏分层 / 记忆失焦 / 理解力腐蚀 / 拓扑选型 / AI 胡说 / 多 Agent 成本）+ SELF Protocol 治理薄壳草稿（~1500 行 Python + Markdown 约定 / Knot Skill 33837 v1.6.7 / 30 天单 Agent 单样本 / 拦下编造 1 次 / 4 档入口）⭐⭐⭐
- [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题-digest]] - 上一篇的速读摘要版

## 业务语义层 / 对象-状态-权限专题（2026-07-27 新增）

> **微信公众号「架构师（JiaGouX）」2026-07-26 23:31 推送；作者 若飞**：这篇文章把“Agent 理解业务”从意图识别拉回到运行时契约。核心不是模型能不能听懂人话，而是系统能不能把一句请求绑定到**正确对象、当前状态、有效规则、权限边界、允许动作和完成证据**。它补完 01-ai-agents 现有主线里“业务需求 Agent / Harness 工程 / 多 Agent 编排”之间缺少的**业务语义层 / 对象-状态-权限控制面**。

- [[01-ai-agents/若飞-Agent如何理解业务-把对象-状态和权限接进执行流程]] - 微信公众号「架构师（JiaGouX）」2026-07-26 23:31 推送（作者 若飞）：**核心命题**"Agent 真正理解业务，不是能把一句话分到正确意图，而是能在明确边界内，把正确业务对象从当前状态推进到目标状态，并且全过程绑定真实状态、规则版本、权限边界与完成证据"；**9 节点**（意图识别只是入口 / 六项业务语义 / 事实源分层 / 三类状态分离 / 业务决策记录 / 理解决策执行三层 / 五份小合同 / 业务理解卡 / 四类伪懂测试）；**与 [[01-ai-agents/若飞-Agent-记忆与可验证自我改进怎么设计]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]] [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] [[01-ai-agents/AI-PM核心技能-观测评估与反馈闭环]] 强关联**；**分类理由**：本文讨论的是 Agent 业务语义层、状态/权限治理和执行证据，而不是单纯 Prompt 技巧或某个工具用法。
- [[01-ai-agents/若飞-Agent如何理解业务-把对象-状态和权限接进执行流程-digest]] - 9 节点速查表 + 5 个最该抄回工程的合同 + 4 个最危险的“看起来懂了” + 4 步放权路径


## Harness 工程实战专题(高风险生产场景)

- [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] - 阿里云开发者/阿里妹 2026-06-17：**Harness 从"个人助手"推到"淘宝直播"高风险生产场景的工程骨架**（操作不可撤回 + 主播注意力稀缺 + 多话题高频交织 + 长程可中断）；**业务/框架彻底分层**（业务方写 Skill,框架兜底）+ **物理存储分治**（MySQL 会话/ Hologres 记忆/ GitLab Skill）+ **纵深防御 5 层**（Prompt→Schema→Approval→验证→审计）+ **记忆对账信任度闭环**（L1 主观/ L2 事实/ L3 行为 + 矛盾累积 ≥ 3 次才覆盖 + trust 非对称更新 +0.05/-0.10/-0.05/+0.03 + trust 决定输出形态 ≥0.7 recommend/0.4-0.7 弱参考/<0.4 仅 evidence）；**Harness 六元组** (E, T, C, S, L, V) + **Reducer 上下文模式** + **工具三件套**（边界+Schema+幂等,写操作必带 UUID 幂等键防"双切品/双改价"）+ **结构化错误码 3xxx/4xxx/5xxx/9xxx** + **Hook 5 时机**（PreReasoning/PreToolCall/PostToolCall/PostReasoning/SessionEnd）+ **Approval 4 档**（auto/soft-gate/hard-gate/block）+ **DAG 替代 ReAct**（PlanEngine 成功率 0.847 vs 0.737, 子任务覆盖率 0.976 vs 0.883, 工具执行冗余率 0.587 vs 0.727, 迭代轮次 5.440 vs 8.020）；**8 节点 + 5 个对 Seetong 借鉴动作**（六元组体检/业务框架分层重写 Skill 库/记忆三层对账用到简报/Approval 4 档作为操作硬规则/写 Seetong PlanEngine 7 天小试点）；与 [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/harness-engineering]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题]] [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] 强关联 ⭐⭐
- [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战-digest]] - 上一篇的速读摘要版

## Loop 主题专题(补完:验证才是瓶颈)

- [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] - 深思 SenseAI 2026-06-17 翻译/编译自 Samuel McDonnell(@samueljmcd) 英文原文《My Thoughts on Loop Engineering》：**Loop 工程的真正瓶颈不是生成器(编排),而是验证器(闸门)**;**一个 loop = 生成器 + 验证器,瓶颈从来在验证器一侧**;**开放循环易变废料机 / 今天真正出活的是带评估闸门的封闭循环**;**"那个框(验证),才是产品,其余的都是管道"**;**内循环成熟(任务内:改→测→修→全绿,大多数 agent 都会) / 外循环还半残**(跨会话 SKILL.md/AGENTS.md 持久化教训只搭了一半,大量价值正摊在桌子上没人捡);**"先仪表化闸门再去扩大循环"**(无法改进一个没在测量的循环);**Bun 75 万行 Zig→Rust 移植案例**(Jarred Sumner 2026-06:11 天合并/99.8% 测试/Anthropic 自家公告附注"未上生产" = "整个发布里最诚实的一句话");**"产出的质量被验证器的质量封顶,一分都高不上去"**(99.8% 跑分 ≠ 生产正确);**降维边界**(写作/策略/设计/品味验证者无法降维成自动闸门,"你以为在搭循环,其实只是把'自己看一眼'换了名字");深思圈**补刀**(外循环的"教训持久化"判断哪条对也是验证问题,一条错的教训会毒化之后每次运行);**"别再设计提示词,去设计验证者"**;**8 节点 + 5 个对 Seetong 借鉴动作**(5 步 SOP 加评估闸门层 / Bun 案例思维实验 Seetong 代码移植 3 层 agent / 先仪表化再去扩循环作为前置条件 / 拆 Seetong 哪些任务"有验证器"vs"没验证器" / 写"Seetong 外循环持久化教训"原则 + 教训准入 Gate);**本文是现有 Loop 主线 3 篇(Addy-Osmani / Loop-Engineering-详解 / APPSO)偏编排的"补完篇"——本文讲验证**,与 [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] 形成"**Harness=骨架 / Loop=循环 / 闸门=验证**"完整主线三角;与 [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] "测评是 Demo→生产必须跨过的门槛"同主线;与 [[01-ai-agents/Skill-Self-Evolution]] "外循环的持久化教训"与 EvoSkill/SkillOpt 三大学派直接对话;与 [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题]] [[02-ai-coding/Claude-Code一周年回顾-Boris-Cat]] [[02-ai-coding/Claude-Code首席设计师Meaghan-Choi工作流]] 强关联 ⭐⭐
- [[01-ai-agents/Loop-Engineering-验证才是瓶颈-digest]] - 上一篇的速读摘要版

## Loop 主题专题(补完:大众教育版)

- [[01-ai-agents/530万人-自循环-提示词]] - 深思圈 2026-06-22 编译/解读自 Anatoli Kopadze(@AnatoliKopadze) 英文爆款《Loops explained: Claude, GPT, Mira and what actually works》（**X 平台 530 万浏览**）：**530 万浏览讲清一件事——大多数人用 AI 还是手动循环（"你就是那台引擎"）；真循环 = 五步（发现→计划→做→验证→决定）+ 三关键（验证是心脏 / 状态是学习 / 停止条件不烧账户）**；**"验证是心脏"**——没真检查 = 看 AI 反复同意自己("干活的那个模型给自己打分时太仁慈了")；**四条门槛**判断要不要上重型循环(任务每周重复 / 有自动判错 / 端到端能自己干 / 完成客观非品味,少一条就用手动提示词)；**可粘贴的自检循环提示词模板**(目标+3条严标准+循环协议+8分门槛+每轮先修最弱项+**你只是触发器**——关掉标签页它就没了)；**Mira 案例**——Telegram 内无代码 agent,接 500+ app,跨会话长期记忆,模型无关(GPT/Claude/Gemini 按任务切),**"ChatGPT 回答,Mira 动手"**——让 agent 把邮件发出去,不是写邮件；**深思圈两个关键提醒**①530 万爆款 = 病毒发布 playbook(巨大承诺+免费赠品+CTA,深思圈评价"这套打法跑通了")②**大众版"无闸门 agent"风险**——工程师版强调"验证器+急停开关",Mira 把刹车悄悄拿掉只剩油门,递给不会设 gate 的普通用户；**8 节点 + 5 个对 Seetong 借鉴动作**(提示词模板入 Seetong Prompt 库 / 四条门槛做 Loop 候选评估 checklist / "验证是心脏"补 Seetong Skill 的 Validation Gate / cron run ack timeout = "无停止条件" 加 maxRunningMs+onTimeout 双闸门 / 警惕 Mira 类"无闸门 agent" Seetong 默认 Approval=hard-gate)；**Loop 主题第 6 视角"大众教育版"**——补完现有 5 篇(Addy-Osmani / 若飞详解 / APPSO / 陈进 / Samuel McDonnell)偏工程师视角,本文把循环讲给普通人听;**与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 核心互补**——本文 prompt-level("对标准 1-10 分"),Samuel 那篇 system-level("评估闸门才是产品,其余的都是管道"),同一硬币的正反面 ⭐⭐⭐
- [[01-ai-agents/530万人-自循环-提示词-digest]] - 上一篇的速读摘要版

## Loop 主题专题(补完:团队协作/组织治理)

- [[01-ai-agents/AI-团队协作-Loop-SDD]] - 叶小钗 2026-06-22：**"个人提效 ≠ 团队提效"核心命题**；**Loop Engineering 最大的问题是"只说结果，不说前提"**——隐藏三个前提：①**Skill 从哪来**（谁来写/评审/更新）②**谁做最终验证**（Addy 承认"验证在你身上"但几十个 Loop 并行时人类审阅带宽怎么跟上）③**Token 成本谁买单**（总 token 消耗是手动 Prompt 的 3-8 倍）；**金句**："方向正确和实现简单之间，隔着大量的工程细节，每个细节都能让你在错误的方向上耗几个月"；**组织级补丁是 SDD（Spec-Driven Development）**——不是"先写文档让 AI 写代码"那么粗暴，是构建"共享上下文/规则/边界/验收标准"的方法论；**Spec 三核心角色** = ①上下文 ②协作契约（避免"产品说一套/研发理解一套/AI 生成一套/测试验另一套"）③质量基准；**vs TDD/BDD**：TDD 偏实现/BDD 偏场景/SDD 偏上游；**六段式 Spec 骨架** = 目标→范围→约束→决策→任务→验收；**SDD 三层次** = Spec First（规格先行，起手式）/ Spec-Anchored（规格锚定，长期资产）/ Spec as Source（规格即源码，终极形态）；**任务复杂度 3 分级** = 小改动 Prompt / 中等需求 轻量规格 / 大型任务 完整规格（避免"所有需求都套完整规格 → AI 提效变文档负担"）；**SDD 落地四步路径** = ①选高价值场景切入点（新模块/遗留迁移/外部接入）②定义轻量 Spec 模板 ③建立项目级上下文（架构约束/目录规范/接口规范/权限模型/状态机/错误码/数据字典）④把 Spec 纳入研发流程明确人工卡点；**AI 进入组织 4 层爬坡** = 个人工具→流程标准→组织协作→评价体系（上一层问题解决后会把下一层问题推出来），关键判断：这些问题不是 AI 带来的，组织原本就存在——只是过去被低效率掩盖；**8 节点 + 5 个对 Seetong 借鉴动作**（SDD 入 TAPD PRD 模板/客服反馈→Spec 链路入 Seetong Bug Triage/项目级上下文建 Seetong 项目知识库/Spec 6 段式入 Seetong Bug 描述模板/AI 进入组织 4 层爬坡做 Seetong AI 落地 roadmap）；**Loop 主题第 7 视角"团队协作/组织治理"**——补完现有 6 篇(Addy-Osmani / 若飞详解 / APPSO / 陈进 / Samuel McDonnell / Anatoli深思圈)偏单人/偏工程师视角的"组织落地"维度；**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 镜像**——本文"个人提效 ≠ 团队提效" vs Multica"人是组织瓶颈不是 Agent"；**与 [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 强关联**——本文 SDD "规格+边界+验收" ≈ 那篇 3 关键设计"不直接升级/质量门禁硬规则化/反馈留痕到平台" ⭐⭐⭐
- [[01-ai-agents/AI-团队协作-Loop-SDD-digest]] - 上一篇的速读摘要版

## Agentic Workflow / 任务拆解专题(2026-06-29 新增)

> **Leeka (RPA 高级工程师) 主线**：**Task Decomposition 是 Agentic Workflow 最底层核心**——**90% 的失败不是模型不够聪明，是不会拆**；核心命题"AGI 来了也必须拆"——"这跟帮手够不够聪明没有半毛钱关系"；与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 形成"**拆"+"测"互补**（本文拆任务 + Addy 验任务 = Agent 落地完整闭环）；补完 01-ai-agents 现有"Harness / Loop / 端到端架构"主线缺位的"任务拆解 / MUST-SHOULD-MAY / MCP / HITL"维度

- [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] - 微信公众号(RPA/AI 教程类)2026-06-29 推送 作者 Leeka(影刀 RPA 高级工程师+生财有术 RPA 航海教练)：**Task Decomposition 是 Agentic Workflow 最底层核心**——**90% 的问题不是模型不够聪明，是不会拆**；**三层世界观**(Human SOP 含默会知识 / Skill 单点任务执行单元 / Agentic Workflow 整条生产线)；**Mega Agent 死路**(黑箱=不可预测+不可观测+不可修复；AGI 来了也不行)；**四步法** ① **标准化**(参数化+MUST/SHOULD/MAY 法则[RFC 2119 网络协议高阶写法]+结构化 Markdown[Parameters/Steps/Error Handling]) ② **拆解与连接**(Pipeline Steps+严格 JSON 数据契约;上节点 Output=下节点 Input) ③ **双向开发**(小步快跑——首发粗糙+踩坑+补 MUST 规则+下一轮迭代;**速度的本质不是首发多完美,而是迭代有多快**) ④ **MCP 整合**(MCP = AI 世界里的 Type-C 接口;Claude/ChatGPT/Cursor 都可用同一套标准调外部 Tools/Resources) + **Human-in-the-loop Checkpoint**(高风险节点>5000 元/权限变更/设备解绑/远程开门 必须人工 Approve)；**实战案例**:200 人公司"内部请求分拣系统"——20 次测试+3 轮迭代→正确率 98%+；**10 节点**(三层世界观/90%真相-不会拆/Mega-Agent死路/分而治之-Divide-and-Conquer/四步法标准化/MUST-SHOULD-MAY法则/JSON数据契约/MCP-AI世界Type-C/HITL-Checkpoint/双向开发小步快跑);**5 句金句**("90% 的原因不是模型不够聪明,而是不会拆"/"高超的任务拆解能力是构建稳定可观测生产就绪系统的唯一地基"/"大公司绝对不敢让这种黑箱系统上 Production"/"速度的本质不是首发多完美,而是迭代有多快"/"MCP 就是 AI 世界里的 Type-C 接口");**6 个对 Seetong 借鉴动作**(不搞 Seetong "Mega Agent" 按 Divide and Conquer 拆成 4-5 个边界明确的小 Skill[设备分诊/反馈分诊/远程操作/添加设备/报警处理] / 客服 SOP 四步翻译 把 Seetong 客服 SOP/反馈分诊 SOP 按 Leeka 四步法翻译成 Skill+Agentic Workflow / MUST/SHOULD/MAY 法则引入 Seetong AI 助手所有规则用三档标注写进 seetong-knowledge-system/SKILL.md / MCP 集成规划 Seetong AI 助手按 MCP 标准接入内部系统[设备/反馈/工单/Logan/神策/友盟] / 高风险节点强制 HITL 设备添加/远程开门/解绑/超 N 元支付→人工 Approve / 双向开发节奏 先跑粗糙版 1-2 周踩坑→补 MUST 规则→下一轮迭代目标正确率 98%+);与 [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[02-ai-coding/Addy-Osmani-Loop-Engineering]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/清华沈阳-自进化AI新物种]] [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] [[06-ai-tech/Harness不是目的，知识才是护城河：一个 AI 工程交付团队的知识沉淀实践]] 强关联 ⭐⭐
- [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow-digest]] - 5 句话讲完 + 10 节点速查表 + 5 句金句 + 3 个反直觉 + 6 个对 Seetong 借鉴动作 + "拆"+"测"互补关联

## Harness 工程实战专题(数仓场景补完)

- [[01-ai-agents/Hermes-Agent重构得物数仓工作流]] - 得物技术(小诘、博温)2026-06-17:**数仓埋点承接最消耗的不是"生成 SQL"而是"把分散信息重新拼起来"**;得物选 **Hermes Agent 而非 OpenClaw** 重构数仓工作流(核心 4 项原生能力:**分层持久记忆 SQLite+FTS5 + 技能自动沉淀 + 多平台统一网关 + 工具与扩展生态 MCP**);**4 个工程构件**(工作区独立空间 + 看板状态机进入→设计→预演→评审→交付每步责任人 + 规则+长期记忆"老同学才知道"沉淀可执行检查清单 + 结构化工具接口+预演+人工确认点);**4 类资产化能力底座**(规则包答判断 / 工作区答依据 / 看板答卡 / 结构化接口答验证);**上线前 3 道门**(事实源门/预演门/责任门,**任何缺证据 Hermes 只能停在候选/待确认状态,不能继续生产写入**);**能力边界划分**——**Hermes 是"流程编排者"不是"埋点生成器"**,Hermes 做"判断前工程化准备"(材料/历史/候选方案/系统预演/风险证据),**人聚焦口径裁决 + 生产放行**;**单 Agent 编排 + 多能力模块**(固化 5 项流程契约:输入/动作边界/输出产物/失败处理/经验回写);**规模化落地路径**——用 4 个量化指标(准备时间/交付周期/评审通过率/返工原因)对齐看板/日志/确认记录;**8 节点 + 5 个对 Seetong 借鉴动作**(Seetong 需求承接 4 工程构件 TAPD 端到端试点/3 道门建 Seetong 自动化 SOP/4 资产化能力底座重写 Seetong Skill 库/能力边界划 Seetong AI 助手定位 AI 做判断前准备/人做真判断/4 量化指标评估 Seetong 自动化效果);与 [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] Harness 主题互补(主播=实时交互高风险/得物=承接流程标准化);与 [[01-ai-agents/Skill-Self-Evolution]] 用 LLM Agent 重构告警排查流程 Claude Code Harness 工程:数仓侧落地方案 同作者团队 Skill 主线;与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 互补(本文"3 道门"硬证据 vs 那篇 Loop 验证闸门);与 [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] "测评是 Demo→生产必须跨过的门槛"同主线;与 [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] 5 层纵深防御 + 记忆对账信任度闭环风险治理同主线 ⭐⭐
- [[01-ai-agents/Hermes-Agent重构得物数仓工作流-digest]] - 上一篇的速读摘要版

## Harness 工程实战专题(腾讯应用宝端到端实践补完 2026-07-05 新增)

> **腾讯程序员 2026-07-05(腾讯应用宝活动平台团队 zimingxing / kinglongli / yifhao)** 主线:**Harness 化 = 把"对话窗口"升级为"工程系统"——知识库(底座)+ 状态文件驱动 + 12 专家 Agent + DAG 并行 + 脚本化执行 + DevOps 多平台集成**;应用宝游戏后台 800+ 结构化文档 / 90+ 微服务 / 4 业务域;补完 01-ai-agents 现有"Harness 工程 + 端到端架构 + 多 Agent"主线缺位的"状态文件驱动 + 渐进式知识加载 + 冲突治理四象限 + DevOps 多平台集成"维度

- [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] - 微信公众号「腾讯程序员」2026-07-05 推送(**原始作者 zimingxing、kinglongli、yifhao 腾讯应用宝活动平台团队**):**核心命题**"对话式 AI Coding 在 4 个痛点(上下文膨胀 / 业务知识缺 / 缺自动化闭环 / 单窗口无法并行)面前失效——Harness 化的本质不是给 AI Coding 加规则,而是把'一个对话窗口'升级为'一套工程系统':知识库(底座)+ 状态文件驱动 + 12 个专家 Agent + DAG 并行编排 + 15 个流程脚本 + DevOps 多平台集成";**关键数据**(800+ 结构化文档 / 90+ 微服务 / 12 专家 Agent / 30+ 业务 Skill / 10+ 流程脚本 / 4 业务域 / 8 类自动生成文档 / 3 层知识加载 / 4 种查询模式 / 2 类状态文件 / 5 项专家 Agent 设计原则 / 2 层并行 / 4 类冲突治理 / 15 个脚本 / 7 条核心工程原则);**整体架构**(知识库工程 ✖️ 端到端开发工程——知识库沉淀散落知识,端到端工程以"状态文件"驱动全流程 AI 执行);**对话式 AI Coding 4 大痛点**(单窗口上下文膨胀 / 缺乏完整业务知识 / 缺乏工程上的自动化闭环 / 单窗口无法并行);**状态文件驱动**(product-state.json 拆解/并行/合并 + e2e-state.json Phase 0~7 + 3 hook Stop/SessionStart/SessionEnd 防偷懒);**专家 Agent 5 项设计原则**(单一职责 / 上下文隔离 / 工具最小权限 / 确定性输入输出 / 模型可插拔) + **12 个专家 Agent**;**Worktree + DAG + Fork-Join 两层并行**;**冲突治理 4 类**(Merge Conflict / Shared file / Proto / DB&配置 核心思路"事前隔离 + 串行收口");**15 个流程脚本**(e2e-dev.py / worktree.sh / build-and-publish.sh / kb-init.sh 等);**DevOps 多平台集成**(TAPD / Rick / 123 / 七彩石 / 伽利略 + tRPC-Gateway + Codar CR);**7 条核心工程原则**(AI 负责认知+脚本负责执行 / 长链路必须状态化 / 知识库必须结构化 / Agent 必须职责隔离 / 执行步骤必须脚本化 / Workflow > Prompt / AI 是工程系统);**3 个具体取舍**(弃主子 Agent 改外部主程序 / 弃 Shell 改 Go 强类型 / 严格禁项目级 Memory);**8 节点**(状态文件驱动 / 专家 Agent 体系 / Worktree-DAG-Fork-Join 并行 / 冲突治理四象限 / 脚本化执行 / DevOps 多平台集成 / 结构化知识库与渐进式加载 / 文档新鲜度检测);**5 关键金句**("任务越是完整越是规模化越是可抽象成稳定流程,对话式 AI coding 弊端越明显 Harness 价值越高" / "AI 负责认知,脚本负责执行" / "过期知识比没有知识更危险" / "Workflow 比 Prompt 更重要" / "未来比拼的不是'用了多少 AI',而是能否把 AI 当作一个工程系统来设计");**3 个反直觉点**(不是"加规则"而是"分层独立演化" / 不是"AI 越强越可靠"而是"AI 越强越要流程约束" / 不是"Workflow 越复杂越好"而是"确定性归脚本,认知归 AI");**6 个对 Seetong 借鉴动作**(状态文件先于多 Agent 每个长流程(版本回顾/简报生成/Bug 修复)状态写 JSON 盘 / 知识库按 3 层加载+4 查询模式重构 渐进式缩域避免一次塞全文 / 冲突治理入版本流程 4 类冲突映射 Seetong 多版本分支 / 沉淀 15 个流程脚本+调度架构转 Go 强类型 / Vibe Coding 边界体检 看板类(结果导向+容错高)黑盒化 核心业务严守 review / 专家 Agent 5 项原则体检 Seetong Skill 单一职责+上下文隔离+最小权限+确定性输入输出+模型可插拔);**与 [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] 强关联**——同主线 Harness 工程实战 腾讯 / 阿里 / Hermes / 0xCodez 多公司同骨架对比;**与 [[01-ai-agents/Hermes-Agent重构得物数仓工作流]] [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 强关联**——同主线"端到端流程 + 任务拆解";**与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 强关联**——本文"知识保鲜 + 文档新鲜度检测"与 Loop 验证闭环;**与 [[02-ai-coding/Code-is-cheap-AI-Native-五倍效率]] [[02-ai-coding/字节跳动洪定坤-AI-Coding的实践与探索]] 强关联**——同主线 AI Coding 范式 字节 90% AI 代码 + 腾讯 Harness 化对比;**与 [[01-ai-agents/harness-engineering]] [[01-ai-agents/OpenClaw-vs-Hermes-多-Agent-架构设计]] [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] 强关联**——同主线 Harness 工程方法论;**补完 01-ai-agents 现有"Harness 工程 + Loop + 端到端架构 + 任务拆解 + AI Native 组织 + 组织成熟度 + 行业落地案例"主线缺位的"状态文件驱动 + 渐进式知识加载 + DevOps 多平台集成 + 冲突治理四象限 + 脚本化执行"维度** ⭐⭐⭐
- [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践-digest]] - 8 节点速查表 + 17 关键数字 + 5 关键金句 + 3 反直觉点 + 5 Seetong 借鉴动作 + 同主线/同级关联

## 自进化 AI 与 FDE 专题

- [[01-ai-agents/清华沈阳-自进化AI新物种]] - 新智元 2026-06-15 对话清华沈阳：自进化 AI 5 条产品线（ZeeLin 框架 / AutoResearch / Story / 元相 / Knover）+ 三个原创概念（不可解释但可验证 / Token 稀缺性拟生命 / 智能形态维度差）+ FDE 组织进化协议 30%–50% 岗位重构空间；与 [[01-ai-agents/Skill-Self-Evolution]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/openclaw-shi-yong-an-li-ji-qiao]] [[01-ai-agents/Agent时代架构师系统能力]] 强关联 ⭐⭐⭐
- [清华沈阳 - Digest](../../raw/清华沈阳-自进化AI新物种-digest.md) - 上一篇的速读摘要版（7 角度 + 21 钩子）

- [[01-ai-agents/claude-tag-Karpathy第三范式]] - 微信公众号「逛逛 GitHub」2026-06-24 推送:**Anthropic 上线 Claude Tag——Claude 进 Slack 频道异步协作**;**Karpathy 给"大模型 UI 第三次大改"评价**——三范式理论(网站→App→自洽实体);4 大新特点(多人协作/上下文积累/ambient 主动模式/异步执行)+ 频道权限隔离 + token 限额 + 全链路审计;**Anthropic 内部版本已贡献产品团队 65% 代码**;评论区三争议(价值观不可调教/厂商归属权/openclaw 开源替代);与 [[02-ai-coding/Claude-Code-主动式Agent-Routines]] [[02-ai-coding/Claude-Code首席设计师Meaghan-Choi工作流]] [[02-ai-coding/Claude-Code一周年回顾-Boris-Cat]] 强关联 ⭐⭐
- claude-tag-Karpathy第三范式-digest - 上一篇的 7 个角度 + 21 个开头钩子拆解

- [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] - 腾讯程序员 2026-06-17(TEG 云架构平台部网关测试团队 martinskxu):**"测评是 Agent 从 Demo 可用走向生产可靠必须跨过的门槛"**——Agent 三大独有痛点(非确定性/黑盒化/错误级联放大)+ **3 类评分器**(确定性 > Rubric > 人工;"能用代码判断的绝不用模型")+ **5 大评测维度**(功能正确性/过程质量/效率成本/鲁棒性安全/体验对齐)+ **3 类 Agent 侧重**(知识库问答/功能工具/Skill)+ **5 步闭环 SOP**(设计→评分→基线→执行→维护)+ **用例基线 Baseline**(1 次人工确认的预期快照)+ **负向触发用例**("过度触发比不触发难发现"反直觉)+ **多轮稳定性评估**(N 次 1 次不通过即标风险);**落地项目 TPerf 性能平台智能分析 Agent** 已在生产跑通;**8 个独立知识节点**;与 [[01-ai-agents/Skill-Self-Evolution]] [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] **上游强关联**,与 [[02-ai-coding/用Agent评测思路管理AI-Coding-31万行代码重构实践]] [[07-rag-systems/如何构建一个更好的知识库]] [[seetong-batch-issue-rootcause-analysis]] [[seetong-daily-briefing]] **下游强关联**;**5 个对 Seetong 借鉴动作**(建"Seetong Agent 评测集"/Trace 输出作为 Skill 设计标准能力/"过度触发比不触发难发现"作为新 Skill 设计硬规则/5 步闭环作为 Seetong 内部 Agent SOP/TPerf 项目作为基准参考);**这是 01-ai-agents 在 2026-06 第一个完整的"评测工程实践"落地参考** ⭐⭐⭐
- [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地-digest]] - 上一篇的速读摘要版(1 句话 + 4 金句 + 5 反直觉 + 5 Seetong 借鉴动作 + 关联指针)

## Agent 应用实证研究（2026-06 新增）

> 补完 01-ai-agents 现有"Harness 工程 + 自进化 + FDE + 行业案例"维度之外的"Agent 使用实证研究"维度——核心是 Anthropic/厂商官方提供的真实使用数据 + 统计结论，不是工程实践

- [[01-ai-agents/Anthropic-40万场-专业杠杆]] - 微信公众号 AI组织进化论 2026-06 编译自 Anthropic 官方报告《Agentic coding and persistent returns to expertise》（2026-06-16 发布）：**40 万场 Claude Code 会话/23.5 万用户真实数据** — AI 降低编程门槛但不降低专业门槛（专家 1 提示=12 动作/3200 词 vs 新手 5 动作/600 词）；8 节点（门槛分裂/9 类工作模式/48-17-14-21 代码结构/70-20 决策分工/专家 3 信号/杠杆 5-12 vs 600-3200/组织语言人-AGENT 分工/端到端工作工具）；5 个对 Seetong 借鉴动作（专家画像 3 信号入 TAPD Bug 评审 checklist/70-20 任务切分加"完成标准"必填/10 老+10 新员工做杠杆诊断/1 周沉淀业务知识为 prompt+checklist/Seetong AI 从"修 Bug 工具"升级"端到端需求工单助手"）；与 [[01-ai-agents/清华沈阳-自进化AI新物种]] [[06-ai-tech/章文龙-AI分身时代-在场重新定价]] [[06-ai-tech/Nikesh-Arora-模型过剩与记忆护城河]] [[06-ai-tech/Harness不是目的，知识才是护城河：一个 AI 工程交付团队的知识沉淀实践]] [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联（都谈"AI 时代什么不可替代"），与 [[01-ai-agents/AI-PM核心技能-观测评估与反馈闭环]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 下游强关联（验证能力/端到端架构/Harness 工程骨架/Loop 闭环）⭐⭐⭐
- [[01-ai-agents/Anthropic-40万场-专业杠杆-digest]] - 上一篇的速读摘要版

## 行业落地案例

- [Capihom - AI Agent 正在帮上门服务多接单（YC Root Access / Avoca）](./Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca.md) - 微信公众号「Capihom」2026-07-01 推送（YC Root Access 节目《The AI Agents Helping Home Services Book More Jobs》编译，Avoca 联合创始人 + Garry Tan）：**核心命题**"AI Agent 商业化入口不在'软件预算（0.5-2%）'，而在'运营支出池（15%+）'"；**关键数字**（Avoca 8 位数收入 + 1.25 亿融资 + 10 亿估值 / 上门服务 85% 收入来自电话 vs 餐厅 20-30% / 单电话 2-3 万美元 vs 餐厅 30-40 美元 / 客户 ACV 扩张 5-10 倍）；**8 节点**（AI-workforce 重新定位预算归属 / 垂直实体经济切入 / 85-收入来自电话 / AI 先接 60-70% nuisance calls / 系统化客户痴迷 / 3 个客户爱你原则 / system-of-record 走向 intelligence-action / forward-deployed-engineering）；**5 关键金句**；**5 个对 Seetong 借鉴动作**（找 Seetong 客户"花钱忍受坏流程" / AI 先接 60-70% FAQ 类问题 / 3 个客户痴迷原则 / 客服转 AI agent 训练师 / 按结果定价进入 15%+ 运营支出池）；与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 强关联——补完"行业落地案例"主线偏"通用方法论"缺位的"垂直行业商业化/实体经济"维度 ⭐⭐⭐
- [Capihom AI Agent 上门服务 - Digest](./Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca-digest.md) - 8 节点速查表 + 8 关键数字 + 5 关键金句 + 3 反直觉点 + 5 Seetong 借鉴动作 + 同主线/同日编译双关联
- [东方屹腾：执行型 Agent 从零到稳定交付](./cases/liangbo-execution-agent.md) - ADPS 案例报告 01 / 梁博 / 2026-07-13 发布：**核心命题**"执行型 Agent 不是内容生成型 Agent；对强约束事务流，真正难点不是工具接入，而是 API 参数的唯一来源、步骤顺序的状态化和人审恢复机制"；**8 节点**（执行型Agent分野 / 控制叙事二元论 / Orchestrator意图网关 / ReAct到规划执行 / HITL阻塞续作 / 机械状态平面 / 会话统一状态平面 / 锚账集与分层记忆）；**与 [[01-ai-agents/未来属于垂直领域Agent]] [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] 强关联**——补完本库“行业落地案例”主线里偏商业化/消费场景，缺少“企业 SaaS 执行型事务流”这一高约束案例样本
- [东方屹腾：执行型 Agent 从零到稳定交付 - Digest](./cases/liangbo-execution-agent-digest.md) - 8 节点速查表 + 5 个关键转折 + 3 个迁移前提
- [一个农民，用 Codex 管理了 1500 亩地](./cases/farmer-Codex-1500-mu.md) - AI小范儿 2026-06-08 转载自 OpenAI 官方案例：北海道农民 Hiroki Tomiyasu 用 Codex 改造 4 个工作流 + "ChatGPT 学习 + Codex 落地" 普通人 AI 路径 + 工具低估反思
- [一个农民 - Digest](./cases/farmer-Codex-1500-mu-digest.md) - 上一篇的速读摘要版
- 完整案例列表：[./cases/index.md](./cases/index.md)

## 相关标签

 #主题/AI-Agent
- [深度解析 LLM Wiki / Obsidian-Wiki / GBrain：Agent 时代知识的”自组织”与”自进化”](./deep-analysis-llm-wiki-obsidian-wiki-gbrain.md)
- [[01-ai-agents/hermes-obsidian-llm-wiki-knowledge-base]] - Hermes+Obsidian+LLM Wiki 本地知识库：三个工具协作自动化 ⭐ - 2026-05-14
- [[01-ai-agents/hermes-agent-masterclass]] - Hermes Agent Masterclass：Akshay 深度教程，90K stars 的技术细节 ⭐ - 2026-05-14



## Agent 价值与边界 / 翻译需求专题(2026-06-29 新增)

> **微信公众号(AI Agent 技术类) 未署名作者 主线**：**Agent 没那么玄乎——"把程序员写死在代码里的 if-else，挪到了运行时让模型现挂"**；与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 形成"**选"+"拆"互补**（本文"该不该拆/什么时候选 Agent" + Leeka"怎么拆" = 完整闭环）；补完 01-ai-agents 现有"Harness / Loop / 任务拆解"主线缺位的"Agent 价值判断 / 技术选型决策树 / 需求翻译"维度

- [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] - 微信公众号(AI Agent 技术类)2026-06 推送 作者未署名：**Agent 没那么玄乎——"把程序员写死在代码里的 if-else，挪到了运行时让模型现挂"**；**3 大结论**:① 不存在通用 Agent(特定场景做深)② 受控的自由(明确边界下的受控智能)③ Agent 价值在于智能(用不稳定性换泛化能力);**核心命题**"代码 BUG 是确定的,Prompt BUG 是随机的"——Agent 没降低复杂度,是把显式代码复杂度转移成隐式数据+Prompt 复杂度;**Workflow + Agent 融合**——Workflow 负责确定性主干,Agent 负责不确定性局部(融合非替代);**老板要 Agent ≠ 真要 Agent**——大多数老板要的是"降本提效、少出错、看起来先进可以吹牛";**翻译 3 类真实需求**:① 提效已知任务→API+RAG 就够;② 替代人工操作流→先把 SOP 梳理清楚;③ 高价值专业决策→适合 Agent,但只能给"受控的自由";**10 节点**(不存在通用Agent/受控的自由/Agent价值在于智能/代码BUG确定vs-Prompt-BUG随机/Workflow与Agent融合/翻译3类真实需求/老板要的不是Agent/业务分支有限vs-用户表达无限/Agent本质生成工作流的工作流/5类已落地Agent);**5 句金句**("不存在通用 Agent"/"Agent 是在有明确边界下的受控智能"/"代码 BUG 是确定的,Prompt BUG 是随机的"/"大多数老板要的根本不是 Agent,他要的是降本提效、少出错、看起来先进可以吹牛"/"用 AI 的泛化能力去解决确定流程里的不确定部分");**6 个对 Seetong 借鉴动作**(老板要 Agent ≠ 真要 Agent 先做"翻译对照"[降本/提效/看起来先进/少出错] / Seetong 三类需求分类[提效已知=API+RAG / 替代人工=先 SOP / 高价值决策=Agent+受控] / 不存在通用 Agent——按场景拆 5 类[设备分诊/反馈分诊/远程操作/添加设备/报警处理] 与 Leeka 一致 / Workflow 确定性主干+Agent 局部不确定 客服分诊=Workflow+Agent / 业务分支有限 vs 用户表达无限 反馈"七大症状"按"原话分类+意图识别"拆 / 代码 BUG 确定 vs Prompt BUG 随机 AI 助手所有 Agent Skill 必须配 Eval Gate);**特别发现**:作者用"小龙虾 OpenClaw"做反面案例——本机 OpenClaw 是 gateway 平台,不是单一 Agent 用途——有趣双关;Seetong 沟通澄清"OpenClaw 平台 ≠ 直接做 AI 客服 Agent";与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 形成"选"+"拆"互补(Leeka"怎么拆"+本文"什么时候选 Agent"=完整闭环);与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] Loop 验证才能解决 Prompt BUG 随机问题 ⭐⭐⭐
- [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界-digest]] - 5 句话讲完 + 10 节点速查表 + 5 关键金句 + 3 个反直觉 + 6 个对 Seetong 借鉴动作 + "选"+"拆"互补关联

## Agent 设计模式 / 4 模式专题（2026-07-17 新增）

> **微信公众号「ThinkingAgent」Knock 2026-07-16 推送**——核心命题"Agent 的本质不是聊天而是行动"，整合吴恩达 4 模式（Reflection / Tool Use / Planning / Multi-Agent）+ Anthropic Workflow vs Agent 区分 + 三层落地路径（个人助手→流程嵌入→企业智能）+ 5 大误区。**同作者 Knock 2 周内连发**（7/02《5 级成熟度》+ 7/16《Agent 模式框架》），5 级是组织维度，本文 5 误区是 Agent 实施维度，两文结合 = "AI Native 完整工程化框架"。与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]]（任务拆解视角 Planning 具体化）+ [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]]（Tool Use 落地骨架）+ [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]]（单 Agent 端到端印证"单 Agent 优先"）+ [[01-ai-agents/未来属于垂直领域Agent]]（Domain-Specific 拆解印证 Workflow vs Agent 区分）+ [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]]（Groupon 实证印证 5 误区第 4 条）形成"Agent 设计模式全景图"。**补完 01-ai-agents 现有"Harness 工程 + Loop + 端到端架构 + 任务拆解 + AI Native 组织"主线缺位的"吴恩达 4 模式 + Anthropic Workflow vs Agent 区分 + 三层落地路径 + 5 大误区"完整 Agent 设计模式方法论维度**。

- [[01-ai-agents/ThinkingAgent-Knock-Agent模式框架]] - 微信公众号「ThinkingAgent」2026-07-16 08:27 推送 / 作者 Knock / 核心参考吴恩达《Agentic Design Patterns》+ Anthropic《Building Effective Agents》+ Google Cloud《Agentic AI 指南》+ LangChain《Multi-agent》+ Microsoft《AutoGen》/ 原文链接 https://mp.weixin.qq.com/s/fegZl9TxIGFEmHCMnx2sTg：**核心命题**"Agent 的本质不是聊天，而是行动；把智能稳定、可控、可评估地嵌入企业运行"；**8 节点**（4 类型分级 / Reflection 自我修改 / Tool Use 工具使用 / Planning 先想后做 / Multi-Agent 团队协作 / Workflow vs Agent 区分 / 三层落地路径 / 5 大误区）；**5 金句**（"Agent 不是多说几句话，而是能接入真实系统，完成真实任务" / "大模型是 Agent 的'大脑'，工具是 Agent 的'手'" / "Tool Use 是 Agent 的能力入口，也是治理的起点" / "多 Agent 不是越多越好" / "企业不是拥有很多 Agent，而是拥有一套可以持续学习、持续执行、持续优化、持续治理的智能系统"）；**3 反直觉**（Agent 越强越要从半自主开始 / 简单任务用单 Agent 而不是多 Agent / Reflection 不能单独用）；**6 个对 Seetong 借鉴动作**（4 类型分级盘点 Seetong AI 助手所有 Skill / Reflection 配 Reviewer 子 Skill 循环 2-3 轮 / Tool Use 治理 8 项 / Planning 入 Skill 模板 / 单 Agent 优先 1-2 个"5 步能解决"复杂任务 / 三层路径定位当前在第 1 层 6-12 个月推到第 2 层）；**与 [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] **同作者 2 周内连发**——5 级组织维度 + 本文 5 误区 Agent 实施维度 = "AI Native 完整工程化框架"**⭐⭐⭐** + 与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/未来属于垂直领域Agent]] [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法]] [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] 强关联**
- [[01-ai-agents/ThinkingAgent-Knock-Agent模式框架-digest]] - 8 节点速查表 + 6 个对 Seetong 借鉴动作 + 5 金句 + 3 反直觉 + 4 类型对比表 + 关联 + 备注

## 多 Agent 编排 / Domain-Specific 专题(2026-07-03 新增)

> **晚点再听 LaterCast 2026-07-03 编译自 AI Engineer 大会 Justin Schroeder(StandardAgents CEO / Dmux / ArrowJS 作者)演讲《The Future Is Domain-Specific Agents》**;原视频 https://www.youtube.com/watch?v=spNAUEgq_A8;**核心命题**"未来企业 Agent 不会沿着'一个大模型吃下所有工具'的路线长大,而会拆成一组更小、更专、更容易控制的 **domain-specific agents**——composition over inheritance";**关键数据**(80%+ token efficiency / 2026 token 价格反转 IQ 调整后 +29% / 不调整 +76% / DeepSeek V4 Flash vs Fable 5 单任务便宜 137 倍 / 2026 H2 framework 多→ 2027 multi-agent orchestration 主流 / 销售团队递归 Agent 4 层 coordinator→4 子 Agent→法务下再拆 GDPR/OSHA);**4 大原语**(文件系统 / 沙盒执行 / hooks / rules 是企业 Agent 必备);**补完 01-ai-agents 现有"Harness 工程 + Loop 验证 + 端到端架构 + 任务拆解 + AI Native 组织 + 组织成熟度 + 行业落地案例"主线缺位的"多 Agent 编排具体形态(domain-specific 拆解 + 递归子 Agent + 4 大原语 + 2027 编排年)"维度**——本文是"形状/形态"补完,Leeka 是"怎么拆",阿里妹是"端到端 4 层 8 步",0xCodez 是"Harness 14 步",小龙虾是"什么时候选 Agent",Capihom-Avoca 是"垂直行业商业化",Multica 是"4 人 + 几十 Agent 极端样本",Knock 是"5 级组织成熟度";**与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 互补**——Leeka 关注"怎么拆",本文关注"拆出来什么形状(domain-specific + 递归子 Agent + 4 大原语)";**与 [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] 互补**——本文是"多 Agent 编排具体形态",阿里妹/0xCodez 是"单 Agent 端到端骨架";**与 [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] 强关联**——同主线"不存在通用 Agent";**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联**——Multica 4 人+几十 Agent 极端样本;本文提供"具体 Agent 形态(domain-specific + 递归子 Agent)";**与 [[01-ai-agents/Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca]] 强关联**——同主线"垂直行业落地";**与 [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] 强关联**——Knock 5 级组织成熟度;本文是 L3-L4 阶段的"多 Agent 编排具体形态";**与 [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] 强关联**——本文补完其"多 Agent 编排具体形态"维度

- [[01-ai-agents/未来属于垂直领域Agent]] - 微信公众号「晚点再听LaterCast」2026-07-03 推送(硅谷 AI 创业与科技播客总结类);**原始作者 Justin Schroeder(StandardAgents CEO / Dmux / ArrowJS 作者)**;**源演讲** AI Engineer 大会《The Future Is Domain-Specific Agents》原视频 https://www.youtube.com/watch?v=spNAUEgq_A8;**核心命题**"未来企业 Agent 不会沿着'一个大模型吃下所有工具'的路线长大,而会拆成一组更小、更专、更容易控制的 domain-specific agents——composition over inheritance";**关键数据**(80%+ token efficiency / 2026 token 价格反转 IQ 调整后 +29% / 不调整 +76% / DeepSeek V4 Flash vs Fable 5 单任务便宜 137 倍 / 2026 H2 framework 多→ 2027 multi-agent orchestration 主流 / 销售团队递归 Agent 4 层 coordinator→4 子 Agent→法务下再拆 GDPR/OSHA);**4 大原语**(文件系统 / 沙盒执行 / hooks / rules 是企业 Agent 必备);**5 段核心论证**(集成先卡/工具堆叠反噬/composition-over-inheritance/80%-token 效率 + 2026 token 反转/2027 多 Agent 编排主流化 + 4 大原语 + 递归子 Agent);**8 节点**(composition-over-inheritance / 80%token效率 / 2027编排年 / 4大原语 / 递归子Agent / 集成先卡 / 工具堆叠反噬 / 2026-token价格反转);**5 句金句**("2027 年基本上会是多 Agent 编排之年" / "Token 已经不再变便宜了" / "Agent 是确定性软件,它把模型产生的非确定性结果,用在某个目标上" / "我们不是靠给一个人一堆工具,把送上月球的" / "组合是继承的替代方案");**3 个反直觉点**(集成是生产环境第一关不是模型智商 / Skills 越多 Agent 越差 / 小 Agent 不是只暴露工具的服务器);**6 个对 Seetong 借鉴动作**(Seetong AI 助手按 domain-specific 拆 5 个小 Agent(设备分诊/反馈分诊/远程操作/添加设备/报警处理) / 递归子 Agent 用在报警处理 4 子 Agent(禽类/畜类/车/人 对照 7-02 1007107 BUG 修复) / Seetong 客服 SOP 拆 Skill + Agentic Workflow / hooks+rules 4 大原语在 Seetong AI 助手实现(高风险操作 hard-gate 人工 Approve) / Token 成本预警按"明年涨 1.5x"准备(不是降) / 集成先做 MCP 标准化(设备/反馈/工单/Logan/神策/友盟 6 内部系统 每个子 Agent 只挂需要的));**与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] [[01-ai-agents/Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca]] [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] 强关联**;**分类理由**:本文是"企业 Agent 架构选型(从单一巨型 Agent 走向多 Agent 编排) + 4 大原语"具体方法论,核心是 Agent 落地形态而非组织也不是 AI 行业战略;放 01-ai-agents 比 06-ai-tech 更贴切(与 Leeka/阿里妹/0xCodez/小龙虾/Multica/Capihom-Avoca/Knock 同主线),且补完现有"Harness/Loop/端到端架构/任务拆解/AI Native 组织/组织成熟度/行业落地案例"主线缺位的"多 Agent 编排具体形态(domain-specific 拆解 + 递归子 Agent + 4 大原语 + 2027 编排年)"维度;**透明玻璃自检**:wiki 6.6K(≤8K 字节)/ digest 2.7K(≤4K 字节)/ 节点 8(6-10)/ H2 5 wiki / H2 3 digest(≤5)/ 表格 0 wiki / 表格 1 digest(≤2)/ 0 陈词(无"显而易见""不言而喻""众所周知""具有重要意义") ⭐⭐⭐
- [[01-ai-agents/未来属于垂直领域Agent-digest]] - 8 节点速查表 + 5 关键数字 + 5 句金句 + 3 反直觉点 + 6 Seetong 借鉴动作 + 8 关联指针(Leeka/阿里妹/0xCodez/小龙虾/Multica/Capihom-Avoca/ThinkingAgent-Knock/从零设计生产级-Multi-Agent-Harness)

## Claude Code 团队 Agent 协作方法论专题（2026-07-06 新增）

> **Datawhale 编辑团队 2026-07-06 推送，编译自 Lenny's Podcast 访谈 Fiona Fung（Anthropic Claude Code 与 Cowork 工程与产品团队负责人，Boris Cherny「Claude Code 之父」与 Catherine Wu 都向她汇报）**——原视频 https://www.youtube.com/watch?v=Ybrl4FYM57c ；本文最大价值不只是 5 大方法论（spec 入仓 + 跨角色验证 + Agency-Accountability + Routines 异步调度 + IC 优先），更是 Fiona 坦诚"切换负荷还没搞定 + 孤独感用结伴编程午餐缓解但没真正解决"。**与 [[02-ai-coding/loonggg-Claude-Code-技能心法-11条建议]] [[02-ai-coding/Claude-Code首席设计师Meaghan-Choi工作流]] [[02-ai-coding/Claude-Code一周年回顾-Boris-Cat]] [[02-ai-coding/Claude-Code-主动式Agent-Routines]] 形成"Claude Code 团队 4 视角"**——Boris（之父视角）+ Meaghan（首席设计师视角）+ loonggg（Skill 心法视角）+ Fiona（管理者视角，本文）；**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 同主线"AI Native 组织"**——形成"主流大厂样本（Anthropic）vs 极端样本（Multica 4 人+几十 Agent）"对照；**与 [[03-productivity/WonderLearner-Alice-Claude-Code之父的新洞察-揭示AI对团队岗位的真正冲击]] 镜像**——WonderLearner 是 Boris 视角的"AI 对团队岗位冲击"，本文是 Boris 老板 Fiona 的对应视角。

- [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法]] - 微信公众号「Datawhale」2026-07-06 推送（**访谈 Fiona Fung**，编辑 Datawhale；**一手来源** Lenny's Podcast 访谈 https://www.youtube.com/watch?v=Ybrl4FYM57c ；Fiona 管理 Anthropic Claude Code + Cowork 团队 Boris Cherny 与 Catherine Wu 都向她汇报）：**核心命题**"Anthropic 工程师人均代码产出涨到 8 倍，靠的不只是模型变强，还有一整套配套的协作方法论——把'什么算好'写进 spec，把自由和责任绑定，把管理者的日常判断模板化成可以自动运行的 Routine，把新晋管理者先按回 IC 的位置；但这套方法论并不完整——协作中的孤独感用结伴编程午餐缓解却没有真正解决，并行 Agent 带来的切换负荷 Fiona 自己说'还没搞定'"；**6 大章节**（验证取代编写 / 跨角色验证 / Agency-Accountability + Bad-Sad 分级 + Motion-vs-Progress / Routines 异步调度 / 切换负荷与孤独感未解决 / IC 优先 + 双击依赖层）；**10 节点**（验证取代编写 / spec入仓 / TDD回归 / 跨角色验证 / Agency-Accountability / Bad-Sad分级 / Motion-vs-Progress / Routines异步调度 / Switching-Cost-Unresolved / IC优先）；**6 个关键数字**（**8 倍** 工程师人均每季度代码产出 / **20 个** Fiona 团队成员同时运行 Agent 数量 / **一半时候是错的** AI 生成数据分析被数据科学家否决的比例 / **10 个** 并行 Claude 实例典型数量 / **1 个月** Claude Code 远程会话月度回顾周期 / **0 个** 关于切换负荷的解决方案）；**5 句金句**（"允许犯错是必要的，只要每次犯的是新错误"/"不要把动作误当成进步"/"现在有了 Routines，几乎是在让一个 Agent 帮她生成 prompt 和 PR"/"如果一个管理者一上来就急着打开管理工具箱，容易造成过多的审批层级"/"哪怕模型再强，工程师依然要花时间'双击'自己所依赖的那一层"）；**3 个反直觉点**（快不等于好 8 倍产出靠的是慢方法论回归 / 自由必须配责任 Agency-Accountability 捆绑 / 管理者要先做 IC 身份回归）；**6 个对 Seetong 借鉴动作**（spec 入仓 + AI 评审 Seetong 化 / Bad/Sad 分级入 Seetong 质量体系 / Motion-vs-Progress 入 Seetong AI 助手评估 衡量"采纳率"不衡量 Codex 调用次数 / 结伴编程午餐试 Seetong 缓解孤独感 / IC 优先试 Seetong 新晋管理 / 承认"还没解决"作为 Seetong AI 助手路线图诚实信号 "已搞定/试点中/未解决"三档公示）；**与 [[02-ai-coding/loonggg-Claude-Code-技能心法-11条建议]] [[02-ai-coding/Claude-Code首席设计师Meaghan-Choi工作流]] [[02-ai-coding/Claude-Code一周年回顾-Boris-Cat]] [[02-ai-coding/Claude-Code-主动式Agent-Routines]] 形成"Claude Code 团队 4 视角"**——本文补完现有"工程师视角（Boris）+ 首席设计师视角（Meaghan）+ Skill 心法视角（loonggg）"缺位的"管理者视角（Fiona）"维度；**与 [[03-productivity/WonderLearner-Alice-Claude-Code之父的新洞察-揭示AI对团队岗位的真正冲击]] 镜像**——本文是 Boris 老板 Fiona 的对应视角；**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 同主线**——形成"主流大厂样本（Anthropic Claude Code 团队）vs 极端样本（Multica 4 人+几十 Agent）"对照；**与 [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] 强关联**——本文是 L4-L5 阶段的"Claude Code 团队实证"；**与 [[03-productivity/Laurel-CPO-Jiaona-Zhang-公司OS]] 同主线**——Laurel 谈"公司 OS 怎么搭"，本文谈"Claude Code 团队怎么跑"；**与 [[03-productivity/快刀青衣-OpenAI高管教练四层能力]] [[03-productivity/HBR-China-为什么越来越多顶级领导者开始认真学哲学]] [[03-productivity/宁向东-企业家凭什么能看见别人看不见的机会]] 同主线**——同"AI 时代个人/团队能力升级"，本文给"管理者 + 团队协作"维度的具体方法论；**与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 强关联**——本文"验证取代编写"是 Loop 验证在跨角色场景的扩展；**分类理由**：本文是"AI Native 团队 Agent 协作方法论 + Claude Code 团队实战反思"——核心是 Agent 协作与团队工作方式（不是 AI Coding 工具方法论）；放 **01-ai-agents** 比 02-ai-coding 更贴切（与 Claude Code 团队主线同分类），且补完现有主线偏"工程师视角"+"首席设计师视角"+"Boris 视角"缺位的"Fiona 视角 + 管理者视角 + 协作反思视角"维度；**透明玻璃自检**：wiki 6.8K(≤8K)/ digest 3.5K(≤4K)/ 节点 10 wiki / 节点 10 digest(6-10)/ H2 5 wiki / H2 5 digest(≤5)/ 表格 0 wiki / 表格 1 digest(≤2)/ 0 陈词 ⭐⭐⭐
- [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法-digest]] - 10 节点速查表 + 6 关键数字 + 5 句金句 + 3 反直觉 + 6 Seetong 借鉴动作 + 强关联（Claude Code 团队 4 视角 + 主流 vs 极端样本对照 + 哲学/认知/Loop 同主线）

## AI Factory / Agent 产品方向专题(Capihom 编译主线 2026-07-07 新增)

> **Capihom 编译主线（微信公众号「晚点再听LaterCast」硅谷 AI 创业播客总结类）汇总**：Groupon AI Factory（Masha Sharma 实证）+ Avoca 上门服务 Agent + Codex 产品工作形态 + Greg Isenberg "Agent 新一代 SaaS" + Multica 极端样本 + 小龙虾 OpenClaw 价值边界 = "企业实证+创始人方法论+产品工作+极端样本+工具边界"5 视角

- [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] - 微信公众号「晚点再听LaterCast」2026-07-07 / Capihom 编译 Masha Sharma Groupon AI Factory 实证
- [[01-ai-agents/Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca]] - 微信公众号「Capihom」Avoca 上门服务 Agent 案例
- [[01-ai-agents/Greg-Isenberg-AI-Agent-新一代SaaS]] - 微信公众号「Capihom」2026-07-08 / Greg Isenberg Startup Ideas Podcast 编译 / **原视频** https://www.youtube.com/watch?v=83fWzQSWB10 ;**核心命题**"Agent SaaS 卖的不是软件 license,是一份原本由人完成的工作";**关键数字**(**5 特征** 工作流筛选 / **20 工作清单** / **10-20 次** 旁听员工 / **7 件事** Agent spec / **4 种最小 Agent** / **30 天计划** Day 1-7 + Week 2-4);**5 段核心论证**(产品定义 工作≠软件 / 工作流筛选 / 旁听员工 / 最小 Agent / 信任+试点);**8 节点**(SaaS 卖工作 / 5 特征工作流筛选 / 甜点区 / 旁听员工 10-20 次 / Agent spec 7 件事 / 4 种最小 Agent / 控制台评测建立信任 / 30 天试点计划);**6 句金句**("SaaS 卖软件,Agent SaaS 卖工作" / "产品不是那个 Agent,产品是它接手的那份工作" / "一个好 Agent,应该比初级员工更稳定,比外包更便宜" / "在你开始写提示词、开始写代码之前,先旁听一个真正做这份工作的人" / "先从一个可预测路径开始,只在判断能创造价值时再加入判断" / "Agent 做工作,但 wrapper 创造信任");**3 个反直觉点**(产品不是 Agent 而是 Agent 接手的那份工作 / 甜点区不是"完全自主"是"中间那块重复+烦+一点判断" / 旁听员工比写 prompt 重要);**6 个对 Seetong 借鉴动作**(Seetong 内部"卖工作"清单 列 20 个重复工作 5 维打分选最小 Agent 切入点 / 客服"接住整份工作"路线图 / 销售/产品旁听 10-20 次录屏 / Seetong AI 助手最小 Agent 选型 推荐分流型反馈分诊 / Seetong Agent spec 7 件事模板写入 skill.md 顶部 / Seetong 控制台+评测 今日处理 N 条+转人工率 Y%);**与 [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] 强关联**——Groupon Masha 视角+Greg 创始人视角 = 企业实证+创始人方法论 双视角;**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] 强关联**——Harness OS 类比 → 本文"Agent 接触现有软件"是 OS 类比的具体化;**与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联**——验证闸门 → 本文"控制台+评测"是 Loop 验证的产品化;**与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 强关联**——5+1 积木 → 本文 4 种最小 Agent 是 Loop 渐进思路的精简版;**与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 强关联**——任务拆解视角 vs Greg 硅谷产品方法论 = 互补;**与 [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] 强关联**——"什么时候选 Agent"（该不该）vs Greg "怎么卖"（产品方向）= 决策树前后两段;**分类理由**:本文是"AI Agent 商业模式+产品方向"主线 同 Capihom 编译主线放 01-ai-agents;**透明玻璃自检**:wiki 6.3K(≤8K)/ digest 2.4K(≤4K)/ 节点 8/H2 5/表格 1/0 陈词 ⭐⭐⭐
- [[01-ai-agents/Greg-Isenberg-AI-Agent-新一代SaaS-digest]] - 5 段核心论证速查表 + 8 节点 + 6 句金句 + 3 反直觉 + 5 关键数字 + 6 Seetong 借鉴动作 + 6 强关联 + 备注限制

## Harness 学术原典 / RSI 框架专题(2026-07-08 新增)

> **微信公众号「Datawhale干货」2026-07-08 推送,作者翁荔(Lilian Weng)编译**;**原文链接** https://lilianweng.github.io/posts/2026-07-04-harness/;**翁荔 = 2023 年那条被引最广的 Agent 公式("Agent = LLM + 记忆 + 工具 + 规划 + 行动")的提出者 + 前 OpenAI 安全研究副总裁 + 现 Thinking Machines Lab 联合创始人 + Lil'Log 博客主理(Google Scholar 引用 5 万+)**;**核心命题**"Harness 是包裹在裸模型和真实场景之间的'操作系统'——RSI(递归自我改进)近期路径不靠'模型改自己权重',靠 Harness Engineering 演进到'元方法论';优化对象会从 prompt→上下文→工作流→harness 代码→optimizer 代码 5 段路径推进";**关键数字**(**5 段优化路径** prompt→上下文→工作流→harness 代码→optimizer 代码 / **3 类自动化优化** ACE 工作记忆 / MCE 反思搜索 / Meta-Harness 搜代码 / **3 种设计模式** 工作流 / 文件 / 子 Agent / **DGM 在 SWE-bench 20%→50%** Darwin Gödel Machine / **3 类约束划分** 硬编码 / 模型判断 / 运行时反馈);**5 段核心论证**(Harness 重要性 = 模型重要性 / 3 种设计模式 / 5 段优化路径 / RL 优化 reward hacking 风险 / 人在抽象栈高层);**补完 01-ai-agents 现有"Harness 工程 + Loop + 端到端架构 + 任务拆解 + AI Native 组织 + 组织成熟度 + 行业落地案例"主线缺位的"学术原典 + RSI 框架 + 5 段优化路径 + 3 类自动化方法 + reward hacking 风险"维度**——本文是"理论框架"补完,[[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] 是"X 14 步路线图",[[01-ai-agents/HarnessEngineering企业级实战]] 是"阿里 25%→90%",[[01-ai-agents/Harness工程AgentLoop]] 是"5 工程决策",[[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] 是"12 专家 + DAG",[[02-ai-coding/字节跳动洪定坤-AI-Coding的实践与探索]] 是"3×3×100 实验",[[02-ai-coding/Code-is-cheap-AI-Native-五倍效率]] 是"水流理论";**与 [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] 强关联**——本文"5 段优化路径"对应 14 步路线图"harness 代码→optimizer 代码"段;**与 [[01-ai-agents/HarnessEngineering企业级实战]] 强关联**——阿里 25%→90% 印证本文"Harness 重要性 = 模型重要性";**与 [[01-ai-agents/Harness工程AgentLoop]] 强关联**——5 工程决策 + 4 失效场景印证 3 种设计模式;**与 [[02-ai-coding/Code-is-cheap-AI-Native-五倍效率]] 强关联**——水流理论 + 6 种 checkpoint 印证"Harness 应该刻意简洁通用";**与 [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] 强关联**——12 专家 + DAG 并行印证"子 Agent 与后端任务";**与 [[02-ai-coding/字节跳动洪定坤-AI-Coding的实践与探索]] 强关联**——3×3×100 实验印证"RL 优化 Harness 风险";**与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联**——验证闸门印证 reward hacking 风险;**与 [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法]] 同主线**——本文"翁荔学术原典 + RSI 框架"视角 + Anthropic 团队"管理者视角"形成 Harness 主题"理论 + 实战"双视角;**与 [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] 强关联**——Groupon 工程主管视角 + 翁荔学术视角 形成"企业实证 + 理论框架"双视角;**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联**——4 人+几十 Agent 极端样本 + 翁荔学术原典 形成"主流大厂 vs 极端样本 vs 学术理论"三视角;**与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 强关联**——任务拆解视角 + 翁荔学术视角 形成"工程方法论 + 学术理论"双视角;**与 [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] 强关联**——"什么时候选 Agent" + "Harness 怎么被优化"形成"该不该用 + 怎么用好"完整决策树;**与 [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 强关联**——单 Agent 端到端 4 层 8 步 + 翁荔"harness 操作系统类比"形成"端到端骨架 + 理论框架"双视角

- [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] - 微信公众号「Datawhale干货」2026-07-08 推送 / 翁荔(Lilian Weng)编译;**原文链接** https://lilianweng.github.io/posts/2026-07-04-harness/;**核心命题**"Harness 是包裹在裸模型和真实场景之间的'操作系统'——RSI(递归自我改进)近期路径不靠'模型改自己权重',靠 Harness Engineering 演进到'元方法论';优化对象会从 prompt→上下文→工作流→harness 代码→optimizer 代码 5 段路径推进";**关键数字**(**5 段优化路径** prompt→上下文→工作流→harness 代码→optimizer 代码 / **3 类自动化优化** ACE 工作记忆 / MCE 反思搜索 / Meta-Harness 搜代码 / **3 种设计模式** 工作流 / 文件 / 子 Agent / **DGM 在 SWE-bench 20%→50%** Darwin Gödel Machine / **3 类约束划分** 硬编码 / 模型判断 / 运行时反馈);**5 段核心论证**(Harness 重要性 = 模型重要性 / 3 种设计模式 / 5 段优化路径 / RL 优化 reward hacking 风险 / 人在抽象栈高层);**8 节点**(Harness 定义 / 操作系统类比 / 3 种设计模式 / 5 段优化路径 / 3 类自动化优化 / RL reward hacking 风险 / Harness 内部化预测 / 人在抽象栈高层);**5 句金句**("harness 是包裹在基础模型外面的系统,负责编排执行过程" / "harness engineering 会朝'元方法论'的方向演进——优化的是获得更好答案的机制本身,而不只是答案" / "成熟的 harness 反过来让模型自我改进的 auto-research 循环变得可能,而更聪明的模型也能防止 harness 被过度设计" / "很多 harness 层的改进可能会被内化进核心模型的行为里,但与外部上下文和工具的接口应该会保留下来" / "人应该往抽象栈的更高层移动,而不是被从循环里挪走");**3 个反直觉点**(真正决定 AI 能力的是 Harness 不是模型 Claude Code/Codex 印证 / 优化 harness 反而是 RSI 近期路径 而非"模型直接改自己权重" / Harness 内部化 → 真正有效的 harness 看起来"什么都没做");**6 个对 Seetong 借鉴动作**(CLI 工具分类体检 10 类工具盘点识别缺哪一类 / 工作流自动化优先 5+1 积木 5 积木+1 拒绝机制 / 文件系统作为持久记忆 状态文件 spec/codemap 替代"全塞上下文" / 5 段优化路径对照 自评 Seetong AI 助手当前在哪一段 / Harness 内部化季度复盘 删被模型内化的老 prompt/重写限制模型能力的 harness / 人在抽象栈高层 主人+黄松佳+谭伟+张威按 Harness 设计评审+边界设定角色走 不写细节);**与 [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] 强关联**——本文"5 段优化路径"对应 14 步路线图"harness 代码→optimizer 代码"段;**与 [[01-ai-agents/HarnessEngineering企业级实战]] 强关联**——阿里 25%→90% AI 代码率印证本文"Harness 重要性 = 模型重要性";**与 [[01-ai-agents/Harness工程AgentLoop]] 强关联**——5 大工程决策 + 4 失效场景印证 3 种设计模式;**与 [[02-ai-coding/Code-is-cheap-AI-Native-五倍效率]] 强关联**——水流理论 + 6 种 checkpoint 印证"Harness 应该刻意简洁通用";**与 [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] 强关联**——12 专家 + DAG 并行印证"子 Agent 与后端任务";**与 [[02-ai-coding/字节跳动洪定坤-AI-Coding的实践与探索]] 强关联**——3×3×100 实验印证"RL 优化 Harness 风险";**与 [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联**——验证闸门印证 reward hacking 风险;**与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 强关联**——5+1 积木印证"工作流自动化模式";**与 [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法]] 同主线**——本文"翁荔学术原典 + RSI 框架"视角 + Anthropic 团队"管理者视角"形成 Harness 主题"理论 + 实战"双视角;**与 [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] 强关联**——Groupon 工程主管视角 + 翁荔学术视角 形成"企业实证 + 理论框架"双视角;**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 强关联**——4 人+几十 Agent 极端样本 + 翁荔学术原典 形成"主流大厂 vs 极端样本 vs 学术理论"三视角;**与 [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 强关联**——任务拆解视角 + 翁荔学术视角 形成"工程方法论 + 学术理论"双视角;**与 [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] 强关联**——"什么时候选 Agent" + "Harness 怎么被优化"形成"该不该用 + 怎么用好"完整决策树;**与 [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 强关联**——单 Agent 端到端 4 层 8 步 + 翁荔"harness 操作系统类比"形成"端到端骨架 + 理论框架"双视角;**分类理由**:本文是 Harness 主题**学术原典 + RSI 框架**视角(区别于实战派:阿里/腾讯/字节/0xCodez);补完 01-ai-agents 现有 Harness 实战主线缺位的"理论框架 + 5 段优化路径 + 3 类自动化方法 + reward hacking 风险"维度;翁荔是 2023 年那条被引最广的 Agent 公式("Agent = LLM + 记忆 + 工具 + 规划 + 行动")的提出者,本文是她在 Harness 主题上的**正式长文**;**透明玻璃自检**:wiki 6.1K(≤8K 字节)/ digest 2.7K(≤4K 字节)/ 节点 8(6-10)/ H2 5 wiki(≤5)/ 表格 1 wiki(≤2)/ 0 陈词(无"显而易见""不言而喻""众所周知""具有重要意义") ⭐⭐⭐
- [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进-digest]] - 5 段核心论证速查表 + 8 节点 + 5 句金句 + 3 反直觉 + 5 关键数字 + 6 Seetong 借鉴动作 + 8 强关联 + 备注限制

## WorkBuddy Harness / Context / Loop 一体化专题（2026-07-12 新增）

> **微信公众号「Founder Park」2026-07-12 推送；作者 Anne（WorkBuddy 团队策略产品经理）**：这篇不是单一公司案例，也不是纯理论综述，而是少见的“产品视角一体化解释”——把 Function Call / MCP / Skill / Plugin、Context Engineering 五动作、Memory 准入、Harness 三能力与五层结构、Loop 组件和业务正确性验证缺口串成一条完整 Agent 产品化链路。**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]]（理论原典） + [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]]（工程实战） + [[01-ai-agents/Loop-Engineering-验证才是瓶颈]]（验证边界）形成三段互补。**

- [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] - 微信公众号「Founder Park」2026-07-12 推送 / 作者 Anne（WorkBuddy 团队策略产品经理）；**核心命题**“模型决定能力上限，上下文和 Harness 决定能否稳定落地”；**关键结构**（无状态模型 / 工具调用协议 / MCP 三原语 / Skill-Plugin 分层 / 上下文五动作 / 长期记忆准入 / Harness 三能力 / 五层 Harness / Loop 组件 / 业务验证缺口）；**5 段核心论证**（模型只是函数 / 能力层必须分层 / Context 不是堆 token / Memory 与 Skill 必须分开 / 自治度必须和可验证性对齐）；**6 个对 Seetong 借鉴动作**（统一词汇表 / Context 五动作检查表 / Memory 与 Skill 硬切分 / 先补反馈层 / Loop 必须和验证器绑定 / 先挑高 Harnessability 模块试点）；**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] 强关联**；**分类理由**：这是产品视角的一体化 Agent 工程解释层，补完 01-ai-agents 主线里“理论 -> 实战 -> 验证”之间缺失的结构层。
- [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent-digest]] - 5 段核心论证速查表 + 10 节点 + 5 关键结构 + 6 Seetong 借鉴动作 + 关联与备注

## Graph Engineering / LangGraph / 拓扑决策专题（2026-07-27 新增）

> **Graph Engineering / LangGraph / 拓扑决策专题**：这里收录两类材料：一类把“Graph Engineering”从名词热度拉回工程判断，重点是按真实数据依赖画边、把节点/边契约化、把“图 vs Harness”分界做成选型规则；另一类偏入门解释，重点是 Loop 与 Graph 的关系、节点/状态/路由/审阅四个模块和可照抄模板。它补完 01-ai-agents 现有主线里偏 Harness / Loop / 多 Agent 落地、缺少“拓扑决策与图编排解释层”的一块。**叶小钗 7/30 补完“保守派视角”**：本文叶小钗明确"现阶段 Graph 没有太大深入价值"——与市场鼓吹 Graph 趋势相反，提供"先跑 Loop 不盲目追 Graph"的实操派立场。

- [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]] - 微信公众号「AI工程化」2026-07-23 推送（作者 winkrun）：**核心命题**"Graph Engineering 不是比 Prompt / Harness / Loop 更新的东西，而是把 Agent 的真实依赖关系显式画出来——只有下一步真的读取上一步输出时，边才成立；能预画路径的任务用图，路径本身需要探索的任务用 Harness"；**8 节点**（线性Agent是退化图 / 节点契约 / 数据契约边 / 钻石拓扑 / 验证器节点 / 有环图 / 动态Send / 图-vs-Harness）；**与 [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[02-ai-coding/Claude-Code动态工作流-让AI自己写Harness-这事靠谱吗]] 强关联**；**分类理由**：放 `01-ai-agents`，因为核心是 Agent 编排、状态机和任务选型，不是某个 coding 工具的使用技巧。
- [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西-digest]] - 8 节点速查表 + 3 个关键模式 + 3 个反直觉点 + 5 个借鉴动作 + 备注与限制
- [[01-ai-agents/AdrianPunk115-Graph-Engineering-从0到1小白完整教程]] - X Article / Adrian Punk（@AdrianPunk115）2026-07-26：**核心命题**"Graph Engineering 不是让 Loop 失效，而是把多个 Loop、工具节点、验证节点和人工节点按状态与路由组织起来；真正要学的不是画图，而是让一群会偏移的 AI 节点按契约交接、验证和停止"；**8 节点**（Graph是Loop上层结构 / Graph准入阈值 / 节点存在性检验 / 共享状态契约 / 路由代码化 / 独立审阅节点 / 写权限收口 / 小Graph串联）；**与 [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]] 强关联**；**分类理由**：本文是 Graph Engineering 大众解释版和模板页，核心是 Agent 编排与多 Loop 协作，放 `01-ai-agents`。
- [[01-ai-agents/AdrianPunk115-Graph-Engineering-从0到1小白完整教程-digest]] - 8 节点速查 + Graph 准入四问 + 4 条工程规则 + 5 个坑 + 5 个 MyAIWiki/Seetong 借鉴动作
- [[01-ai-agents/叶小钗-Agent-Loop-vs-Graph-Engineering]] - 微信公众号「叶小钗」2026-07-30 推送（作者 叶小钗 / 公众号同名 / 自我标签 1-3-25 / 成都 TGO 7 组组长 / 协助几家公司做 AI 原生组织落地 / 原文链接 https://mp.weixin.qq.com/s/ZFGJPB3PPZf-5kFlTaL3Tg）：**核心命题**"Agent Loop 与 Graph Engineering 不是替代关系，而是不同层面对'怎么让 AI 系统稳定、可控、高效地干活'的同一回答——Loop 是管理层方法论（隐性 SOP 显性化为代码），Graph 是工程架构层（节点之间的数据流 + 依赖关系 + 容错机制）；现阶段 Graph 没有太大深入价值"；**8 节点**（AI炒冷饭循环 / Agent-Loop复盘 / Graph-Engineering-定义 / Node-Edge模型 / 数据依赖≠执行顺序 / 线性流程是退化图 / Graph-适用边界与代价 / Loop-vs-Graph-本质）；**5 关键金句**("AI 是出了名的喜欢炒冷饭行业"/"Loop Engineering 是设计一套外部系统，让 Agent 在无人持续干预的情况下自动完成【接收任务→执行→检查→决策下一步】的完整闭环"/"执行顺序不等于数据依赖——代码里的先后顺序只代表什么时候执行，图里的边代表谁需要谁的结果"/"Loop 解决一个 Agent 反复干到合格；Graph 解决多个执行单元怎么分工、交接、验证"/"技术是手段，解决问题才是目的")；**3 个反直觉点**（Graph 不是新东西 / 执行顺序 ≠ 数据依赖 / AI 炒冷饭循环）；**6 个对 Seetong 借鉴动作**（先跑 Loop 不盲目追 Graph / Node-Edge 模型用作 Skill 拆解参考 / 执行顺序 ≠ 数据依赖 判定法 / Graph 适用边界自检 / 不炒冷饭 / 技术是手段解决问题才是目的）；**与 [[01-ai-agents/AI-团队协作-Loop-SDD]] [[02-ai-coding/叶小钗-AI原生组织方法论-2026版]] [[02-ai-coding/生产级Agent全景]] 同作者叶小钗主线**；**与 [[01-ai-agents/AdrianPunk115-Graph-Engineering-从0到1小白完整教程]] [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]] [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]] [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联**——形成"叶小钗保守派 vs 市场鼓吹 Graph 派"双视角对照；**分类理由**：本文是"Agent Loop vs Graph Engineering"对比性观点文章，核心是 AI Agent 架构模式与工程实践，与现有 01-ai-agents 主线同"Loop / Harness / Graph / Agent 架构"分类，补完 7/27 Graph 专题缺位的"叶小钗保守派视角"维度；**证据边界**：文章为作者个人观点 + 实操经验，无具体实验数据 / A/B 测试 / 量化对比；作者立场偏保守（"现阶段 Graph 深入价值不大"）与同期市场鼓吹 Graph 趋势相反；7/18 Peter Steinberger 推文只是提问不代表 OpenClaw 团队立场已转向 Graph；**透明玻璃自检**：wiki 8.0K(≤8K) ✓ / digest 4.0K(≤4K) ✓ / 节点 8(6-10) ✓ / H2 5(≤5) ✓ / 表格 0(≤2) ✓ / 0 陈词 ⭐⭐⭐
- [[01-ai-agents/叶小钗-Agent-Loop-vs-Graph-Engineering-digest]] - 8 节点速查表 + 5 句核心金句 + 3 反直觉点 + 6 个对 Seetong 借鉴动作 + 9 关联 + 备注与限制

## Claude Code 子 Agent / 上下文切分专题（2026-07-27 新增）

> **微信公众号「架构师带你玩转AI」2026-07-22 23:17 推送；作者 AllenTang**：这篇文章把 Claude Code 的多 Agent 机制从“分工协作”拉回到底层运行时设计。核心不是多几个更聪明的 Agent，而是把大任务搬到多个干净上下文里：父 Agent 负责规划和汇总，子 Agent 在新桌子上读材料、只回最终结论。它补完 01-ai-agents 现有主线里“多 Agent 形状 / 图拓扑 / Harness 工程”之间缺少的“子 Agent runtime 原语”这一层。

- [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]] - 微信公众号「架构师带你玩转AI」2026-07-22 23:17 推送（作者 AllenTang）：**核心命题**"多 Agent 协作切分的不是能力，而是上下文——父 Agent 负责规划与汇总，子 Agent 在全新上下文里处理局部大材料，最后只把最终结论带回"；**8 节点**（上下文切分优于能力切分 / 编排者执行者互补权限 / Task工具委派接口 / 子Agent定义三读者 / 新桌子效应 / 最后一条消息回传 / 权限交集裁剪 / 模型即调度器）；**与 [[01-ai-agents/OpenClaw-vs-Hermes-多-Agent-架构设计]] [[02-ai-coding/Claude-Code动态工作流-让AI自己写Harness-这事靠谱吗]] [[01-ai-agents/未来属于垂直领域Agent]] [[01-ai-agents/图工程-Graph-Engineering-来了-LangChain说不是新东西]] [[01-ai-agents/从零设计生产级-Multi-Agent-Harness]] [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] 强关联**；**分类理由**：虽然案例来自 Claude Code，但讨论对象是多 Agent runtime、权限模型和上下文隔离，因此归到 `01-ai-agents`。
- [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作-digest]] - 8 节点速查表 + 4 条设计规则 + 6 个借鉴动作 + 关联与备注

## AI Factory / 企业 Agent 落地实证专题(2026-07-07 新增)

> **晚点再听 LaterCast 2026-07-07 编译自 Augmented U 节目《Building the AI-Native Enterprise, Agent Crews and the AI Factory | Interview with Masha Sharma》**——原视频 https://www.youtube.com/watch?v=pQj8qOyan-Q ；受访嘉宾 **Masha Sharma**（Groupon VP of Engineering / 工程师+产品+CTO+创始人背景 / 曾在 Avenue One 把公司做到 10 亿美元估值 / 现负责把 Groupon 商家体验改造成 AI-first growth engine）；本文是 Groupon 把 AI-native 落地为"AI Factory 生产线"的完整企业实证——**truth layer 供料 + Agent 生成 + eval 挑错 + insight 回流**，与 Anthropic Claude Code 团队（Fiona 视角）和 Multica 4 人+几十 Agent 极端样本形成"主流大厂样本 / 极端样本 / 企业实证"3 视角对照；补完 01-ai-agents 现有"AI Native 组织 / 组织成熟度 / Harness 工程 / Loop / 任务拆解"主线缺位的"Truth Layer + AI-readable Manifest + 业务专家持续写规则 + Eval 接回业务规则"维度；与 [[01-ai-agents/未来属于垂直领域Agent]] 同公众号主线——本文是"Groupon 一家企业实证"，那篇是"未来形态预测"。

- [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] - 微信公众号「晚点再听LaterCast」2026-07-07 推送（作者 Capihom；**一手来源** Augmented U 节目《Building the AI-Native Enterprise》/ 受访 Masha Sharma Groupon VP / 原视频 https://www.youtube.com/watch?v=pQj8qOyan-Q）：**核心命题**"AI-native 公司不是'加了 AI 的公司'，是先改组织图、再配 truth layer 与 eval 的公司——任务交给 Agent 执行，人负责指挥和审阅；先让一个小循环跑起来，比开会先定完整方案重要得多"；**关键数字**（**2027 时间表** Groupon 承诺到 2027 年成为 AI-native 公司 / **10 亿美元估值** Masha Avenue One 背景 / **几分钟上线** 材料齐全小商家从"有活动想法"到"活动已上线"只需几分钟 / **20 服务×3 deal=60** 按摩类别评估方法：20 种服务 → 60 个 deal 看上下文捕捉 / **Reiki massage 偏得厉害** eval 暴露按摩类别规则漏洞的标志性案例）；**5 段核心论证**（AI-native 先改组织图 / 每个职能都要能动手搭 Agent / 把小商家上线路走通 / Truth layer 决定 Agent 能不能进生产 / Eval 把生成结果接回业务规则）；**Build vs Buy 新原则**——"基础设施可以买，能形成 unfair advantage 的业务环节要自己建，尤其是 eval，那一层不能外包"；**speedboat 模式**——业务+工程 2-3 人小队一起搭、一起集成、一起上线（"成为 builder，不是 vibing 一个原型然后放在那里。成为 builder，意味着你要 ship"）；**Truth Layer + AI-readable Manifest**——每个类别（激光脱毛/按摩等）由对应服务领域的业务专家维护权威 source of truth，做成 AI-readable manifests；deal 表现能追到 playbook 里某次具体编辑（错了能回源头改）；**Eval 双阶段上线**——早期系统保持开放让团队学习 pattern match，学到足够多后才划门槛（什么指标触发 human review，什么允许全自动）；Groupon 还跑 weekly quality control agents 持续监测；**自主 Agent 规模双刃剑**——吸引力来自规模风险也来自规模；小比例 customer rollout 控制 blast radius（"先让系统暴露错误，再用门槛决定什么时候放手，最后才扩大自动化比例"）；**领导者自搭 OS**——Masha 自己的 7 维 OS（stakeholder/strategy/vision/metrics/source of truth/direct reports/决策记录）；4 周自己写 2-3 张 code audit tickets；"不要把理解 AI 的责任委托给 AI 团队"；**8 节点**（AI-native组织图 / 每个职能都能构建 / speedboat小队 / build-vs-buy倾向自建 / Truth-layer / Category-playbook-manifest / eval回流业务规则 / 自主Agent规模双刃剑 / 领导者自搭OS / 高管必须自己用AI）；**5 句金句**（"AI 原生意味着，工作由 Agent 完成，人类负责指挥和审阅"/"成为 builder，不是 vibing 一个原型然后放在那里。成为 builder，意味着你要 ship"/"我们为每个类别建立了权威 source of truth，比如激光脱毛或按摩，由对应服务领域的专家来维护"/"我们把 insight 按服务层级聚合和量化，然后就能看到：Reiki massage 这里我们偏得很厉害"/"不要把你对 AI 的理解委托给团队"）；**3 个反直觉点**（AI-native 公司先改的不是产品是组织图 / eval 修的不是 prompt 是 source of truth / 高管自己用 AI 才是 AI 团队最好的训练）；**6 个对 Seetong 借鉴动作**（AI-native 组织图体检 找出 5 个还是"业务提需求-工程写 PRD"老链路的岗位 / 每个职能搭 1 个最小 Agent 客服+产品+测试+运营 各 1 个 Skill 1 周 ship 到 staging / 小商家上线路 AI 化 设备添加从"填 5 张表"到"对话一句话" / Truth Layer 沉淀 设备配置+报警规则+反馈分类的 source of truth → AI-readable manifests / Eval 接回业务规则 设备分诊+反馈分诊 eval suite 每周跑 quality control agents / 主人先搭自己的 OS 7 维 OS + 月报加"AI 做的决策数 vs 主人亲自做的"指标）；**与 [[01-ai-agents/未来属于垂直领域Agent]] 同公众号主线**——本文"Groupon 一家企业实证" + 那篇"未来形态预测"，两者是现在与未来对照；**与 [[01-ai-agents/Datawhale-Claude-Code之父的老板-Fiona-Fung-Agent协作方法]] 同主线**——Groupon 实证（工程主管视角）+ Anthropic 实证（管理者视角）= AI Native 团队"主流大厂样本双视角"；**与 [[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]] 强关联**——本文是 Knock 5 级模型 L3-L4 阶段的"Groupon AI Factory 实证"；**与 [[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]] 同主线**——形成"主流大厂样本（Groupon/Anthropic）vs 极端样本（Multica 4 人+几十 Agent）"对照；**与 [[03-productivity/Laurel-CPO-Jiaona-Zhang-公司OS]] 互补**——Laurel 给方法（6 步+Captain model），本文给 Groupon 实证；**与 [[02-ai-coding/Addy-Osmani-Loop-Engineering]] 强关联**——本文"先让一个小循环跑起来"对应 Loop 5+1 积木最小可用版；**与 [[01-ai-agents/腾讯-AI-Agent-Skill-测评方案落地]] [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] [[01-ai-agents/Leeka-Task-Decomposition-Agentic-Workflow]] 强关联**——同"评测+知识库结构化+任务拆解"主线；**与 [[01-ai-agents/Capihom-AI-Agent帮上门服务多接单-YC-Root-Access-Avoca]] [[02-ai-coding/Capihom-OpenAI-Codex-Andrew-Ambrosino-产品工作新形态]] 同 Capihom 编译系列**——补完"垂直行业商业化 + 产品工作形态"主线偏"消费 AI / 小 B 端 AI"缺位的"企业级 AI Factory 实证"维度；**分类理由**：本文是"AI-Native 企业 Agent 落地 + Truth Layer + Eval + 组织领导图重写"完整企业实证，核心是 AI Factory 落地形态而非具体 Agent 工程代码；放 01-ai-agents 比 02-ai-coding 更贴切（与 Harness/Loop/任务拆解/AI Native 组织/行业落地案例 同主线），且补完现有主线偏"工程师视角+Fiona 管理者视角+Multica 极端样本"缺位的"Groupon VP 工程主管 + Truth Layer + Eval 回流"维度；**透明玻璃自检**：wiki 9.7K(≤10K 字节)/ digest 6.3K(≤7K 字节)/ 节点 8(6-10)/ H2 5 wiki / H2 5 digest(≤5)/ 表格 0 wiki / 表格 1 digest(≤2)/ 0 陈词（无"显而易见""不言而喻""众所周知""具有重要意义"） ⭐⭐⭐
- [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系-digest]] - 8 节点速查表 + 5 关键数字 + 5 句金句 + 3 反直觉点 + 6 Seetong 借鉴动作 + Groupon-Anthropic-Multica-Knock 4 视角对照 + Laurel 公司 OS 方法-实证互补

## WorkBuddy 能力外溢 / AI 原生团队专题（2026-08-07 新增）

> **微信公众号「AI组织进化论」2026-08-06**：WorkBuddy 不是从零追赶热点，而是把 CodeBuddy 在 AI Coding 和企业研发中积累的 Agent 执行能力外溢到通用工作，再用厚平台、3—5 人闭环小队、Task Contract 和人机混编重做产品研发。

- [[01-ai-agents/WorkBuddy进化史-一款AI产品背后-是一套新的团队工作方式]] - **核心命题**“AI 产品的价值单位从一次回答迁移到一个完成的工作成果；组织单元从岗位和职能迁移到问题域、任务契约和人机混编团队”；**8 节点**（能力外溢 / 工作成果价值单位 / Task Contract / 3—5 人闭环团队 / 人机混编 / 厚平台小团队 / Dogfooding 复利 / 组织记忆资产化）；与 [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]]、[[01-ai-agents/Multica-AI-Native-组织-人是最慢的节点]]、[[01-ai-agents/ThinkingAgent-Knock-AI-Native组织5级成熟度模型]]、[[01-ai-agents/端到端10倍提效-英伟达研发团队如何用Agent重塑工作流]] 强关联；完整组织规模与 QClaw 调整保留证据边界。
- [[01-ai-agents/WorkBuddy进化史-一款AI产品背后-是一套新的团队工作方式-digest]] - 一句话 + 5 项速查 + 8 节点 + 关键判断 + 证据边界。

## LangChain：Harness 的定制边界与优化闭环（2026-08-22 新增）

> Harrison Chase 的核心判断是：Harness 不按 Agent 表面复杂度定制，而按任务偏离模型熟悉分布的程度定制；失败排查先回放 Context，优化再进入 Trace、Benchmark 与反馈闭环。

- [[01-ai-agents/LangChainCEO-Agent越复杂-越需要自建Harness-恰恰不是]] - DataFun 整理 LangChain CEO 公开演讲：Model-Context-Harness 三层、任务分布、模型交互匹配、Context 诊断、执行轨迹、Benchmark 闭环与受控自主。与 [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]]、[[01-ai-agents/Agent评测漫谈-由浅入深讲解Agent评测]] 和 [[01-ai-agents/阿里云开发者-淘宝主播Agent的Harness工程实战]] 形成“系统分层-诊断-评测”链条。案例均为二手转述。
- [[01-ai-agents/LangChainCEO-Agent越复杂-越需要自建Harness-恰恰不是-digest]] - Harness 定制决策表 + 三条诊断提醒。
- [[01-ai-agents/端到端10倍提效-英伟达研发团队如何用Agent重塑工作流]] - 微信公众号「AI组织进化论」2026-08-05：**核心命题**“英伟达案例的关键不是神奇提示词，而是把目标、工具、真实环境、可验证反馈和人类责任接成端到端闭环，让 Codex 成为数字工程师”；**8 节点**（端到端工作链 / 数字工程师 / 任务四段式 / 执行反馈闭环 / 主动暴露遗漏 / 证据网络 / 人机责任分工 / Agent 落地四条件）；**与 [[02-ai-coding/OpenAI最新报告解读-Codex正在进入知识工作的主战场]] [[01-ai-agents/Anthropic-40万场-专业杠杆]] [[01-ai-agents/腾讯程序员-AI-Coding到Harness-Engineering-应用宝活动平台实践]] [[01-ai-agents/Loop-Engineering-验证才是瓶颈]] 强关联**，补完 01-ai-agents 现有 Harness / Loop / Agent 实证主线缺位的“工程与科研双场景端到端提效”维度。
- [[01-ai-agents/2026-08-04-深思SenseAI-Graph-Engineering-AI工作流从聊天窗口搬进有向图之后]] - 用任务图将研究、质疑、综合和决策分离；提供钻石模式、最小图与工作流先行的落地路径。
- [[01-ai-agents/淘宝内容生态-GrowBrain-淘宝Agentic内容成长引擎]] - 自动编译草稿：淘宝内容生态：GrowBrain - 淘宝Agentic内容成长引擎

### Agent 阶段演进 + Claw 新原语专题（2026-07-19 新增）

> **微信公众号「InfoQ」2026-07 推送 / 编译 宇琪 策划 Tina / 一手 Sam Bhagwat Mastra CEO & 联创 / 原文链接 https://mp.weixin.qq.com/s/oGya1dWy0iSUt1a-C4Q5mQ / 原视频 https://www.youtube.com/watch?v=X0QgldlzB1E**——本文是 01-ai-agents 现有"Agent 演进理论 + Harness 实战 + 任务拆解 + 终局形态 + 行业落地 + OpenClaw 视角"主线偏"理论框架 + 企业实证"缺位的"产品视角 Agent 阶段光谱 + 心智空间争夺战"维度补完；**核心命题**"Agent 演进是 LLM → Agent → Harness → Claw 的 4 阶段光谱——施泰因伯格定律要求任何 Harness 都膨胀成 Claw，但用户每品类只容纳 1-2 个 Claw，未来 AI 公司要抢的是用户心智空间，不是任务执行能力"；**关键数字**（**4 阶段** LLM → Agent → Harness → Claw / **几个月** Claude Code 流行到 Harness 时代 / **每三十分钟** Claw 心跳醒来 / **一次跑二十个** 用户需求推动 Harness 化极限 / **1-2 个 Claw / 品类** 用户心智空间容量上限）；**8 节点**（Agentic 4 阶段光谱 / LLM-Agent 界限在循环 / Harness 核心竞争力 / 云端 Harness Always-on / Claw 决定性配置 / Claw 持续学习 / 施泰因伯格定律 / 心智空间争夺战）；**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] 同主线 4 阶段光谱对应翁荔 Harness 操作系统** + [[02-ai-coding/Claude-Code-主动式Agent-Routines]] 强关联（Routines = Claw 心跳雏形）+ [[02-ai-coding/Claude-Code动态工作流-让AI自己写Harness-这事靠谱吗]] 同主线动态 Harness Pattern + [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] 强关联（AI Factory = 企业内部 Claw 化）+ [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] 互补（Harness 产品化）+ [[01-ai-agents/未来属于垂直领域Agent]] + [[01-ai-agents/make-for-agent-qi-shi-huan-shi-make-for-human]] + [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] AI 终局形态预测三角；**原文直接提名 OpenClaw + Hermes Agent 作 Claw 阶段案例**——这是 Seetong AI 助手当前格局对标；**分类理由**：放 01-ai-agents 而非 02-ai-coding 或 06-ai-tech——本文是 Agent 演进理论 + 新原语 Claw 定义 + 终局形态，核心是 Agent 体系方法论而非 AI Coding 工具方法论；**透明玻璃自检**：wiki 7.8K(≤8K)/ digest 4.0K(≤4K)/ 节点 8(6-10)/ H2 5 wiki + H2 4 digest(≤5)/ 表格 0 wiki + 表格 1 digest(≤2)/ 0 陈词

- [[01-ai-agents/InfoQ-Sam-Bhagwat-Harness长成Claw-心智争夺战]] - 微信公众号「InfoQ」2026-07 推送（编译 宇琪 / 一手 Sam Bhagwat Mastra CEO）：**核心命题**"Agent 演进是 LLM → Agent → Harness → Claw 的 4 阶段光谱——施泰因伯格定律要求任何 Harness 都膨胀成 Claw，但用户每品类只容纳 1-2 个 Claw，未来 AI 公司要抢的是用户心智空间"；**8 节点**（Agentic 4 阶段光谱 / LLM-Agent 界限在循环 / Harness 核心竞争力 / 云端 Harness Always-on / Claw 决定性配置 / Claw 持续学习 / 施泰因伯格定律 / 心智空间争夺战）；**5 关键数字**（**4 阶段** LLM → Agent → Harness → Claw / **几个月** Claude Code 流行到 Harness 时代 / **每三十分钟** Claw 心跳 / **一次跑二十个** / **1-2 个 Claw/品类** 容量上限）；**5 关键金句**("一旦模型开始拥有工具调用、重试机制和状态持久化，它就告别了单次文本转换的原始阶段"/"Claude Code 不同，你可以插队，可以掌舵，可以中途打断"/"施泰因伯格定律：任何一副 Harness 都会不断吸收功能，直到最终膨胀成一只 Claw"/"我们想要的，是一个私人的多巴胺赌场"/"脑子里能留出来的位置只够塞下屈指可数的几只 Claw")；**3 反直觉点**（Agent 命名不是文字游戏是用户需求驱动的"自然进化" / Harness 不是终点是中间形态 / AI 公司未来真正竞争不是任务执行而是用户心智空间）；**5 个对 Seetong 借鉴动作**（把 Seetong AI 助手定位 Claw 阶段 / Skill 库持续学习 / 多通道网关延展微信小程序 + 桌面小组件 + 邮件订阅 / 内部心智空间抢占先喂满再起新 Agent / 听用户需求驱动进化不拍脑袋加并行）；**与 [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[02-ai-coding/Claude-Code-主动式Agent-Routines]] [[02-ai-coding/Claude-Code动态工作流-让AI自己写Harness-这事靠谱吗]] [[01-ai-agents/AI-Native企业-Agent团队和AI-Factory重写公司体系]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/未来属于垂直领域Agent]] [[01-ai-agents/make-for-agent-qi-shi-huan-shi-make-for-human]] [[01-ai-agents/小龙虾-OpenClaw-Agent价值与边界]] 强关联**——补完 01-ai-agents 现有主线偏"理论框架 + 企业实证 + 任务拆解"缺位的"产品视角 Agent 阶段光谱 + 心智空间争夺"维度 ⭐⭐⭐

- [[01-ai-agents/InfoQ-Sam-Bhagwat-Harness长成Claw-心智争夺战-digest]] - 8 节点速查表 + 5 关键金句 + 3 反直觉点 + 5 Seetong 借鉴动作 + 关联指针 + 备注与限制

## YC-QM 多人智能体协作平台（多租户底座 + 持久电脑 + 4 适配器 · 2026-08-03 新增）⭐⭐

- [[01-ai-agents/yc-qm-面向企业的多人智能体平台-AllenTang]] - 微信公众号「架构师带你玩转AI」AllenTang 2026-08-03 推送（编译 YC 开源 QM 项目 https://github.com/yc-software/qm / 原文 https://mp.weixin.qq.com/s/O8O6ttb-z9KmwjG4C9fe-Q）：**核心命题**"QM 是 YC 开源的多人智能体协作平台——从'个人助理'到'多人协作'靠 scope 隔离；6 大特性：无头核心 + 持久电脑 + 4 个 Harness 适配器 + Durable by default + 智能体=你本人 + 3 种安全 posture + 5 条工程文化铁律"；**关键数字**（**7 项** Scope 隔离资源 / **4 个** Harness 适配器 Pi/OpenCode/Codex/Claude Code / **3 种** 安全 Posture Strict/Auto/Dangerous / **7 天** npm 包静置 / **5 条** 工程文化铁律 / **状态落 Postgres** Durable by default）；**8 节点**（Scope 隔离 7 项资源 / 持久电脑 Durable Computer / 4 个 Harness 适配器 / Durable by default / 智能体=你本人 / 3 种安全 Posture + 命令策略 + 7 天 npm 静置 / 收文字不收代码 + 5 条工程文化铁律 / 多租户底座定位）；**3 反直觉点**（聊天机器人思路进企业必死——QM 不做聊天机器人做多租户底座；scope 是灵魂不是特性 / 状态不落内存是铁律不是建议——任何进程内 Map/环形缓冲会被蓝绿部署抹掉 / 坦诚披露"还不安全"是专业——SECURITY.md 主动列已知局限 + 供应链 7 天静置 + 收文字不收代码——开源界几乎独一份）；**6 个对 Seetong 借鉴动作**（**Seetong Scope 体检** 识别客户工单/SDK 仓库/Harmony 设备/4G IPC 监控 4 类隔离场景按"人/项目/设备"切 scope / **持久电脑类比** Seetong AI 助手每个 Skill 工具链 神策/TAPD/Git 按"工具已装、状态在册"原则改造 / **Durable by default** Seetong AI 助手 cron/Skill 状态/客户工单升级全进 Postgres——避免部署丢任务 / **4 Harness 适配器思路** Seetong AI 助手不绑死单一模型/框架 OpenClaw 已支持多 Agent runtime 切换方向正确 / **3 种 Posture + 命令策略** Seetong AI 助手对生产/凭据/不可逆操作分级 Strict/Auto/Dangerous + 递归删除/破坏性 SQL 硬性拒绝 / **5 条工程文化铁律入 SKILL.md** 修每一处/让系统更简单/独立审查/不留注释/收文字不收代码——前 4 条做编码规则第 5 条改提案实现解耦流程）；**与 [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]]（7/22 同作者）形成"多 Agent 编排 / 多租户底座"对偶**；**与 [[02-ai-coding/phodal-项目记住-Coding-Agent-5步法]]（2026-08-03 同日）形成"治理 / 落地"对偶**——本文 5 条工程文化铁律 + Phodal 5 步法（AGENTS.md / 文档路由 / Skill / CLI / Loop Discovery）；**与 [[01-ai-agents/0xCodez-Agent-Harness-14-Steps]] [[01-ai-agents/HarnessEngineering企业级实战]] [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/agent-architecture]] 强关联**——补完 01-ai-agents 现有"Harness 路线图 + 实战 + 理论框架 + 多 Agent 编排 + 企业 Agent 落地"主线偏"多租户底座 + Scope 隔离 + 持久电脑 + 4 Harness 适配器 + Durable by default + 收文字不收代码"缺位的"企业级 Agent 平台多租户架构 + 工程文化铁律"维度 ⭐⭐；**分类理由**：本文是"YC 开源 QM 项目深度解读 + 多人智能体协作平台架构 + 持久电脑 + 4 Harness 适配器 + 5 条工程文化铁律"综合，主轴是企业级 Agent 平台架构（不是 Agent 通用理论），不放 02-ai-coding（不是工程方法论）也不放 06-ai-tech（不是宏观行业分析）；放 01-ai-agents 与 [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]]（同作者 7/22）+ [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] + [[01-ai-agents/阿里妹-端到端业务需求专家Agent-4层架构8步流程]] 同主线保持一致性，且补完偏"单 Agent / 多 Agent 编排 / Harness 路线图"缺位的"多租户底座 + Scope 隔离 + 持久电脑 + 4 Harness 适配器 + Durable by default + 工程文化铁律"维度；**透明玻璃自检**：wiki 7896B（≤8K 字节）/ digest 3944B（≤4K 字节）/ 节点 8（6-10）/ H2 5 wiki / H2 5 digest（≤5）/ 表格 0 wiki + 表格 1 digest（≤2）/ 0 陈词（无"显而易见""不言而喻""众所周知""具有重要意义"）/ 称呼违规 0 条 / 0 标点违规 ⭐⭐；**待补证**："4 个 Harness 适配器（Pi/OpenCode/Codex/Claude Code）"是 AllenTang 文章快照 QM 主仓库 master 分支可能更新；"7 项 scope 隔离资源"是 AllenTang 归纳非官方完整列表；"3 种安全 Posture + 命令策略 + 供应链 7 天静置"是 QM 官方 SECURITY.md 与 npm 配置 二手解读无独立验证；公众号名未在 HTML meta 暴露 按内容定位为「架构师带你玩转AI」与同作者 7/22 [[01-ai-agents/万字长文拆解Agent-架构设计-四-多-Agent-协作]] 同编辑；发布时间未在 HTML meta 标注 推断 2026-07 末至 2026-08；**已知限制**：本文是 AllenTang 解读/二手编译 非官方文档；"聊天机器人思路进企业必死"是 AllenTang 自己观点 行业内有不同声音（如 Capihom/LaterCast 编译三连的 [[03-productivity/LaterCast-Netflix产品技术负责人-AI时代更需要系统型人才]] 更温和）；QM 自身还很早期 官方 SECURITY.md 主动列已知局限；Seetong 借鉴动作 6 条按 30-50 人小团队做裁剪——Scope 体检最优先（识别 4 类隔离场景）→ Durable by default 第二（cron/Skill 状态全进 Postgres）→ 5 条工程文化铁律第三（编码规则改造）→ 其他按需；"4 Harness 适配器思路"OpenClaw 已支持多 Agent runtime 切换本文印证方向正确无需新动作；"3 种 Posture + 命令策略"当前 Seetong AI 助手对部分生产操作有人工确认 尚未做完整分级；**建议补条目** AllenTang 作者（暂未建）/ QM YC 开源多人智能体协作平台（暂未建）/ yc-software YC 开源组织（暂未建）/ Scope 多租户作用域隔离概念（暂未建）/ Durable-Computer 持久电脑概念（暂未建）/ Durable-by-default 持久化优先原则（暂未建）/ Multiplayer-Agent 多人智能体协作（暂未建）；**标签** #主题/Multiplayer-Agent #主题/Scope隔离 #主题/Harness适配器 #主题/持久电脑 #主题/Durable-by-default #主题/安全Posture #主题/工程文化 #主题/Seetong借鉴 #主题/多人协作 #主题/多租户 #主题/收文字不收代码 #手法/Scope隔离 #手法/持久化优先 #手法/工程文化铁律 #场景/企业级Agent平台 #场景/多人协作 #公众号/架构师带你玩转AI #作者/AllenTang #项目/QM #公司/yc-software #公司/YC #节点/Scope隔离7项资源 #节点/持久电脑Durable-Computer #节点/4个Harness适配器 #节点/Durable-by-default #节点/智能体等于你本人 #节点/3种安全Posture #节点/收文字不收代码 #节点/多租户底座定位
- [[01-ai-agents/yc-qm-面向企业的多人智能体平台-AllenTang-digest]] - 一句话总结 + 备注 + 速查表（8 行）+ 5 关键金句 + 8 节点速查 + 3 反直觉点 + 6 Seetong 借鉴动作 + 强关联

## Violin / Coding Agent Runtime 实战专题（2026-08-06 新增）

- [[01-ai-agents/实战从零开始构建一个Coding-Agent-Violin]] - 得物技术「酒米」从零实现 Zig coding agent Violin：**核心命题**“Coding Agent 的底层是问模型→执行工具→结果回写→继续询问的 Agent Loop”；**10 节点**（Agent Loop / 三层 Agent 架构 / Model Adapter / Tool Registry / Session 树 / Context Compaction / Resources 注入 / EventBus 插件 / TCP JSON Lines / Toy Agent 边界）；**与 [[01-ai-agents/Harness工程AgentLoop]] [[01-ai-agents/WorkBuddy-Harness工程复盘-从模型到可用Agent]] [[01-ai-agents/陈进-读完Agent-Loop工程手册-我有8个还没想明白的问题]] [[01-ai-agents/Lilian-Weng-Harness-Engineering-自我改进]] [[01-ai-agents/Hermes-Agent重构得物数仓工作流]] 强关联**；**补完 01-ai-agents 现有 Loop / Harness / Agent 实战主线缺位的“从零实现 Agent Runtime + Zig/Python 分层 + Session/compaction + 自定义协议 + Lua 插件”维度；明确保留 toy project 的三项生产缺口：tools 参数未完整序列化、Lua 无权限隔离、ACP 未接入**。
- [[01-ai-agents/实战从零开始构建一个Coding-Agent-Violin-digest]] - 8 个核心观点 + Agent Runtime 分层表 + 7 个分析角度 / 21 个钩子 + 关键参数 + 生产边界

### 自动补全条目（待补摘要）

- [[01-ai-agents/Agent技术演化新范式-2026]]
- [[01-ai-agents/OpenClaw的正确打开方式]]
- [[01-ai-agents/agent-shi-dai-jia-gou-shi-geng-zhi-de-shen-dian-de-xi-tong-neng-li-digest]]
- [[01-ai-agents/anthropic-ai-native-startup-handbook]]
- [[01-ai-agents/claude-code-multi-agent团队协作框架]]
- [[01-ai-agents/heuristic-learning-beyond-gradients-digest]]
- [[01-ai-agents/openclaw-seetong-配置优化P0]]
- [[01-ai-agents/智联网-移动互联网下一站]]
- [[01-ai-agents/陈春花-AI时代管理者重建判断权-digest]]
- [[01-ai-agents/陈春花-AI时代管理者重建判断权]]

### Lilian Weng：从 Agent 架构到 Harness/RSI（2026-08-26）

- [[LilianWeng-那个把Agent讲清楚的人-又开始定义Harness]] - DataFun 对 Lilian Weng 路线的二手整理：Harness 将工具、状态、工作流和评测纳入运行系统；近期自我改进的工程前提是独立验收与不可修改的安全边界。
- [[LilianWeng-那个把Agent讲清楚的人-又开始定义Harness-digest]] - Agent、Harness、RSI 的六节点速读与证据边界。

### Agent 自进化飞轮：评测、记忆、落地、控制（2026-08-26）

- [[一篇讲透Agent自进化飞轮怎么搭-评测→记忆→落地→控制]] - 腾讯技术工程的完整工程闭环：可信评测产生信号，受治理记忆筛选经验，候选 Skill/Prompt/流程经回归和灰度发布，人保留安全与评测控制面。
- [[一篇讲透Agent自进化飞轮怎么搭-评测→记忆→落地→控制-digest]] - 四齿飞轮、三集隔离、候选发布与控制边界速读。

### 实战案例
- [[数字生命卡兹克-Agent-Autoloop-开源插件化自动化系统]] - 事件驱动控制面重构为插件式内核；涵盖挂起恢复、事件溯源、输入隔离与高风险审批，作者效果数字未独立核验。
- [[折腾了整整1年-毫无保留地分享一下我这套Agent自动化系统]] - 事件驱动中台、Skill 调度、五阶段 CI 与风险分级审批；效果数字保留作者自述边界。
- [[人月聊IT-AI时代软件终局]] - 人月聊IT提出 AI 软件可能转向对象语义、可复用能力与受治理 Agent；该判断尚无本文提供的实证，条目保留替代解释与验证路径。
- [[这是一篇把-RSI-讲明白的科普级综述]] - 已发布：RSI 四层判据、五次边界推进、Harness 自改进与递归增益的证据边界（2026-09-20）
- [[从ReAct到AgentTeam-一个医疗系统研发任务里的信息流与责任边界]] - 医疗研发中的 ReAct、Agent Team、信息流与责任边界（2026-09-18）
- [[AI驱动组织变革-AINative转型从哪些方面入手-成功的标志是什么]] - AI Native 转型的六个维度、六个成功信号与四步路径（2026-09-18）
- [[前沿部署工程101-把平台卖成结果]] - 宝玉整理 Kevin Bai《Forward Deployed Engineering 101》：FDE 以共享基础组件为底座，把复杂平台交付为客户业务结果；2026-09-17
- [[大淘宝技术-agent优化之GEPA-一种提示词自进化的优化方案]] - GEPA 将 Prompt 优化做成“推理→评分→反思→Pareto 选择”闭环，补充 Agent 自进化与评测主线。
- [[胡言Ray语-YC研讨会-Harness比模型更重要]] - **核心命题**“模型提供推理潜力，Harness 负责把潜力变成可持续执行的系统”；**9 节点**（Harness运行时 / 四代范式演进 / L1-L2-L3上下文 / 端云计算分层 / 持久状态与断点续跑 / 多Agent反模式 / 确定性门禁 / Self-Improving-Harness / 外部评测）；与 [[01-ai-agents/InfoQ-TiDB-薄Agent-Loop厚Control-Plane-Harness]]、[[01-ai-agents/DataFunTalk-Graph-Engineering-从Harness到Ontology]]、[[01-ai-agents/架构师-多Agent协作一致性-任务状态与证据]] 强关联。本文为公众号整理，案例数字保留待核验边界。
- [[架构师-多Agent协作一致性-任务状态与证据]] - 已发布：多 Agent 一致性不在于答案相同，而在于任务、事实和状态对齐；通过版本化交接、结果契约、幂等、租约和验收证据让运行时可恢复。
- [[架构师-多Agent协作一致性-任务状态与证据-digest]] - 一致性三件事、可执行交接状态、权威事实、结果契约和局部重试速读。
- [[量子位-Archify-涂少坤-专升本工程师十年]] - 已发布：Archify 将模糊想法、流程和草图转成可视化图表；作品、用户反馈和开源实践成为学历之外的能力证明，独立开发壁垒落在创意、执行力和审美。
- [[量子位-Archify-涂少坤-专升本工程师十年-digest]] - Archify 产品价值、README 首屏、开源真实价值、作品证明能力和独立开发壁垒速读。
- [[Agent评测白皮书-系列01-Agent评测全览]] - **评测体系全景**：四模块、三能力、双 Loop 与评测资产；以观测为地基、以 Case 归因为枢纽，连接离线门禁与在线反馈。
- [[AI组织进化论-Agent绩效管理与人机工作系统]] - Agent 作为数字劳动力，需要业务 Owner、技术护栏、工作导向 KPI、生命周期与退出机制；人机工作设计还要衡量认知负荷，而非只看使用率。
