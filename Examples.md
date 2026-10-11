# Examples：汽配出口商配置

来源：[examples/auto-parts-exporter.md](https://github.com/sxxcwj/b2b-sdr-hermes-skil/blob/main/b2b-sdr-hermes-skill/examples/auto-parts-exporter.md)

## 公司画像

```
Brand: Zhonghe Auto Parts Co., Ltd (中和汽配)
Industry: Automotive aftermarket parts
Products: Brake pads, filters, suspension components
Target Markets: Russia, Kazakhstan, UAE, Nigeria, Saudi Arabia
Owner Language: zh (Chinese)
CRM: Google Sheets
Channels: WhatsApp (primary), Email (formal), Telegram (Russia/CIS)
```

## 配置命令

```bash
hermes skills install github:iPythoning/b2b-sdr-hermes-skill

hermes config set sdr.brand_name "Zhonghe Auto Parts"
hermes config set sdr.industry "automotive aftermarket"
hermes config set sdr.owner_language "zh"
hermes config set sdr.crm_type "google_sheets"

hermes whatsapp
# 新建会话并说：
# "Set up SDR for Zhonghe Auto Parts. We export brake pads, filters, and
#  suspension parts to Russia, Middle East, and Africa. CRM in Google Sheets."
```

## 预期行为

### 俄罗斯买家 WhatsApp 入站

```
Buyer: Добрый день, нужны колодки для Toyota Camry, 500 комплектов
SDR:   Добрый день! Для Toyota Camry у нас есть керамические и полуметаллические
       колодки. 500 комплектов — FOB Шанхай, отгрузка за 7 дней.
       Какой тип колодок предпочитаете?
```

自动建档：`name=unknown, country=RU, language=ru, product_interest=brake_pads, quantity_signal=500, status=new, icp_score=7`

### 给老板的周报（中文）

```
## 本周销售报告 (2026-W15)

| 指标 | 本周 | 上周 | 变化 |
|------|------|------|------|
| 新线索 | 12 | 8 | +50% |
| 合格线索 | 5 | 3 | +67% |
| 报价发送 | 3 | 2 | +50% |
| 成交 | 1 | 0 | ↑ |
```

> 以上为示例输出，数据为示意。

想为其他行业定制？README 鼓励 fork 后按行业修改，并在 `examples/` 中添加配置。
