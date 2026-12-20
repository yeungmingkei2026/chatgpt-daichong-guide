# 国内 ChatGPT Plus / Pro / Codex 与 Netflix 4K 充值教程合集（2026）

> **非官方声明**：本项目是独立的第三方教程整理，与 OpenAI、Netflix 均无隶属或授权关系。内容只讲「怎么选、怎么充、怎么避坑」，具体以各官方当期条款为准。

没有海外信用卡，想开通 ChatGPT Plus / Pro / Go、Codex 编程点数、Grok · Cursor 三合一或 Netflix 港区 4K？这里整理当前所有可行方案的对比、实测流程和封号避坑清单。**最后更新：2026-12-20**。

---

## 一、先看这张对比表（最重要）

国内充值 ChatGPT 一共有 5 条路，风险、门槛、价格差很多。选之前先看懂：

| 方案 | 价格参考 | 门槛 | 风险 | 适合谁 |
|---|---|---|---|---|
| 官方信用卡直付 | $20/月起（约 ¥149） | 需海外 Visa/Master | 低 | 有海外卡的人 |
| 美区 App Store 礼品卡 | 约 ¥140~170/月 | 需美区 Apple ID | 中 | 有 iPhone 会折腾的人 |
| 虚拟信用卡 | 约 ¥150 起 | 需实名开卡 | 中 | 长期稳定续费的人 |
| **第三方代充（多渠道收银）** | **¥149 起** | 支付宝 / USDT / 转数快 FPS / AlipayHK | 看渠道 | **没有海外卡、图省事的人** |
| 成品号 / 黑卡 | ¥60~88 | 无 | 高（月抛/日抛） | 不推荐 |

> 结论：没海外卡、又想充到**自己原有账号**（保留聊天记录和订阅历史），第三方自助代充是门槛最低、成功率最稳的一条路。下面重点讲这条。

---

## 二、推荐：自助代充（卡密，无需账号密码）

我长期用的是 [TopupCat 充值猫](https://topupcat.com/zh-cn/?utm_source=github&utm_medium=repo&utm_campaign=guide)，选它是因为三个硬条件：

1. **不给密码**：只提交一次 session 会话凭证核验账号，充值后失效，不用交密码；
2. **付款前免费离线预检**：先确认你的账号能不能充，**付款前免费离线预检拦截不扣钱**，付款后极少数异常未能充值 **100% 原路全额退款**；
3. **30 天质保**：中途掉订阅按剩余天数折算退款；充值失败全额原路退。

当前参考价（人民币，以 [TopupCat 套餐总览页](https://topupcat.com/zh-cn/chatgpt/?utm_source=github&utm_medium=repo&utm_campaign=guide) 下单页为准）：

| 套餐 | 官方价 | 代充价 | 直达入口与说明 |
|---|---|---|---|
| [ChatGPT Go 代充](https://topupcat.com/zh-cn/chatgpt/go/?utm_source=github&utm_medium=repo&utm_campaign=guide) | $8/月 | ¥69/月 | 仅限免费账号，轻量日常 |
| [ChatGPT Plus 代充](https://topupcat.com/zh-cn/chatgpt/plus/?utm_source=github&utm_medium=repo&utm_campaign=guide) | $20/月 | ¥149/月（临期覆盖 ¥159） | 免费号选 ¥149；剩余 ≤72h Plus 选苹果区覆盖 |
| [ChatGPT Pro 100 代充](https://topupcat.com/zh-cn/chatgpt/pro/?utm_source=github&utm_medium=repo&utm_campaign=guide) | $100/月 | ¥759/月 | 原 5x 档，高频 Codex 编程首选 |
| [ChatGPT Pro 200 代充](https://topupcat.com/zh-cn/chatgpt/pro/?utm_source=github&utm_medium=repo&utm_campaign=guide) | $200/月 | ¥1490/月 | 原 20x 档，全天候重度使用 |
| [OpenAI Codex 编程点数包](https://topupcat.com/zh-cn/credits/?utm_source=github&utm_medium=repo&utm_campaign=guide) | 官方按量点数 | ¥109 起（250~2500 点） | 在用 Go/Plus/Pro 即充即到，免密码全自动 |
| [Grok · X · Cursor 三合一](https://topupcat.com/zh-cn/grok/?utm_source=github&utm_medium=repo&utm_campaign=guide) | Plus~Ultra | ¥89 起 | `grok.com` `sso` 免密校验，Plus/Premium/Super/Ultra |
| [Netflix 港区 4K 车位](https://topupcat.com/zh-cn/netflix/?utm_source=github&utm_medium=repo&utm_campaign=guide) | HK$118/整号 | ¥33/月（季付 ¥99） | 独立 Profile + 4 位 PIN，自助提取电视同户验证码 |

> 完整图文步骤见 **[docs/chatgpt-plus.md](docs/chatgpt-plus.md)** 或站内 **[五步自助充值教程](https://topupcat.com/zh-cn/guide/?utm_source=github&utm_medium=repo&utm_campaign=guide)**。

---

## 三、三步快速上手

1. **下单**：在 TopupCat 选套餐，通过支付宝（官方直连当面付 · 0 手续费）、四链 USDT（0 手续费实时汇率）、香港转数快 FPS 或 AlipayHK 付款。
2. **提交会话**：按提示把 `chatgpt.com/api/auth/session` 的 session 粘贴提交（不是密码）。
3. **等充值**：系统核验账号后自动充值，通常几分钟到账，到账后登录 ChatGPT 确认即可。

---

## 四、目录导航

| 文档 | 内容 |
|---|---|
| [docs/chatgpt-plus.md](docs/chatgpt-plus.md) | Plus 充值完整图文步骤 + 72 小时临期覆盖规则 |
| [docs/chatgpt-pro.md](docs/chatgpt-pro.md) | Pro 100 / 200 怎么选、在用自动续费与 Codex 点数包加购 |
| [docs/netflix-4k.md](docs/netflix-4k.md) | Netflix 港区 4K 独立 PIN 车位与电视同户验证码教程 |
| [docs/codex-credits.md](docs/codex-credits.md) | OpenAI Codex 编程点数包（250~2500 点）购买与使用说明 |
| [docs/claude-gemini-grok.md](docs/claude-gemini-grok.md) | Codex、Grok·Cursor 与其他海外 AI 工具官方开通路径说明 |
| [docs/payment-methods.md](docs/payment-methods.md) | 支付宝 / 4 链 USDT / 香港转数快 FPS / AlipayHK / 虚拟卡 / 礼品卡全对比（暂不支持微信支付） |
| [docs/account-safety.md](docs/account-safety.md) | 封号红线 + session 安全 + IP 注意 |
| [docs/faq.md](docs/faq.md) | 常见问题速查 |

---

## 五、安全提醒（务必看）

- **永远不要把自己的 ChatGPT 密码、验证码、恢复码交给任何第三方**。正规代充只要 session，不要密码。
- session 等同于登录凭证，别发给陌生人；充值完成后建议退出重新登录刷新一次。
- 「成品号」「黑卡」「共享号」便宜，但属于月抛/日抛，随时掉，别为了省几十块丢账号。
- 代充本质是第三方操作，存在账号风控风险，请自行评估。

---

## 六、常见坑速查

- 已有未到期订阅 → 官方一般不能叠加，需等到期或选择覆盖（见 plus 文档）。
- 新账号用 Codex 可能要手机验证 → 用接码平台，或升级会员后多数不再提示。
- 充值后掉订阅 → 30 天质保内按剩余天数退款，别急着自己改账号。

---

## 七、English Quick Guide (Multi-Channel Instant Top-Up)

Looking for an automated way to top up your own **ChatGPT Go / Plus / Pro**, **OpenAI Codex Credits**, **Grok · X · Cursor**, or **Netflix HK 4K slot** without an overseas credit card?

- **Storefront (English)**: [TopupCat English Home](https://topupcat.com/en/?utm_source=github&utm_medium=repo&utm_campaign=guide)
- **ChatGPT Plus Top-Up (¥149 / ¥159 72h overwrite)**: [en/chatgpt/plus](https://topupcat.com/en/chatgpt/plus/?utm_source=github&utm_medium=repo&utm_campaign=guide)
- **ChatGPT Pro 100 / 200 Recharge**: [en/chatgpt/pro](https://topupcat.com/en/chatgpt/pro/?utm_source=github&utm_medium=repo&utm_campaign=guide)
- **OpenAI Codex Credits & Grok · Cursor**: [en/credits](https://topupcat.com/en/credits/?utm_source=github&utm_medium=repo&utm_campaign=guide) · [en/grok](https://topupcat.com/en/grok/?utm_source=github&utm_medium=repo&utm_campaign=guide)
- **Payment & Safety**: Pay via **Mainland Alipay (0% fee)**, **4-chain USDT (TRC20 / BEP20 / Polygon / X Layer, 0% fee)**, **Hong Kong FPS**, or **AlipayHK**. No account password required — session verification runs before payment, with full refund on failure and a 30-day warranty.

---

*本项目持续更新，欢迎 Star / Fork。内容有误或方案过期，请提 Issue。*
