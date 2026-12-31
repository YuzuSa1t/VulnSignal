<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="76" height="76" alt="VulnSignal Logo" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  <strong>Real-Time Vulnerability Intelligence & Exploit Telemetry — Signal over Noise</strong>
</p>

<p align="center">
  🌐 <strong>Live Dashboard:</strong> <a href="https://yuzusa1t.github.io/VulnSignal/">https://yuzusa1t.github.io/VulnSignal/</a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README_ZH.md">简体中文</a>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><img src="https://img.shields.io/badge/Live_Dashboard-Open_Radar-06b6d4?style=for-the-badge" alt="Live Dashboard" /></a>
  <a href="feeds/latest.json"><img src="https://img.shields.io/badge/JSON_Feed-latest.json-10b981?style=for-the-badge" alt="JSON Feed" /></a>
  <a href="https://yuzusa1t.github.io/VulnSignal/rss/critical.xml"><img src="https://img.shields.io/badge/RSS-critical.xml-f97316?style=for-the-badge" alt="Critical RSS" /></a>
</p>

---

## 💡 What is VulnSignal?

Every day, hundreds of raw CVEs flood NVD and GitHub — most are low-impact noise, and many public "CVE PoC" repositories are fake malware lures.

**VulnSignal** cuts through the noise. Updated automatically every **2 hours**, it correlates **CISA KEV**, **FIRST EPSS**, **CVEProject / GHSA**, **GitHub PoCs**, **Nuclei Templates**, **Exploit-DB**, **Metasploit**, and **AI-enriched 7-field advisories** into a single prioritized intelligence radar — so defenders, SecOps teams, and researchers immediately see **what actually matters today**.

- 🌐 **Live Interactive Radar**: https://yuzusa1t.github.io/VulnSignal/
- ⭐ **If VulnSignal saves you time triaging CVEs or helps you avoid fake PoCs, please give this repository a Star to follow daily automated updates!**

### ✨ Why Star & Bookmark This Repo?
- **🔥 Daily Hot Briefing & Multi-Board Overview**: Zero-click homepage featuring **Last 24h Top 5** plus side-by-side **In-the-Wild KEV**, **Verified PoC**, and **7-Day Trending** leaderboards.
- **🛰️ 6D Threat Radar & Heat Index (`0–100`)**: Visualizes Severity, Exploitation, Weaponization, Heat, Freshness, and Trust — paired with **Heat Trend Sparklines**, **On-Board Streak**, and **Rank Delta (`NEW` / `▲` / `▼`)**.
- **🛡️ Malware-Filtered GitHub PoCs**: Automatically evaluates public PoC repos (`Verified` / `Unverified` / `Suspicious`), ranks high-trust & high-star repos first, and hides suspected phishing/infostealer lures.
- **📋 AI-Enriched 7-Field Advisories**: Concise, ready-to-use vulnerability cards (`Name · Type · Severity · Impact · Affected Scope · Remediation · References`) with **EN / 中文** toggle and 1-click copy.
- **⚡ Multi-Source Weaponization**: One-stop visibility across **GitHub PoCs**, **Nuclei Templates** (1-click scan command), **Exploit-DB**, and **Metasploit**.
- **📡 Ready for Automation**: Free static **JSON**, **CSV**, and **tiered RSS** feeds ready for SIEMs, scripts, and RSS readers.

---

## 📦 What's Inside This Repository

| Path | Description |
| :--- | :--- |
| **[Live Web Dashboard](https://yuzusa1t.github.io/VulnSignal/)** (`https://yuzusa1t.github.io/VulnSignal/`) | Interactive dark-mode radar (EN / 中文, 6D radar chart, heat sparklines, fullscreen 7-field advisories) |
| [`feeds/latest.json`](feeds/latest.json) | 30-day active vulnerability intelligence feed (full structured JSON) |
| [`feeds/kev_poc.json`](feeds/kev_poc.json) | High-priority subset (CISA KEV, Verified PoCs, or Nuclei-ready CVEs) |
| [`feeds/hot_cves.csv`](feeds/hot_cves.csv) | Flat CSV summary table for spreadsheets & scripts |
| [`cves/`](cves/) | Concise 7-field Markdown advisories archived by year (`Score ≥ 70` or KEV) |
| [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) · [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml) | Tiered RSS 2.0 feeds for real-time monitoring |

---

## 📊 Live Snapshot (`2026-12-31T01:06:58Z`)

| 24h Hot Signals | Active CISA KEV | Verified PoC CVEs | Suspicious PoCs Filtered | Nuclei Ready |
| :---: | :---: | :---: | :---: | :---: |
| **87** | **86** | **75** | 🛡️ **2** | ⚡ **31** |

---

## 🔥 Top Hot Signals (Auto-Updated Every 2h)

| Score | Heat | CVE | CVSS | EPSS | Signals | GitHub PoC (Verified / Blocked) | Detection |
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


👉 **[Explore All Signals on the Live Dashboard: https://yuzusa1t.github.io/VulnSignal/ →](https://yuzusa1t.github.io/VulnSignal/)**

---

## ⚠️ Disclaimer & Legal Notice

- **Public Telemetry Aggregation Only**: VulnSignal only collects, indexes, and summarizes publicly available vulnerability metadata and open-source references from public feeds (CISA, FIRST, CVEProject, GitHub, Exploit-DB, etc.). **This project does NOT host, create, or distribute any exploit payloads or malicious tools.**
- **Defensive & Authorized Use Only**: All information provided here is strictly for defensive security operations, vulnerability remediation, threat monitoring, and authorized security research. Any unauthorized testing or misuse is strictly prohibited, and the maintainers assume no liability for any consequences resulting from the use of third-party links or data.
- **Third-Party PoC Warning**: Automated PoC trust ratings are heuristic aids only and do not guarantee safety. Always inspect external repositories inside an isolated sandbox environment.