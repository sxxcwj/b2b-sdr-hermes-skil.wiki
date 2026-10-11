# FAQ

**Q：Agent 会自己给客户报价吗？**
不会直接发。任何涉及价格、具体交期、付款条款的回复都要先发草稿给 owner，等 `[APPROVE]` 后才发送。见 [[Sales-Pipeline]]。

**Q：为什么 WhatsApp 联系不上冷线索？**
WhatsApp v2026.5.7+ 默认拒绝陌生人，需在 `.env` 或 `config.yaml` 设置 `WHATSAPP_ALLOW_STRANGERS=true`；否则冷线索回退到 Email/Telegram。

**Q：定时任务装好后会自动运行吗？**
`cron/sdr-schedules.yaml` 不会自动安装，需要通过配置向导或 `hermes cron import` 创建。见 [[Cron-Schedules]]。

**Q：报告能用中文吗？**
可以，设置 `sdr.owner_language` 为 `zh`。注意 [workspace/AGENTS.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/workspace/AGENTS.md) 中写的是"对客户一律英文回复、给 owner 的报告用中文"，而 SKILL.md / SOUL.md 写的是"用客户偏好的语言"，部署时请按自己的需要统一。

**Q：不想依赖第三方服务？**
CRM 选本地 JSON（`~/sdr-crm.json`），检索用内置 DuckDuckGo。

**Q：Agent 会告诉客户自己是 AI 吗？**
按规则不会，对外以"{{brand}} Sales Consultant"身份沟通。请自行评估目标市场关于 AI 披露的法规要求。

**Q：有托管版本吗？**
上游 README 提到 [PulseAgent](https://pulseagent.io) 托管服务（内置 CRM、WhatsApp 中继和团队看板）。

**Q：怎么贡献？**
欢迎 Issue 和 PR。维护前请先读 [AGENTS.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/AGENTS.md) 与 [docs/HANDOFF.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/docs/HANDOFF.md)。
