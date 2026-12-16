# AdBlock Rules

## 订阅链接

```
https://raw.githubusercontent.com/emanresubuh/ad-rules/main/rule_srs/adblock_rules.srs
```

## 最新构建报告

## 📦 AdBlock Rules — 2026-12-16 20:56 CST

### 📊 本次统计

| 项目 | 数量 |
|---|---|
| 订阅源数量 | 5 个 |
| 订阅解析原始域名 | 279127 个 |
| 自定义屏蔽追加 | 89 个 |
| 白名单移除 | 2 个 |
| 子域名去冗余前 | 279210 个 |
| **最终规则数量** | **274056 个** |
| SRS 文件大小 | 2091.8 KB |

### 📈 变化对比

🔻 较上次减少 **1246** 条

### 📥 订阅源明细

  - `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt` → 解析出 **236991** 个域名
  - `https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/AWAvenue-Ads-Rule.txt` → 解析出 **977** 个域名
  - `https://anti-ad.net/adguard.txt` → 解析出 **101283** 个域名
  - `https://bufanche.com/downloads/privacy-blocklist/domains-A.txt` → 解析出 **352** 个域名
  - `https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/pro.txt?ref_type=heads` → 解析出 **236991** 个域名

### 🚀 使用方式

在 sing-box 配置中引用（DNS 规则和路由规则均可）：

```json
{
  "type": "remote",
  "tag": "adblock",
  "url": "https://raw.githubusercontent.com/emanresubuh/ad-rules/main/rule_srs/adblock_rules.srs",
  "update_interval": "24h"
}
```