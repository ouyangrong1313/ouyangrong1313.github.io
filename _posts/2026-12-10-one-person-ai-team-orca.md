---
title: 一人 AI 团队：用 Orca 管 Claude Code 与 Codex 的落地方案
author: Ouyang Rong
date: 2026-12-10 15:30:00 +0800
categories: [AI, 工程实践]
tags: [Orca, Claude Code, Codex, 多Agent, AI工作流]
description: 从原理到落地：权限、MCP、worktree、触发器与治理，一份可以照着做的一人多 Agent 方案。
image: /assets/img/ai-team/fig-architecture.png
---

过去半年，我一直在做同一件事：让 AI 不只是「帮我改一段代码」，而是「替我承担一项工作」。

我试过在一个终端里开三个 Claude Code，试过用脚本排队派单，也试过把多个 Agent 拉进同一个聊天室。结果都差不多：能跑，但不稳。真正让我改变判断的，是认真读完 Orca 的官方文档之后。

这篇文章不讲「哪个工具最强」。它讲的是：**一个人，怎么用 Orca 把 Claude Code、Codex 这类 Agent 管成一个能长期运转的小班组。**

先说结论。

- Orca 是驾驶舱，不是工厂。它让你看得见、点得动，但任务状态、设备排队、防重复仍然要你自己管。
- 权限模式比提示词可靠。默认的 Full access 一定要改，尤其是别人也能提问的 Bot。
- 聊天记录不是状态。跨天、跨端的事情，必须有一张自己的账本。

照着文中的顺序做，三天能跑起来，两周能稳定。

## 一、为什么一个 Agent 不够

一个 Agent 的工作循环只有四步：

```text
模型思考 → 调用工具 → 观察结果 → 继续思考
```

这个循环有三个天花板。

| 天花板 | 表现 | 后果 |
| --- | --- | --- |
| 上下文有限 | 资料一多就忘前面 | 长任务越做越偏 |
| 只能串行 | 一个会话一次做一件事 | 多端并行要排队 |
| 单点故障 | 会话一断，进度全丢 | 无法无人值守 |

还有一个更隐蔽的问题：角色混用。同一个 Agent 既写代码又做评审，最后就是自己批自己。

多 Agent 的真正目的，不是数量好看，而是三件事：**隔离上下文、并行开工、互相评审。**

![图 1：一个 Agent 的循环与三个天花板](/assets/img/ai-team/fig-agent-loop.png)

*图 1：循环没问题，问题是它会满、会堵、会断。*

## 二、多 Agent 为什么会互相踩

多个人一起干活会抢东西。多个 Agent 也一样，而且它们不会客气。

| 共享资源 | 冲突表现 | 解法 |
| --- | --- | --- |
| 代码文件 | 两个 Agent 改同一文件 | 一任务一 worktree |
| 真机 | 两个 Agent 同时装包 | 设备租约 |
| 任务状态 | 各自以为自己是负责人 | 跨端账本 |
| 外部副作用 | 重复评论、重复推送 | 幂等键 |
| 你的注意力 | 每条消息都找你 | 只推里程碑与审批 |

Orca 原生解决了第一条：每个任务自动一个 git worktree，各自有分支、文件、终端。删除 worktree 时目录和分支一起删。

但 worktree 不隔离一切。设备、依赖缓存、环境变量仍然共享。Orca 提供共享目录与环境注入，但不会替你排队抢真机。

![图 2：多 Agent 抢的五种共享资源](/assets/img/ai-team/fig-collision.png)

*图 2：共享的东西，必须显式排队。*

## 三、一个 Bot 到底由什么组成

看懂这五个部件，你就理解了所有「常驻 Agent」产品的设计。

| 部件 | 作用 | Orca 的落点 |
| --- | --- | --- |
| 触发器 | 什么时候醒来 | Slack、GitHub、Linear、Webhook、定时 |
| 工作区 | 在哪干活 | 自动 git worktree |
| 记忆 | 记得什么 | Bot 文件夹里的 SOUL.md 与 MEMORY.md |
| 权限 | 动手前问不问你 | 四档权限模式 |
| 汇报 | 结果回到哪 | 原消息下回复，附 Orca 链接 |

这五件里，最容易被人忽略的是「权限」。很多人把安全寄托在提示词上，比如在 SOUL.md 里写一句「不要 push」。官方文档说得很清楚：有些限制是 Orca 强制的，有些只是「告诉 Bot 的规则」，模型可能不遵守。

![图 3：一个 Bot 的五个部件](/assets/img/ai-team/fig-bot-anatomy.png)

*图 3：触发器、工作区、记忆、权限、汇报，缺一个就退化成聊天窗口。*

![图 4：驾驶舱、值班、工位、治理](/assets/img/ai-team/fig-architecture.png)

*图 4：四层各管一件事，Orca 只覆盖前两层的一部分。*

## 四、官方文档纠正了我的六个想当然

这一节是我写这篇文章最重要的原因。网上很多二手体验，把宣传语当成了机制。逐页读完官方文档后，我改了六处判断。

| 之前的想当然 | 官方文档怎么说 | 正确做法 |
| --- | --- | --- |
| Orca 从底层禁掉 Bot 自问自答 | 只有一部分是强制的，权限模式仍交给 Agent 判断 | 用 Ask for approval，别把安全寄托在提示词 |
| Orca 不支持 TAPD | 支持 MCP，可加任意 MCP Server | 把 TAPD MCP 加进 Orca |
| 模板的定时任务默认开启 | 模板的 schedules 默认关闭 | 选好仓库或频道后，再手动开启 |
| 电脑不能休眠 | 有 Keep computer awake；合盖仍会休眠 | 用常开主机，或接受最多一天的延迟 |
| 新版默认全权限 | 正确，默认 Full access | 建完 Bot 第一件事改成 Ask for approval |
| 17 万星是夸大 | 官方站头显示 170.4k | 属实，可以作为成熟度参考 |

官方明确的强制项有六条：

1. 谁能提问：Orca Cloud 会校验。
2. 自动巡检只读：任何写、跑、发的动作都会被拒绝。
3. 夜间记忆整理无工具：只能回复，不能执行命令。
4. 导入跳过密钥：密钥、登录、会话、数据库文件不读。
5. 新建 Bot 必须你点：Bot 可以提议，但不会自动创建。
6. 谁提问会被记录：外部提问会带上「asked by …」的标记。

其余规则，比如「不要擅自合并 PR」「不要把邮件当指令」「不要索要 token」，只是写进 Bot 的规则说明，不是硬保证。

所以真正可靠的安全边界是四样东西：**权限模式、谁能提问、连接器范围、密钥不进文件。** 不是 SOUL.md 里的一句话。

## 五、先看清你的环境

这套方案要落在自己的机器上，不是通用教程。先确认四个约束。

| 约束 | 常见现状 | 对方案的影响 |
| --- | --- | --- |
| 中转 API | Claude Code 走公司或本机的 LiteLLM 中转 | Orca 能读 `~/.claude`；用量面板可能不准 |
| 即时通讯 | 公司用企微，不用 Slack | Orca 不原生支持企微，要桥接 |
| 自定义钩子 | 已有验证门禁、提交前门禁 | Orca 会读 `.claude` 钩子并装状态钩子，要检查冲突 |
| 仓库与设备 | 主分支不是 main、多仓库共享路径、真机有限 | worktree 起始分支与共享目录要显式配置 |

我自己的环境里，Claude Code 走的是本机 LiteLLM 中转。Orca 会自动读取 `~/.claude`，所以 Claude Code 本身能跑；但 Orca 的 Claude 用量面板是从 Anthropic 登录取的，走中转时可能显示为零或不准。**用量以中转日志为准，不要以面板为准。**

## 六、第 0 天：安装与改默认

先装，再把默认值改对。顺序不能反。

```bash
# macOS
brew install --cask stablyai/orca/orca
```

装完做五件事：

1. 设置里搜索 language，切换中文。
2. 打开 Settings → Bots → Enable bots。
3. 打开 Settings → General → Orca CLI，注册命令行。
4. 打开 Settings → Agents → Agent status hooks，看它装了什么钩子。
5. 新建 Bot 前，先把默认权限改成 Ask for approval。

先把命令行验证通过：

```bash
command -v orca
orca status --json
orca agent hooks status --json
```

权限有四档。官方默认是 Full access，新建 Bot 会继承。

| 模式 | 大白话 | 适合 |
| --- | --- | --- |
| Ask for approval | 每次改文件、跑命令都问你 | 推荐；外部可提问的 Bot 必选 |
| Accept edits | 自动接受文件修改，命令仍可能问你 | 你盯着的时候 |
| Approve for me | 让 Orca 代你批准常规请求 | 低风险、短任务 |
| Full access | 不问，直接干 | 只在隔离环境与可回滚时用 |

用 Codex 时，Ask for approval 意味着在你批准前它只能读。需要写时，必须有人批。

钩子这件事要当场查。Orca 会读仓库的 `.claude` 与 `.codex` 配置，还会装自己的状态钩子。如果你本来就有提交前门禁或验证门禁，装完先跑一次提交，确认两个门禁都还在。

![图 5：权限四档，默认最危险](/assets/img/ai-team/fig-permissions.png)

*图 5：官方默认 Full access，新建 Bot 第一件事就是改掉它。*

## 七、第 1 天：建第一个 Bot

官方路径比文章更简单：可以用模板，不必从零写。

1. 左侧 Bots 区点加号 → New bot。
2. 选 Browse templates，找 Bug investigation 一类的模板。
3. 起名，选图片。
4. 在「它是谁、做什么」里写一句话。
5. 确认运行在哪台电脑、用哪个 Agent。
6. 点 Create。没点之前什么都不会创建。

模板自带目的、部分能力与定时任务。注意：**模板的定时任务默认关闭**，要先选仓库或频道，再手动开。

Bot 的规矩与经验是纯文本，就在它的文件夹里。

```markdown
# SOUL.md 摘要

## 我是谁
iOS 修复助手。只处理 iOS 端问题。

## 我做什么
1. 接到任务先建 worktree，不动主分支。
2. 先复现，再改代码。
3. 证据落盘：截图、日志、前后对照。
4. 需要决定时停下来，放到 Needs you。

## 我不做什么
不 force push。不改生产配置。不删数据。
不在未获批准时合并或推送。
不把密钥写进任何文件。
```

```markdown
# MEMORY.md 摘要

## 已确认的坑
- 冷启动列表有竞态，别只等一次回调
- Debug 包不写日志文件，抓日志先确认包类型
- 真机装包签名要固定 Team

## 待验证
- 弱网重连是否会打断主线程
```

第一次只做只读任务。任务书可以直接复制：

```text
你是 iOS 分析工人。只做只读分析，不改任何文件。

任务：分析 BUG-101 的可能根因。
仓库：<你的 worktree 路径>

步骤：
1. 先复述 Bug 现象与验收标准。
2. 搜索相关代码，给出文件与行号。
3. 列出三个根因假设，标注证据强度。
4. 给出下一步真机验证方法。

输出：一页 Markdown，包含证据路径。
禁止：改文件、commit、push、改单据。
```

这一步的通过标准是：它没有改任何文件，给出了文件与行号，列出了三个假设，而不是直接下结论。

## 八、第 2 天：接上 MCP 与环境变量

Orca 支持 MCP，而且只需在一个地方加，所有 Agent 都能用。

```text
Settings → MCP servers → Add a server → Custom
把现有 TAPD MCP 的启动命令粘进去
需要环境变量的，在 Edit details 里填
```

启动命令大概是这种形式，路径以实际为准：

```bash
mcp-server-tapd --mode stdio
```

Token 不要写进命令。Orca 的密钥存在系统钥匙串，不会写进 `.env`。

```text
Project Settings → Secrets & environment
变量：ANTHROPIC_BASE_URL、DEVELOPER_DIR、OHOS_SDK_HOME、SHARED_REPO_PATH
密钥：ANTHROPIC_AUTH_TOKEN、TAPD_ACCESS_TOKEN
```

```bash
orca mcp list --json
```

这一步解决三个老问题：单据系统不用再靠外部桥；中转地址不用每次 export；多仓库共享路径能跟着 worktree 走。

MCP 只对新会话生效。已经跑着的终端不会自动拿到新 Server，改完要重启空闲终端。

## 九、第 3 天：触发器与「没有 Slack 怎么办」

Orca 原生支持 Slack、GitHub、Linear、Google、Webhook 与定时。很多公司用的是企微。

| 入口 | Orca 原生 | 你的做法 |
| --- | --- | --- |
| Slack @Bot | 支持 | 有 Slack 就用，最顺 |
| GitHub issue / PR | 支持 | 仓库在 GitHub 时直接用 |
| Linear | 支持 | 团队用 Linear 时用 |
| 定时 | 支持 | 巡检、日报、夜间整理 |
| Webhook | 支持 | 万能桥，接企微与单据系统 |
| 企微群消息 | 不支持 | 机器人转 Webhook |
| 单据新单 | 非原生 | 用 MCP 或 Webhook |

没有 Slack 时，优先用 Orca 自己的入口，不要硬搭一个聊天室。

- **方案一：桌面 + 手机。** 审批在 Needs you，手机收推送，点一下放行。
- **方案二：Webhook。** 企微或单据系统有事件时，调 Bot 的 Webhook。
- **方案三：外部桥。** Bot 的结果回到 Orca，另一个常驻助手负责转成企微日报。

定时任务用官方 CLI，先建一个禁用的，调好再开：

```bash
orca automations create \
  --name "工作日分诊" \
  --trigger weekdays --time 09:00 \
  --prompt "分诊新 Bug，汇总阻塞项" \
  --provider claude \
  --repo my-ios-app \
  --disabled --json
```

Webhook 是公开入口。任何拿到 URL 的人都能触发，正式使用前加签名密钥。

还有一个容易被忽略的点：**本地聊天与定时不需要 Orca 账号。** 只有 Slack、GitHub、Linear、Webhook 这些连接器走 Orca Cloud。合规紧张时，先用本地入口。

![图 6：五类原生入口，两座桥](/assets/img/ai-team/fig-triggers.png)

*图 6：连接器走 Orca Cloud，本地聊天与定时直连。*

## 十、第 1 周：worktree、共享目录与检查点

Orca 的默认基分支通常是 `origin/main`。如果你的项目用 `develop`，必须显式选。

新建 worktree 时，在 Branch from 里选 `develop`，或创建后确认 start-from 是 `develop` 的某个 commit。

项目根放两个文件，解决依赖与本地配置：

```yaml
# orca.yaml
scripts:
  setup: |
    pod install
worktree:
  sharedDirectories:
    - node_modules
    - .cache
```

```text
# .worktreeinclude
.env
.env.local
.vscode/settings.json
```

检查点不用自己发明。Orca 自带 worktree 注释与卡片状态：

```bash
orca worktree set --worktree active \
  --comment "已复现 2/2，正在验证修复" \
  --workspace-status in-progress --json
```

| 状态 | 什么时候用 |
| --- | --- |
| todo | 已建卡，未开工 |
| in-progress | 正在定位或修复 |
| in-review | 等待你或评审 Bot |
| completed | 已验收 |

先用原生检查点。一个 worktree 注释加一个状态，就够日常看进度。跨端账本等第一周结束再补。

![图 7：一任务一 worktree](/assets/img/ai-team/fig-worktrees.png)

*图 7：主仓库不动，三端各在自己的副本里改。*

## 十一、治理层：Orca 有什么、还缺什么

先承认它已经很强，再补真正缺的。

| 能力 | Orca | 你还要补 |
| --- | --- | --- |
| 触发器 | 有 | 企微与单据系统的 Webhook 桥 |
| 隔离工作区 | 有 | 无 |
| Bot 记忆 | 有 | 经验质量与去重 |
| 人工审批 | 有 Needs you | 审批口径与留痕 |
| 进度快照 | 有 worktree 注释 | 跨端汇总 |
| 跨端任务账本 | 没有 | 一张 SQLite 表 |
| 设备租约 | 没有 | 目录锁 |
| 幂等 | 没有 | 内容哈希 |
| 成本预算 | 用量面板可能不准 | 中转日志 |
| 全局急停 | 部分 | 停 Bot、停自动化、停 Worker |

跨端账本只在需要汇总时用：

```bash
mkdir -p ~/.fleet/{tasks,locks,approvals}
sqlite3 ~/.fleet/board.db "
CREATE TABLE IF NOT EXISTS task(
  id TEXT PRIMARY KEY, bug_id TEXT UNIQUE, platform TEXT,
  state TEXT DEFAULT '排队', owner TEXT, evidence TEXT,
  updated_at TEXT DEFAULT (datetime('now','localtime'))
);"
```

设备锁仍然要自己加，因为 Orca 不知道你只有一台 iPhone：

```bash
LOCK="$HOME/.fleet/locks/ios.lock"
if ! mkdir "$LOCK" 2>/dev/null; then
  echo "被占用：$(cat "$LOCK/owner" 2>/dev/null)"; exit 1
fi
trap 'rm -rf "$LOCK"' EXIT
echo "$1" > "$LOCK/owner"
```

暂停 Bot 会停新消息与新的自动化运行。但已经跑着的 Worker、独立用 CLI 建的定时任务，要单独确认。

## 十二、六个 Bot 怎么分工

第一周只开两个。角色差异靠契约，不靠换模型。

| Bot | 代理 | 职责 | 禁区 |
| --- | --- | --- | --- |
| pm | Claude Code 只读 | 分诊、派单、汇总、写单据 | 改代码 |
| ios | Claude Code | 定位、修复、编译、真机 | push、改单据 |
| android | Claude Code | 同上 | 同上 |
| harmony | Claude Code | 同上 | 同上 |
| review | Codex | 第二意见、diff 评审 | 改主分支 |
| qa | Claude Code 只读 | 回归、证据整理 | 改业务代码 |

```text
# iOS 工人契约

你是谁：iOS 修复工程师，只处理 iOS。
输入：任务卡、Bug 单号、设备 ID。
必须做：
1. 只在指定 worktree 工作。
2. 先证明旧包复现，再改代码。
3. 证据落盘，写 result.md。
禁止：
不 commit、不 push、不改单据。
不改任务卡以外的文件。
设备不在线就报阻塞。
卡住找谁：项目经理，附卡点与已试动作。
```

第一周用 Ask for approval，工人会频繁问你。这是好事：先看清它想做什么，再逐步放宽。

## 十三、一天怎么跑

| 时间 | 你做什么 | Bot 做什么 |
| --- | --- | --- |
| 08:50 | 看日报 | 汇总昨日与今日阻塞 |
| 09:00 | 在 Orca 派单 | 接单、建 worktree、复现 |
| 白天 | 只回 Needs you | 定位、修复、真机验证 |
| 18:30 | 看日报 | 汇总证据与成本 |
| 夜间 | 睡觉 | 记忆整理、只读巡检 |

通知要分层：

- 桌面：Orca 的 Needs you 卡片，点一下批准或驳回。
- 手机：Orca Mobile 收推送，看状态、看终端、回短消息。
- 企微：只收日报与最终审批摘要，不推每条消息。

三层不要混。混在一起，你一天会被打断几十次。

## 十四、已知限制与排障

官方排障页与仓库 issue 里的真实问题，先知道再踩。

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| Agent 起不来 | CLI 不在 Orca 的 PATH | 终端先跑一遍；Settings → Agents 查路径 |
| CLI 提示找不到 | 没注册或 PATH 缺 `~/.local/bin` | Settings → General → Orca CLI |
| worktree 创建失败 | 起始 ref 没 fetch，或分支已占用 | `git fetch`；换分支名或删旧 worktree |
| Diff 看起来不对 | 外部 rebase 或 reset | 点 diff 工具栏刷新 |
| 401 | 中转 token 过期 | 查 `~/.claude` 与项目密钥 |
| 429 | 并发太高 | 降到 1 个 Bot，退避重试 |
| 用量显示为零 | 中转不走 Anthropic 计费 | 以中转日志为准 |
| Slack Connect 不唤醒 | 社区曾报告 | 改用普通频道或桌面 |
| GitHub 组织列不出 | 连接器已知问题 | 更新版本或换 Webhook |
| 手机读得到群但发不了 | 群含远程成员时只读 | 回桌面发 |
| 模板定时没跑 | 模板 schedules 默认关闭 | 在 Bot 面板手动开启 |
| 电脑合盖后停摆 | 合盖仍休眠 | 用常开主机，或接受延迟 |

排错顺序：先在终端复现，再看 Orca 日志，再看 Bot 的 SOUL.md，最后才怀疑模型。

## 十五、成本、安全与合规

| 控制项 | 建议 | 原因 |
| --- | --- | --- |
| 常驻 Bot | 2 个 | 订阅与中转限流 |
| 模板定时 | 默认关，按需开 | 不干活也在烧额度 |
| 巡检频率 | 每小时最多一次 | 只读也要花 token |
| 状态类任务 | 用便宜模型 | 省钱 |
| 编码类任务 | 用强模型 | 质量 |
| 权限模式 | Ask for approval | 防未授权外部写 |

安全上有四条硬边界：

1. **谁能提问。** 默认只你自己；加人等于把你的权限借给他。
2. **密钥。** 用 Orca 密钥或系统钥匙串，不写进文件。
3. **Webhook。** 加签名密钥，否则拿到 URL 就能触发。
4. **连接器。** 只加需要的；Google 默认关。

连接器会把内容送到 Orca Cloud。Slack、GitHub、Linear 与 Webhook 的请求走云端，请求最多等一天，Webhook 正文最多留七天。本地聊天与定时不走这条路。代码敏感时，先只用本地入口。

Google 是例外：它用你自己的 Google Cloud 应用，登录留在本机，直连 Google，不经过 Orca Cloud。

## 十六、两周路线与验收

| 阶段 | 做什么 | 验收 |
| --- | --- | --- |
| 第 0 天 | 装 Orca，开 CLI，权限改 Ask for approval，查钩子 | status 与 hooks 命令正常 |
| 第 1 天 | 用 Bug investigation 模板建第一个 Bot | 只读任务零文件修改 |
| 第 2 天 | 加 MCP，配项目环境变量与密钥 | MCP 可用，中转正常 |
| 第 3 天 | 建一个禁用的定时任务，跑一次只读巡检 | 能手动触发，能停 |
| 第 1 周 | worktree 选 develop，配共享目录，加设备锁 | 每任务一个 worktree，零设备冲突 |
| 第 2 周 | 三端各一个 Bot，跑通一个真实 Bug | 人工介入不超过两次 |

最终只看一个结果：你下班回家，Bot 干完活停在 Needs you；第二天早上你花五分钟批准，一天能过三四个 Bug。

![图 8：三天跑起来，两周稳住](/assets/img/ai-team/fig-roadmap.png)

*图 8：先跑通一条线，再扩编。*

## 十七、参考来源

- Orca Bots 快速开始：<https://orca.dev/docs/bots>
- Bot 安全与权限：<https://orca.dev/docs/bots/security>
- Bot 连接器：<https://orca.dev/docs/bots/connectors>
- 钩子与记忆：<https://orca.dev/docs/agents/hooks-memory>
- MCP 接入：<https://orca.dev/docs/agents/mcp-servers>
- 环境变量与密钥：<https://orca.dev/docs/model/secrets-and-environment>
- Worktree：<https://orca.dev/docs/model/worktrees>
- 定时任务：<https://orca.dev/docs/cli/automations>
- 进度检查点：<https://orca.dev/docs/cli/worktree-checkpoints>
- 手机端与通知：<https://orca.dev/docs/mobile>、<https://orca.dev/docs/notifications>
- 仓库与 issue：<https://github.com/stablyai/orca>

工具是壳，方法是门槛。先把一个 Bot 跑顺，再谈一个团队。