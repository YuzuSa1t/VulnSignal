<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="76" height="76" alt="VulnSignal Logo" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  <strong>实时漏洞威胁情报与利用态势监测平台 — 去噪提纯 · 高信噪比</strong>
</p>

<p align="center">
  🌐 <strong>在线雷达看板：</strong> <a href="https://yuzusa1t.github.io/VulnSignal/">https://yuzusa1t.github.io/VulnSignal/</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><img src="https://img.shields.io/badge/在线雷达看板-立即打开-06b6d4?style=for-the-badge" alt="在线雷达看板" /></a>
  <a href="feeds/latest.json"><img src="https://img.shields.io/badge/JSON_情报流-latest.json-10b981?style=for-the-badge" alt="JSON 情报流" /></a>
  <a href="https://yuzusa1t.github.io/VulnSignal/rss/critical.xml"><img src="https://img.shields.io/badge/高优_RSS-critical.xml-f97316?style=for-the-badge" alt="高优 RSS" /></a>
</p>

---

## 💡 项目简介

每天 NVD 与 GitHub 上都会涌现大量低价值漏洞噪音，同时充斥着伪装成 CVE PoC 的钓鱼木马仓库。

**VulnSignal** 是一个**每 2 小时自动刷新**的实时漏洞威胁情报与利用态势监测平台。它融合 **CISA KEV（在野利用）**、**FIRST EPSS（利用概率）**、**CVEProject / GHSA**、**GitHub PoC 仓库**、**Nuclei 检测模板**、**Exploit-DB**、**Metasploit** 与 **AI 7 要素精洗通告**，帮助蓝队、安全运营（SecOps）与安全研究员一眼锁定**今天真正值得关注的高危实战漏洞**。

- 🌐 **在线访问地址**：https://yuzusa1t.github.io/VulnSignal/
- ⭐ **如果 VulnSignal 帮你节省了每天筛选高危漏洞的时间，欢迎点一个 Star 持续追踪每日自动更新！**

### ✨ 核心亮点
- **🔥 每日热门情报 & 一页多榜大屏**：首页零点击直出 **近 24 小时精选 Top 5**，下方 3 列并排展示 **在野利用榜**、**可信 PoC 榜**、**近 7 天周榜**。
- **🛰️ 六维威胁雷达图 & 全网热度值（`0–100`）**：直观呈现严重度、在野利用、武器化、全网热度、新鲜度、可信度六维雷达，搭配 **迷你热度走势折线（Sparkline）**、**持续上榜天数** 与 **排名升降/掉榜追踪**。
- **🛡️ GitHub PoC 可信度评级与防投毒拦截**：自动静态评估公开 PoC 仓库（`Verified` / `Unverified` / `Suspicious`），高可信高 Star 优先置顶，默认折叠疑似钓鱼/窃密投毒仓。
- **📋 AI 精洗 7 要素标准漏洞情报卡**：提炼「漏洞名称、漏洞类型、危害等级、漏洞危害、影响范围、修复方案、参考链接」，支持 **EN / 中文** 双语瞬切与一键复制通报。
- **⚡ 全类型武器化聚合**：一站式覆盖 GitHub 各语言 PoC 仓库、Nuclei（支持一键复制扫描命令）、Exploit-DB 与 Metasploit 模块。
- **📡 标准化开放情报出口**：免费提供静态 `JSON`、`CSV` 与分级 `RSS`，可直接接入 SIEM、脚本或 RSS 阅读器。

---

## 📦 仓库内容说明

| 路径 | 说明 |
| :--- | :--- |
| **[在线交互式看板](https://yuzusa1t.github.io/VulnSignal/)**（`https://yuzusa1t.github.io/VulnSignal/`） | 深色威胁情报大屏（中英双语、六维雷达图、热度走势折线、全屏 7 要素通告） |
| [`feeds/latest.json`](feeds/latest.json) | 近 30 天活跃漏洞全量结构化 JSON 情报 |
| [`feeds/kev_poc.json`](feeds/kev_poc.json) | 高优子集（在野 KEV、含可信 PoC 或已有 Nuclei 模板） |
| [`feeds/hot_cves.csv`](feeds/hot_cves.csv) | 扁平 CSV 榜单，方便表格或脚本直接导入 |
| [`cves/`](cves/) | 按年份归档的高优漏洞 7 要素 Markdown 情报卡（内置中英双语） |
| [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) · [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml) | 分级 RSS 2.0 订阅源（高优 / 全量） |

---

## 📊 当前实时快照（`2026-12-31T01:06:58Z`）

| 24h 热点信号 | 在野利用 (CISA KEV) | 可信 PoC 覆盖 | 已拦截疑似投毒仓 | Nuclei 检测就绪 |
| :---: | :---: | :---: | :---: | :---: |
| **87** | **86** | **75** | 🛡️ **2** | ⚡ **31** |

---

## 🔥 当前热门高优信号（每 2 小时自动刷新）

| 综合分 | 热度 | CVE 编号 | CVSS | EPSS | 威胁标签 | GitHub PoC（可信 / 已拦截） | 检测模板 |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| **96** | 🔥 `80` | [**CVE-2026-142748**](cves/2026/CVE-2026-142748.md) | `9.8` | `99.8%` | 🚨 KEV 💣 MSF ✨ AI | 🟢 10 | ⚡ Nuclei |
| **91** | 🔥 `55` | [**CVE-2025-55182**](cves/2025/CVE-2025-55182.md) | `10.0` | `99.7%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 2 | ⚡ Nuclei |
| **90** | 🔥 `51` | [**CVE-2026-125615**](cves/2026/CVE-2026-125615.md) | `9.8` | `82.5%` | 🚨 KEV ✨ AI | 🟢 3 | ⚡ Nuclei |
| **89** | 🔥 `70` | [**CVE-2026-105519**](cves/2026/CVE-2026-105519.md) | `8.1` | `98.6%` | 🚨 KEV ✨ AI | 🟢 10 | ⚡ Nuclei |
| **88** | 🔥 `42` | [**CVE-2025-24893**](cves/2025/CVE-2025-24893.md) | `9.8` | `99.9%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 1 | ⚡ Nuclei |
| **88** | 🔥 `42` | [**CVE-2025-49113**](cves/2025/CVE-2025-49113.md) | `9.9` | `99.6%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 1 | ⚡ Nuclei |
| **86** | 🔥 `32` | [**CVE-2025-20281**](cves/2025/CVE-2025-20281.md) | `10.0` | `97.8%` | 🚨 KEV ✨ AI | 🟢 1 | ⚡ Nuclei |
| **85** | 🔥 `35` | [**CVE-2026-109619**](cves/2026/CVE-2026-109619.md) | `9.2` | `100.0%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 0 | ⚡ Nuclei |
| **85** | 🔥 `35` | [**CVE-2026-109618**](cves/2026/CVE-2026-109618.md) | `9.2` | `100.0%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 0 | ⚡ Nuclei |
| **85** | 🔥 `35` | [**CVE-2026-41940**](cves/2026/CVE-2026-41940.md) | `9.3` | `98.9%` | 🚨 KEV 💣 MSF 📦 EDB ✨ AI | 🟢 0 | ⚡ Nuclei |


👉 **[前往在线交互式看板查看全部情报：https://yuzusa1t.github.io/VulnSignal/ →](https://yuzusa1t.github.io/VulnSignal/)**

---

## ⚠️ 免责声明

- **仅做公开情报采集聚合**：本项目仅对互联网公开的漏洞情报、官方通告及开源社区公开链接进行自动化采集、去噪与结构化整理，**不存储、不编写、不分发任何漏洞利用载荷或攻击工具**。
- **仅限防御与合法授权研究**：所有数据仅供安全防御、漏洞排查、应急响应与合法授权的安全研究使用，严禁用于任何未授权渗透或非法用途。
- **第三方 PoC 风险提示**：自动化 PoC 可信度评级仅为启发式辅助参考，不保证绝对安全；访问或评估任何第三方外链及 PoC 代码前请务必使用隔离沙箱，因违规使用或访问第三方内容产生的一切后果均由使用者自行承担。