<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="76" height="76" alt="VulnSignal Logo" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  <strong>Real-Time Vulnerability Intelligence & Exploit Telemetry — Signal over Noise</strong>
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

**VulnSignal** cuts through the noise. Updated automatically every **12 hours**, it correlates **CISA KEV**, **FIRST EPSS**, **CVEProject / GHSA**, **GitHub PoCs**, **Nuclei Templates**, **Exploit-DB**, **Metasploit**, and **security researcher telemetry** into a single prioritized intelligence hub — so defenders, SecOps teams, and researchers immediately see **what actually matters today**.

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

## 🔥 Top Hot Signals (Auto-Updated Every 12h)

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