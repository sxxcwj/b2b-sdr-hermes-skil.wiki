# Getting Started：安装与配置

## 运行环境要求

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) **v0.7.0+**
- WhatsApp：通过 `hermes whatsapp` 完成配对（使用 WhatsApp 渠道时）
- 网络检索：内置 DuckDuckGo；可配置 Brave Search 或 Jina API Key 获得更好效果
- 邮件：通过 `hermes agentmail` 或 SMTP 配置，用于开发信序列

SKILL.md 中声明的依赖：`requires_tools: [web_search]`，相关 Skill：`agentmail`、`domain-intel`、`duckduckgo-search`。

## 安装

> ⚠️ 仓库内 README 给出的安装命令指向上游仓库 `iPythoning/b2b-sdr-hermes-skill`（根 README 中写作 `sxxcwj/b2b-sdr-hermes-skill`）。如需从本仓库安装，请注意本仓库名为 `sxxcwj/b2b-sdr-hermes-skil`，Skill 位于子目录 `b2b-sdr-hermes-skill/`。

**方式 1：Hermes 一键安装（上游）**
```bash
hermes skills install github:iPythoning/b2b-sdr-hermes-skill
```

**方式 2：Claude Code / Codex / Cursor 用户（via [skills.sh](https://skills.sh)）**
```bash
npx skills add iPythoning/b2b-sdr-hermes-skill
```

**方式 3：手动克隆**
```bash
cd ~/.hermes/skills
git clone https://github.com/sxxcwj/b2b-sdr-hermes-skil.git b2b-sdr-agent
```

## 首次配置

安装后在 Hermes 中新建会话并输入：

> 为我的业务配置 B2B SDR 智能体（"Set up the B2B SDR agent for my business"）

Skill 会引导你完成：

1. 公司名称、行业、目标市场、主营产品
2. CRM 选型（推荐 Google Sheets 快速起步）
   - Google Sheets：自动建表（字段见 [[Sales-Pipeline]] 的 Stage 3）
   - JSON 文件：创建 `~/sdr-crm.json`（空 leads 数组）
3. 用 `hermes cron create` 创建定时任务（见 [[Cron-Schedules]]）
4. 连接 WhatsApp：`hermes whatsapp`
5. 确认配置完成，输出已启用渠道与 CRM 位置的汇总

### 配置项（SKILL.md `config`）

| Key | 说明 | 默认值 |
|---|---|---|
| `sdr.brand_name` | 对外触达中显示的公司/品牌名 | `My Company` |
| `sdr.industry` | 所属行业（如 auto parts、electronics、machinery） | `manufacturing` |
| `sdr.owner_language` | 给你的内部报告语言（en/zh/ar/es/fr/pt） | `en` |
| `sdr.crm_type` | CRM 后端：google_sheets / notion / json_file / hubspot | `google_sheets` |

也可直接用命令设置，例如：`hermes config set sdr.owner_language "zh"`（见 [[Examples]]）。

### WhatsApp 冷触达开关（v2026.5.7+）

WhatsApp 默认拒绝陌生人。要让 SDR 主动联系不在通讯录中的冷线索，需在配对后于 `.env` 或 `config.yaml` 中加入：

```
WHATSAPP_ALLOW_STRANGERS=true
```

未设置时，只有入站线索（CTWA 广告/自然流量）可通过 WhatsApp 联系，冷线索会回退到 Email 或 Telegram。

### LINE（v2026.5.16+，可选）

配对后执行 `hermes line` 启用；country ∈ {JP, TW, TH, VN, ID} 的线索在可用时路由到 LINE。

## CRM 选项

| 类型 | 适用场景 | 配置 |
|---|---|---|
| Google Sheets | 快速开箱、团队共享 | Skill 自动建表 |
| 本地 JSON | 私有化、无外部依赖 | `~/sdr-crm.json` |
| Notion | 富文本、数据库/看板 | 提供 Notion API key |
| HubSpot | 企业级、已有 CRM | 提供 HubSpot API key |

## 从 OpenClaw 迁移

如果之前在 OpenClaw 上使用 [b2b-sdr-agent-template](https://github.com/iPythoning/b2b-sdr-agent-template)：

```bash
hermes claw migrate --preset full
hermes skills install github:iPythoning/b2b-sdr-hermes-skill
```

原有的 SOUL.md、MEMORY.md 和 CRM 数据会自动迁移。

来源：[README.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/README.md)、[SKILL.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/SKILL.md)
