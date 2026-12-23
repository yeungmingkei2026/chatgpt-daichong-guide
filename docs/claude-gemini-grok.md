---
title: Claude、Gemini、Grok·Cursor 与 Codex 全自动充值及风控说明
description: TopupCat 六大自营海外 AI 会员全自动直充说明：Claude 美区卡付（KYC 门槛与封号风险）、Gemini 美区正价（个人 Gmail 与关付款资料）、Grok 六档含 33% 优惠与 Codex 点数包。
---
# Claude、Gemini、Grok·Cursor 与 Codex 全自动充值及风控说明

> **最后更新：2026-12-23**。Claude、Gemini、Grok · X · Cursor 与 OpenAI Codex 点数均已支持免密码全自动卡付直充；其中 Claude 与 Gemini 有严格的账号前置条件与风控责任边界，请逐条核对后再下单。

---

## 一、六大自营直充入口与定价速览

[TopupCat 充值猫](https://topupcat.com/zh-cn/?utm_source=github&utm_medium=repo&utm_campaign=guide) **现已自营以下六大核心业务**：

1. **[ChatGPT Go / Plus / Pro 自助代充](https://topupcat.com/zh-cn/chatgpt/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（免密码 `session` 离线验签；Plus `≤72h` 苹果覆盖**仅限原苹果 App Store 渠道 `chatgpt_mobile_ios` 且非 Gmail**）；
2. **[Claude Pro / Max 美区卡付直充](https://topupcat.com/zh-cn/claude/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（Pro ¥199 / Max 5X ¥1,029 / Max 20X ¥2,079，凭 `claude.ai` `sessionKey` 全自动直充）；
3. **[Gemini 美区正价 & iOS 土区质保直充](https://topupcat.com/zh-cn/gemini/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（**iOS 土区质保：Pro ¥189 / Ultra 5X ¥889 / Ultra 20X ¥1,839**；**美区正价：Plus ¥99 / Pro ¥199 / Ultra 5X ¥979 / Ultra 20X ¥1,979**；均限个人 `@gmail.com`）；
4. **[OpenAI Codex 编程点数包](https://topupcat.com/zh-cn/credits/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（250 / 500 / 1000 / 2500 点全自动秒充，¥109 起，在用 Go / Plus / Pro 个人号即充即到）；
5. **[Grok · X · Cursor 三合一全自动充值](https://topupcat.com/zh-cn/grok/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（Plus ¥89 / Premium 半价 ¥149 / **Premium 33% 优惠 ¥199** / Premium 常规 ¥299 / Super ¥999 / Ultra ¥1,990，使用 `grok.com` `sso` Cookie 校验，30 天质保）；
6. **[Netflix 港区 4K 独立 PIN 车位](https://topupcat.com/zh-cn/netflix/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（¥33/月，免注册即买，订单页自助提取电视端同户验证码）。

---

## 二、Claude 美区直充：高危前置与售后规则（下单前必读）

- **KYC 实名强前置**：目标账号必须已完成 Claude 官方 KYC 实名认证、目前无有效订阅且无欠费或退款记录；**未过 KYC 严禁下单**（本站不提供 KYC 代认证服务）。
- **凭证提交**：电脑浏览器打开 `https://claude.ai` → F12 → Application → Cookies → 复制以 `sk-ant-sid` 开头的完整 `sessionKey`，全程不要账号密码。
- **高危风险边界（务必确认后再付款）**：
  - Anthropic 对多设备、异地机房 IP 与 API 反代风控极严；**官方封号或停用（含充完秒封）不质保、不退款**。
  - **严禁 API 反代 / 逆向接口 / 多人共享**，建议配合纯净稳定单用户美区住宅 IP 使用（可在 [IP 纯净度检测工具](https://topupcat.com/zh-cn/ip-check/?utm_source=github&utm_medium=repo&utm_campaign=guide) 先测）。
  - **非封号掉订按 75% 按天退款**：若账号未被封禁但在 30 天内订阅异常掉落，按 `实付 × 剩余天数 ÷ 30 × 75%` 折算退款（扣除上游 25% 通道手续费）。

---

## 三、Gemini 双渠道直充（iOS 土区质保 vs 美区正价）与插件规则

- **均仅限个人 `@gmail.com` 免费号**：系统在付款前自动拦截企业/学校（Google Workspace）域名，且账号当前须无任何在用订阅或试用。
- **iOS 土区 30 天质保频道（Pro ¥189 / Ultra 5X ¥889 / Ultra 20X ¥1,839，推荐）**：
  - 享 30 天非封号异常掉订按剩余天数折算退款质保；**免手动关闭 Google 付款资料，也无需导出浏览器全量 Cookie**。
  - 安装页面提供的 **`topupcat-google-helper.zip` v1.1.0（约 12 KB，零 Chrome `debugger` 调试权限）**，在插件内选择「土区质保 (OAuth)」打开 Google 官方登录页授权一次即可，全程经 TopupCat 服务端安全中继换取一次性凭证，**绝不暴露底层代理与密码**。
- **美区正价频道（Plus ¥99 / Pro ¥199 / Ultra 5X ¥979 / Ultra 20X ¥1,979）**：
  - **下单前必先关闭 Google 付款资料**：前往 `https://payments.google.com` → 设置 → 关闭付款资料，并重新打开页面等待加载确认（无付款资料可跳过）。*提醒：关闭可能影响同一 Google 账号下其他付费订阅或礼品卡余额，请自行核对后再操作。*
  - 在 `topupcat-google-helper.zip` 选择「美区正价 (Cookie)」一键复制本地只读 Cookie JSON 提交。
- **质保与责任边界**：**Google 账号被封禁一律不保不退**；Google 账号地区归属、Antigravity（反重力）地区不支持或特定模型可用性不在质保范围内。

---

## 四、Grok · X · Cursor 六档选型与 Codex 补充

- 若你的 Grok 账号触发官方首月 50% 半价活动，选 **Premium 半价 ¥149**；若触发官方 **33% 折扣（67 折）活动**，请选 **Premium 33% 优惠 ¥199**；无官方促销资格则按需求选 Plus ¥89、Premium 常规 ¥299、Super ¥999 或 Ultra ¥1,990。
- OpenAI Codex 基础额度随 Plus / Pro 档位包含；在用 Go / Plus / Pro 个人号可直接加购 **[Codex 编程点数包 ¥109 起](https://topupcat.com/zh-cn/credits/?utm_source=github&utm_medium=repo&utm_campaign=guide)**（12 个月有效，详见 [codex-credits.md](codex-credits.md)）。

---

*安全红线统一看 [account-safety.md](account-safety.md)；常见问题看 [faq.md](faq.md)。*
