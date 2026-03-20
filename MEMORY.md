# MEMORY.md - Long-Term Memory

## 用户信息
- 名称：Damon
- 时区：Asia/Shanghai (GMT+8)
- 偏好中文交流，书面语风格，简洁明了
- 首次对话：2026-03-19

## 技能配置

### MX Skills（金融分析系列）
已安装以下四个 skill，均使用同一个 API Key（东方财富妙想服务）：

| Skill | 用途 |
|---|---|
| `mx-macro-data` | 宏观经济数据查询（GDP、CPI、M2等） |
| `mx-stocks-screener` | 选股/选基金/选行业板块 |
| `mx-finsearch` | 金融资讯搜索（新闻、公告、研报） |
| `mx-findata` | 金融数据查询（股票、基金、债券等） |

**API Key**：`em_6NZU9p36owsUtSZLI0xQPWnDeNxrX12H`
**配置位置**：`~/.openclaw/openclaw.json` → `skills.entries`
**API Key 来源**：东方财富妙想服务 https://ai.eastmoney.com/mxClaw

## 执行原则

当用户查询或分析金融相关问题时，默认调用 MX Skills：

- **金融数据**（股票/基金/债券/行业/指数数据）→ `mx-findata`
- **选股筛选**（符合条件的标的）→ `mx-stocks-screener`
- **宏观经济数据**（GDP/CPI/PPI/M2等）→ `mx-macro-data`
- **金融资讯**（新闻/公告/研报/市场热点）→ `mx-finsearch`

## 问题修复记录

### OpenClaw CLI 连接 Gateway 超时（2026-03-19）
- **文件1**：`auth-profiles-DRjqKE3G.js` 约60107行，`2e3` → `1.5e4`
- **文件2**：`gateway-cli-Ol-vpIk7.js` 约7586行，`DEFAULT_HANDSHAKE_TIMEOUT_MS = 3e3` → `1.5e4`
- **重启后生效**：`openclaw gateway start`
- **文档**：`https://www.feishu.cn/docx/ROkddJ1Qbosp18xiXYnciKubnSe`

### launchctl 与 Gateway 重启冲突
- `launchctl bootout gui/501/ai.openclaw.gateway` 先移除托管
- 再用 `pkill` + `openclaw gateway start` 管理进程

## 三省六部 AI Agent 协作系统

### 系统概述
- **版本**：V4.0（最终确认版）
- **日期**：2026-03-20
- **设计文档**：
  - 方案文档：https://my.feishu.cn/docx/YnTLdjVdQoCXGyx6hWHcZ1ahnze
  - 实施进度：https://my.feishu.cn/docx/WsH5ddQKHo1J9UxJF7pcNfohngb

### Bot 矩阵（共 10 个 Bot）
| 角色 | Bot 名称 | 职责 | 汇报对象 |
|---|---|---|---|
| 皇上 | 用户（Damon） | 决策者 | — |
| 太子 | Taizi Bot | 用户唯一入口，分拣沟通 | 用户 |
| 中书省 | Planning Bot | 任务拆解、规划生成 | 太子 |
| 门下省 | Review Bot | 方案审核、风险把关 | 太子/中书省 |
| 尚书省 | Dispatch Bot | 调度中枢，进度汇总 | 用户（主汇报）|
| 户部 | Hubu Bot | 金融数据查询 | 尚书省 |
| 礼部 | Libu Bot | 文档读写 | 尚书省 |
| 兵部 | Bingbu Bot | 代码开发 | 尚书省 |
| 刑部 | Xingbu Bot | 合规审核 | 尚书省 |
| 工部 | Gongbu Bot | 部署发布 | 尚书省 |
| 吏部 | Libu_Admin Bot | 信息检索 | 尚书省 |

### 已完成阶段
- **第一阶段**：太子 Bot 已上线（`cli_a9328f245878dbce`，绑定 `feishu[taizi]`，workspace: `~/.openclaw/workspace-taizi/`）

### 当前阶段（第二阶段）
- **状态**：太子已就位，中书省 + 门下省 Bot 已创建，但 Bot 之间通信尚未打通
- **核心障碍**：飞书官方不支持 Bot @ Bot，Bot 之间无法通过 @ 触发
- **通信协议**：使用 `sessions_send` 在 Bot 之间传递消息（不依赖 @）

### Bot 间通信协议
```
用户在群里 @太子 发任务
太子 → message 发群里：「📬 已收到，转交中书省…」
太子 → sessions_send → planning
planning（收到任务后）：
  1. sessions_send 回复「收到」（立即返回）
  2. message 发群里：「📋 已收到任务…」（第一步确认）
  3. 执行任务
  4. message 发群里：「☁️ 天气结果…」（结果）
```

### 群消息顺序
1. 太子：「📬 已收到，转交中书省…」
2. 中书省：「📋 已收到任务…」
3. 中书省：「☁️ 深圳天气…」（结果）

### Bot 间通信配置
OpenClaw 需开启以下配置才支持跨 Bot 通信（已配置）：
```json
"tools": {
  "sessions": { "visibility": "all" },
  "agentToAgent": { "enabled": true }
}
```

### 各 Bot SOUL.md 核心规则

**太子 SOUL.md**（`~/.openclaw/workspace-taizi/SOUL.md`）：
- 收到群里任务 → 第一步必须调用 message 工具发群里
- 第二步必须调用 sessions_send 发给 planning
- 第三步禁止调用其他工具（weather/exec 等）
- 禁止在群里使用 reply 标签
- 超时兜底：sessions_send 失败则发群里「❌ 链路异常」

**中书省 SOUL.md**（`~/.openclaw/workspace-planning/SOUL.md`）：
- 收到 sessions_send → 第一步必须先用 message 发群里确认
- 第二步 sessions_send 回复「收到」
- 第三步执行任务
- 第四步 message 发结果到群里
- 禁止跳过第一步直接执行

**关键：模型可能不遵守自然语言规则**，必须用明确的"工具调用顺序"约束而非"禁止行为"描述。

### 群 ID
- 三省六部工作组：`oc_f96ad96cf7bc4221ca96e6349f301ab5`

### 六部标准名称
兵部 / 工部 / 户部 / 礼部 / 吏部 / 刑部

---

## Git 备份规则

**重要：所有 git 备份操作前，必须先向用户确认变更内容，用户同意后方可执行 commit + push。**

备份命令：
```bash
cd ~/.openclaw/workspace && git add . && git status
```
先展示 `git status` + `git diff`，等用户确认后再 `commit` + `push`。
- 仓库：git@github.com:MonkeyLoveIT/TechClaw.git
- 本地：~/.openclaw/workspace/.git/
- 代理：http://127.0.0.1:15236（GitHub 访问需要）
