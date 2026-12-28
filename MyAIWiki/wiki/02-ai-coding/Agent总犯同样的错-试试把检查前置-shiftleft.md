---
title: Agent 总犯同样的错？试试把检查前置（shift left）
category: 02-ai-coding
tags:
  - 主题/AI-Coding
  - 主题/AI-Agent
  - 主题/Verification-First
  - 手法/前置检查
  - 节点/Shift-Left前置检查
  - 节点/检查自测
  - 节点/自动化门禁
  - 场景/公众号长文
nodes: [Shift-Left前置检查, 自动检查替代提醒, 检查自测, 检查前置阶梯, CLAUDE.md减法, 技术方案前置, Lint与类型约束, 验证成本左移]
links: [[02-ai-coding/研发工程化升级-Coding-Agent-AI-Testing与Verification-First]], [[02-ai-coding/Addy-Osmani-Loop-Engineering]], [[02-ai-coding/Claude-Code-主动式Agent-Routines]], [[02-ai-coding/Anthropic发布AI-Native软件开发流程-时代变了-该换套模式了]]
date: 2026-12-28
source: 微信公众号 / 宝玉AI
status: published
---

# Agent 总犯同样的错？试试把检查前置（shift left）

- 原文链接：https://mp.weixin.qq.com/s/Zq8UAFkVeqosKYLFGvs6lg
- 来源：微信公众号「宝玉AI」，2026-12-27
- 获取时间：2026-12-28

## 核心结论（一句话）

每当你在纠正 Agent，就让它把检查前置：改掉这次的错，再补一道以后能自动拦住同类错误的检查，并亲眼确认这道检查在去掉修复后会报红。

## 分类提炼

- 场景：AI Coding / Agent 工程 / 公众号长文
- 标签： #主题/AI-Coding #主题/AI-Agent #主题/Verification-First #手法/前置检查 #场景/公众号长文
- 类型：方法论 + 提示词模板

## 知识节点（8 个独立概念）

- **Shift-Left前置检查**：把验证从上线前挪到需求、设计、编码最早能发现问题的环节。
- **自动检查替代提醒**：CLAUDE.md 里的一行字只是要求，构建失败或测试报错才是真正的检查。
- **检查自测**：新加检查后临时去掉修复，确认它会报错，再恢复修复；没红过的检查不算数。
- **检查前置阶梯**：技术方案评审 → lint 与类型规则 → 自动化测试（含 Browser/Computer Use）→ 人自己手测。
- **CLAUDE.md减法**：一条规则一旦有了自动化检查，就把它从 CLAUDE.md 删掉；文档只留背景与主观判断。
- **技术方案前置**：写码前先让 Agent 出方案并审查；并发类难题可先用 TLA+ 验证设计逻辑。
- **Lint与类型约束**：比测试更早的检查，Agent 一跑工具就能立刻发现违规，适合权限、接口、规范类要求。
- **验证成本左移**：越早发现问题，修复成本越低；代码生成变便宜后，验证成为主要瓶颈。

## 关联图谱

### 上游（基于 / 来自）
- [[02-ai-coding/Addy-Osmani-Loop-Engineering]]：同作者提出“循环工程”，本篇是“循环里补自动检查”的具体动作。
- [[02-ai-coding/Claude-Code-主动式Agent-Routines]]：把检查与维护写进自动例程，让 Agent 持续自检。

### 下游（应用于 / 验证于）
- [[02-ai-coding/研发工程化升级-Coding-Agent-AI-Testing与Verification-First]]：Verification First 的工程体系是本文方法的上位框架。
- [[02-ai-coding/Anthropic发布AI-Native软件开发流程-时代变了-该换套模式了]]：AI 原生研发流程把验证内建到每一步。

### 同级（横向 / 并列）
- [[02-ai-coding/Agent自维护体系-完整实战]]：同样强调把人的纠正沉淀成系统能力。
- [[01-ai-agents/Loop-Engineering-验证才是瓶颈]]：从瓶颈转移角度看“为什么验证更值钱”。

## 正文要点（6 条）

1. Shift left 原指把测试人员从第一天就拉进来，每发现一个错误就补一项自动测试；本文把它用到纠正 Agent 上。
2. 通用提示词三步：改好错误；加一道能在我看到前发现它的检查；临时去掉修复，让我看到它真的报错。
3. 四道检查按成本从低到高排列：先做技术方案，再加 lint/类型规则，然后跑自动化测试，最后人自己手测。
4. 类型约束或 lint 规则往往比写测试更早生效，因为 Agent 跑一次工具就能发现。
5. CLAUDE.md 只写自动化管不到的内容：项目背景、偏好、主观判断；能自动化的规则及时删除。
6. 原文引用的成本曲线数字（NIST 2002 报告表 5-1）仅作示例，说明纠错越晚越贵，不宜当精确倍数。

## 相关链接

- Lauren 推文：https://x.com/poteto/status/2134680206749352047
- Addy Osmani 推文：https://x.com/addyosmani/status/2137071457217786299
- Larry Smith《Shift-Left Testing》（2001）：https://jacobfilipp.com/DrDobbs/articles/DDJ/2001/0109/0109e/0109e.htm
