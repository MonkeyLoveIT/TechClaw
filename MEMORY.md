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

## Git 备份
- 仓库：git@github.com:MonkeyLoveIT/TechClaw.git
- 本地：~/.openclaw/workspace/.git/
- 代理：http://127.0.0.1:15236（GitHub 访问需要）
