# shadowrocket-rules

Shadowrocket 分流规则集（`.list`）与完整配置，由自建 Egern/Anywhere 规则同步转换维护。

## 配置（推荐）

小火箭「配置」→ 右上角 + → 从 URL 下载：

```
https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/encore.conf
```

Apple TV 专用：导入后 Proxy 组选好节点，全局路由选「配置」。DNS 已做防泄漏：
直连域名国内 DoH 加密解析、代理域名交节点远端解析、不回退系统 DNS、
劫持硬编码 DNS、拒绝 DoT/DoQ 绕过。

## 规则集

| 规则集 | 地址 |
| --- | --- |
| Lan | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Lan.list |
| Tencent | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Tencent.list |
| Douyin | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Douyin.list |
| AppleDirect | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/AppleDirect.list |
| AppleProxy | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/AppleProxy.list |
| Instagram-Muse | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Instagram-Muse.list |
| OpenAI | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/OpenAI.list |
| YouTube | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/YouTube.list |
| Spotify | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Spotify.list |
| Telegram | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Telegram.list |
| Twitter | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Twitter.list |
| Talkatone | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/Talkatone.list |
| GoogleVoice | https://raw.githubusercontent.com/bsghr/shadowrocket-rules/main/rules/GoogleVoice.list |
