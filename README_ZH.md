<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="68" height="68" alt="VulnSignal" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  实时漏洞威胁情报与利用态势监测平台 —— 自动化聚合、优先级排序与可疑 PoC 过滤。
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><strong>https://yuzusa1t.github.io/VulnSignal/</strong></a>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><img src="https://img.shields.io/badge/在线看板-Live-06b6d4?style=flat-square" alt="在线看板" /></a>
  <a href="feeds/latest.json"><img src="https://img.shields.io/badge/数据流-JSON-10b981?style=flat-square" alt="JSON 数据流" /></a>
  <a href="feeds/hot_cves.csv"><img src="https://img.shields.io/badge/榜单-CSV-3b82f6?style=flat-square" alt="CSV 榜单" /></a>
  <a href="https://yuzusa1t.github.io/VulnSignal/rss/critical.xml"><img src="https://img.shields.io/badge/RSS-高优订阅-f97316?style=flat-square" alt="高优 RSS" /></a>
</p>

---

## 项目简介

**VulnSignal** 是一个每 **2 小时** 自动运行的漏洞情报聚合与评估项目。它将公开漏洞披露与在野利用、武器化状态和生态热度进行交叉关联，过滤掉低价值 NVD 噪音以及疑似钓鱼/投毒的假 PoC 仓库，帮助安全运营（SecOps）与研究人员快速锁定真正需要关注的高危漏洞。

当前关联的公开数据源包括：**CISA KEV**、**FIRST EPSS**、**CVEProject (`cvelistV5`)**、**GitHub Security Advisories**、**GitHub PoC 仓库**、**Nuclei Templates**、**Exploit-DB** 与 **Metasploit**。

---

## 实时快照

> 最近更新：`2026-12-31T09:31:10Z` · 在线看板：https://yuzusa1t.github.io/VulnSignal/

| 24h 活跃信号 | 在野利用 (KEV) | 可信 PoC 覆盖 | 已过滤可疑 PoC | Nuclei 模板 |
| :---: | :---: | :---: | :---: | :---: |
| **73** | **88** | **55** | **2** | **33** |

### 当前高优信号 Top 10

| 综合分 | 热度 | CVE 编号 | CVSS | EPSS | 标签 | GitHub PoC | 检测模板 |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| **94** | `71` | [**CVE-2026-142748**](cves/2026/CVE-2026-142748.md) | `9.8` | `99.8%` | `KEV` `MSF` `简报` | 2 可信 | Nuclei |
| **91** | `55` | [**CVE-2025-55182**](cves/2025/CVE-2025-55182.md) | `10.0` | `99.7%` | `KEV` `MSF` `EDB` `简报` | 2 可信 | Nuclei |
| **88** | `42` | [**CVE-2026-90436**](cves/2026/CVE-2026-90436.md) | `9.8` | `99.7%` | `KEV` `MSF` `简报` | 0 可信 | Nuclei |
| **88** | `42` | [**CVE-2025-24893**](cves/2025/CVE-2025-24893.md) | `9.8` | `99.9%` | `KEV` `MSF` `EDB` `简报` | 1 可信 | Nuclei |
| **88** | `42` | [**CVE-2025-49113**](cves/2025/CVE-2025-49113.md) | `9.9` | `99.6%` | `KEV` `MSF` `EDB` `简报` | 1 可信 | Nuclei |
| **86** | `32` | [**CVE-2026-20253**](cves/2026/CVE-2026-20253.md) | `9.8` | `96.9%` | `KEV` `简报` | 1 可信 | Nuclei |
| **86** | `32` | [**CVE-2025-20281**](cves/2025/CVE-2025-20281.md) | `10.0` | `97.8%` | `KEV` `简报` | 1 可信 | Nuclei |
| **85** | `35` | [**CVE-2026-109619**](cves/2026/CVE-2026-109619.md) | `9.2` | `100.0%` | `KEV` `MSF` `EDB` `简报` | 0 可信 | Nuclei |
| **85** | `35` | [**CVE-2026-109618**](cves/2026/CVE-2026-109618.md) | `9.2` | `100.0%` | `KEV` `MSF` `EDB` `简报` | 0 可信 | Nuclei |
| **85** | `35` | [**CVE-2026-41940**](cves/2026/CVE-2026-41940.md) | `9.3` | `98.9%` | `KEV` `MSF` `EDB` `简报` | 0 可信 | Nuclei |


查看完整交互式雷达（24h/7d 榜单、六维威胁雷达图、热度走势折线与双语详情页）：**[https://yuzusa1t.github.io/VulnSignal/](https://yuzusa1t.github.io/VulnSignal/)**

---

## 核心能力

- **综合实战分与热度指数（`0–100`）** —— 综合 CVSS 严重度、在野利用（KEV / EPSS）、武器化成熟度、GitHub 生态热度与时间衰减进行排序，替代单纯按发布时间或 CVSS 平铺。
- **GitHub PoC 可信度评估与投毒过滤** —— 基于静态启发式规则将公开 PoC 划分为 `verified` / `unverified` / `suspicious`，高可信高 Star 优先展示，疑似钓鱼或携带恶意载荷的仓库默认折叠预警。
- **7 要素标准化漏洞通告** —— 对高优热点自动提炼「漏洞名称、漏洞类型、危害等级、漏洞危害、影响范围、修复方案、参考链接」，提供中英双语展示与一键复制。
- **多源武器化聚合** —— 统一索引各语言 GitHub PoC、Nuclei 模板（附一键扫描命令）、Exploit-DB 与 Metasploit 模块。
- **热度轨迹与榜单追踪** —— 按日沉淀热度走势曲线、持续上榜天数、排名升降与近期降温掉榜记录。

---

## 仓库目录与开放数据

| 资源 | 说明 |
| :--- | :--- |
| [在线交互式看板](https://yuzusa1t.github.io/VulnSignal/) | 深色威胁情报大屏（`https://yuzusa1t.github.io/VulnSignal/`） |
| [`feeds/latest.json`](feeds/latest.json) | 近 30 天活跃漏洞结构化全量 JSON |
| [`feeds/kev_poc.json`](feeds/kev_poc.json) | 仅包含 CISA KEV、可信 PoC 或 Nuclei 就绪的高优子集 |
| [`feeds/hot_cves.csv`](feeds/hot_cves.csv) | 扁平 CSV 导出，便于表格或脚本消费 |
| [`cves/`](cves/) | 按年份归档的单漏洞 7 要素 Markdown 情报卡 |
| [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) / [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml) | 分级 RSS 2.0 订阅源（高优 / 全量） |

### 命令行快速消费示例

```bash
# 拉取当前综合分最高的前 5 条漏洞
curl -sL https://yuzusa1t.github.io/VulnSignal/data/latest.json | jq '.items[:5] | map({cve: .cve_id, score: .actionable_score, heat: .heat_score, kev: .is_kev})'
```

---

## 免责声明

本项目仅对互联网公开的漏洞元数据、官方通告及开源社区公开链接进行自动化采集、索引与结构化整理，**不托管、不编写、不分发任何漏洞利用载荷或攻击工具**。

所有内容仅供安全防御、漏洞排查、应急响应与合法授权的安全研究使用。自动化 PoC 可信度评级仅为启发式辅助参考，不保证绝对安全；评估任何第三方外部代码前请务必在隔离沙箱环境中进行，因违规使用产生的一切后果由使用者自行承担。