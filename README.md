<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="76" height="76" alt="VulnSignal Logo" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  <strong>Real-Time Vulnerability Intelligence & Exploit Telemetry — Signal over Noise</strong>
</p>

<p align="center">
  <a href="#-what-is-vulnsignal">English</a> · <a href="#-简体中文说明">简体中文</a>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><img src="https://img.shields.io/badge/Live_Dashboard-Open_Radar-06b6d4?style=for-the-badge" alt="Live Dashboard" /></a>
  <a href="feeds/latest.json"><img src="https://img.shields.io/badge/JSON_Feed-latest.json-10b981?style=for-the-badge" alt="JSON Feed" /></a>
  <a href="https://yuzusa1t.github.io/VulnSignal/rss/critical.xml"><img src="https://img.shields.io/badge/RSS-critical.xml-f97316?style=for-the-badge" alt="Critical RSS" /></a>
</p>

---

## 💡 What is VulnSignal?

Every day, hundreds of raw CVEs flood NVD and GitHub — most are low-impact noise, and many public "CVE PoC" repositories are fake malware lures.

**VulnSignal** cuts through the noise. Updated automatically every **3 hours**, it correlates **CISA KEV**, **FIRST EPSS**, **CVEProject / GHSA**, **GitHub PoCs**, **Nuclei Templates**, **Exploit-DB**, **Metasploit**, and **security researcher telemetry** into a single prioritized intelligence hub — so defenders, SecOps teams, and researchers immediately see **what actually matters today**.

> ⭐ **If VulnSignal saves you time triaging CVEs or helps you avoid fake PoCs, please give this repository a Star to follow daily automated updates!**

### ✨ Why Star & Bookmark This Repo?
- **🎯 Actionable Priority Score (`0–100`)**: Ranks vulnerabilities by real-world urgency (in-the-wild KEV + EPSS + weaponization + community buzz + freshness decay), not just raw CVSS.
- **🛡️ Malware-Filtered GitHub PoCs**: Automatically evaluates public PoC repos (`Verified` / `Unverified` / `Suspicious`) and hides suspected phishing/infostealer lures.
- **📋 Structured 7-Field Advisories**: Concise, ready-to-use vulnerability cards (`Name · Type · Severity · Impact · Affected Scope · Remediation · References`) with bilingual **EN / 中文** support.
- **⚡ Multi-Source Weaponization**: One-stop visibility across **GitHub PoCs**, **Nuclei Templates** (1-click scan command), **Exploit-DB**, and **Metasploit**.
- **📡 Ready for Automation**: Free static **JSON**, **CSV**, and **tiered RSS** feeds ready for SIEMs, scripts, and RSS readers.

---

## 📦 What's Inside This Repository

| Path | Description |
| :--- | :--- |
| **[Live Web Dashboard](https://yuzusa1t.github.io/VulnSignal/)** | Interactive dark-mode radar (EN / 中文 toggle, fullscreen 7-field advisories, 1-click copy) |
| [`feeds/latest.json`](feeds/latest.json) | 30-day active vulnerability intelligence feed (full structured JSON) |
| [`feeds/kev_poc.json`](feeds/kev_poc.json) | High-priority subset (CISA KEV, Verified PoCs, or Nuclei-ready CVEs) |
| [`feeds/hot_cves.csv`](feeds/hot_cves.csv) | Flat CSV summary table for spreadsheets & scripts |
| [`cves/`](cves/) | Concise 7-field Markdown advisories archived by year (`Score ≥ 70` or KEV) |
| [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) · [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml) | Tiered RSS 2.0 feeds for real-time monitoring |

---

## 📊 Live Snapshot (`2026-12-25T09:32:28Z`)

| 24h Hot Signals | Active CISA KEV | Verified PoC CVEs | Suspicious PoCs Filtered | Nuclei Ready |
| :---: | :---: | :---: | :---: | :---: |
| **62** | **75** | **69** | 🛡️ **11** | ⚡ **34** |

---

## 🔥 Top Hot Signals (Auto-Updated Every 3h)

| Score | CVE | CVSS | EPSS | Signals | GitHub PoC (Verified / Blocked) | Detection |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| **80** | [**CVE-2026-142748**](cves/2026/CVE-2026-142748.md) | `9.8` | `99.8%` | 🚨 KEV 💣 MSF  | 🟢 1 / 🔴 4 blocked | ⚡ Nuclei |
| **80** | [**CVE-2026-63030**](cves/2026/CVE-2026-63030.md) | `9.8` | `96.3%` | 🚨 KEV 💣 MSF  | 🟢 1 | ⚡ Nuclei |
| **80** | [**CVE-2026-15409**](cves/2026/CVE-2026-15409.md) | `10.0` | `91.5%` | 🚨 KEV 💣 MSF  | 🟢 0 / 🔴 1 blocked | ⚡ Nuclei |
| **80** | [**CVE-2026-125615**](cves/2026/CVE-2026-125615.md) | `9.8` | `74.6%` | 🚨 KEV  | 🟢 3 | ⚡ Nuclei |
| **80** | [**CVE-2026-142383**](cves/2026/CVE-2026-142383.md) | `9.8` | `71.9%` | 🚨 KEV 💣 MSF  | 🟢 0 | ⚡ Nuclei |
| **80** | [**CVE-2025-32432**](cves/2025/CVE-2025-32432.md) | `10.0` | `99.8%` | 🚨 KEV 💣 MSF 📦 EDB  | 🟢 1 | ⚡ Nuclei |
| **80** | [**CVE-2025-55182**](cves/2025/CVE-2025-55182.md) | `10.0` | `99.7%` | 🚨 KEV 💣 MSF 📦 EDB  | 🟢 0 | ⚡ Nuclei |
| **78** | [**CVE-2026-109619**](cves/2026/CVE-2026-109619.md) | `9.2` | `100.0%` | 🚨 KEV 💣 MSF 📦 EDB  | 🟢 1 | ⚡ Nuclei |
| **78** | [**CVE-2026-109618**](cves/2026/CVE-2026-109618.md) | `9.2` | `100.0%` | 🚨 KEV 💣 MSF 📦 EDB  | 🟢 1 | ⚡ Nuclei |
| **78** | [**CVE-2026-41940**](cves/2026/CVE-2026-41940.md) | `9.3` | `98.9%` | 🚨 KEV 💣 MSF 📦 EDB  | 🟢 0 / 🔴 1 blocked | ⚡ Nuclei |


👉 **[Explore All Signals on the Interactive Dashboard →](https://yuzusa1t.github.io/VulnSignal/)**

---

## ⚠️ Disclaimer & Legal Notice

- **Public Telemetry Aggregation Only**: VulnSignal only collects, indexes, and summarizes publicly available vulnerability metadata and open-source references from public feeds (CISA, FIRST, CVEProject, GitHub, Exploit-DB, etc.). **This project does NOT host, create, or distribute any exploit payloads or malicious tools.**
- **Defensive & Authorized Use Only**: All information provided here is strictly for defensive security operations, vulnerability remediation, threat monitoring, and authorized security research. Any unauthorized testing or misuse is strictly prohibited, and the maintainers assume no liability for any consequences resulting from the use of third-party links or data.
- **Third-Party PoC Warning**: Automated PoC trust ratings are heuristic aids only and do not guarantee safety. Always inspect external repositories inside an isolated sandbox environment.

---

## 🇨🇳 简体中文说明

### 💡 项目简介
每天 NVD 与 GitHub 上都会涌现大量低价值漏洞噪音，同时充斥着伪装成 CVE PoC 的钓鱼木马仓库。

**VulnSignal** 是一个**每 3 小时自动刷新**的实时漏洞威胁情报与利用态势监测平台。它融合 **CISA KEV（在野利用）**、**FIRST EPSS（利用概率）**、**CVEProject / GHSA**、**GitHub PoC 仓库**、**Nuclei 检测模板**、**Exploit-DB**、**Metasploit** 与安全社区舆情，帮助蓝队、安全运营（SecOps）与安全研究员一眼锁定**今天真正值得关注的高危实战漏洞**。

> ⭐ **如果 VulnSignal 帮你节省了每天筛选高危漏洞的时间，欢迎点一个 Star 持续追踪每日自动更新！**

### ✨ 核心亮点
- **🎯 综合实战优先级评分（`0–100`）**：综合在野利用、EPSS、武器化程度、社区讨论热度与时间衰减，彻底告别纯 CVSS 刷屏。
- **🛡️ GitHub PoC 可信度评级与防投毒拦截**：自动对公开 PoC 仓库进行多维静态安全评估（`Verified` / `Unverified` / `Suspicious`），默认折叠疑似钓鱼/窃密投毒仓。
- **📋 7 要素标准漏洞情报卡**：提炼「漏洞名称、漏洞类型、危害等级、漏洞危害、影响范围、修复方案、参考链接」，支持 **EN / 中文** 双语切换与一键复制通报。
- **⚡ 全类型武器化聚合**：一站式覆盖 GitHub 各语言 PoC 仓库、Nuclei（支持一键复制扫描命令）、Exploit-DB 与 Metasploit 模块。
- **📡 标准化开放情报出口**：免费提供静态 `JSON`、`CSV` 与分级 `RSS`，可直接接入 SIEM、脚本或 RSS 阅读器。

### 📦 仓库内容说明
- **[在线交互式看板（支持中英切换）](https://yuzusa1t.github.io/VulnSignal/)**：深色威胁情报终端，支持全屏双栏详情页与 `#/cve/CVE-xxxx` 直链分享
- [`feeds/latest.json`](feeds/latest.json) / [`feeds/kev_poc.json`](feeds/kev_poc.json) / [`feeds/hot_cves.csv`](feeds/hot_cves.csv)：近 30 天结构化情报数据与高优子集
- [`cves/`](cves/)：按年份归档的高优漏洞 7 要素 Markdown 情报卡（内置中英双语）
- [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) · [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml)：高优与全量 RSS 订阅源

### ⚠️ 免责声明
本项目仅对互联网公开的漏洞情报、官方通告及开源社区公开链接进行自动化采集、去噪与结构化整理，**不存储、不编写、不分发任何漏洞利用载荷或攻击工具**。所有数据仅供安全防御、漏洞排查、应急响应与合法授权的安全研究使用；第三方外链及 PoC 存在潜在风险，请务必在隔离沙箱中自行核验，因违规使用或访问第三方内容产生的一切后果均由使用者自行承担。