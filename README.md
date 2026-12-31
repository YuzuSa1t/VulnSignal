<p align="center">
  <img src="https://yuzusa1t.github.io/VulnSignal/logo.svg" width="68" height="68" alt="VulnSignal" />
</p>

<h1 align="center">VulnSignal</h1>

<p align="center">
  Real-time vulnerability intelligence and exploit telemetry — curated, prioritized, and malware-filtered.
</p>

<p align="center">
  <strong>English</strong> · <a href="README_ZH.md">简体中文</a>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><strong>https://yuzusa1t.github.io/VulnSignal/</strong></a>
</p>

<p align="center">
  <a href="https://yuzusa1t.github.io/VulnSignal/"><img src="https://img.shields.io/badge/Dashboard-Live-06b6d4?style=flat-square" alt="Live Dashboard" /></a>
  <a href="feeds/latest.json"><img src="https://img.shields.io/badge/Feed-JSON-10b981?style=flat-square" alt="JSON Feed" /></a>
  <a href="feeds/hot_cves.csv"><img src="https://img.shields.io/badge/Feed-CSV-3b82f6?style=flat-square" alt="CSV Feed" /></a>
  <a href="https://yuzusa1t.github.io/VulnSignal/rss/critical.xml"><img src="https://img.shields.io/badge/RSS-Critical-f97316?style=flat-square" alt="Critical RSS" /></a>
</p>

---

## Overview

**VulnSignal** continuously correlates public vulnerability disclosures with real-world exploitation and weaponization signals. Updated every **2 hours**, it filters out low-impact NVD noise and suspected malware-lure PoC repositories to surface the CVEs that require immediate attention.

Data sources include **CISA KEV**, **FIRST EPSS**, **CVEProject (`cvelistV5`)**, **GitHub Security Advisories**, **GitHub PoC repositories**, **Nuclei Templates**, **Exploit-DB**, and **Metasploit**.

---

## Live Snapshot

> Last updated: `2026-12-31T17:56:56Z` · Interactive dashboard: https://yuzusa1t.github.io/VulnSignal/

| 24h Active | CISA KEV | Verified PoC CVEs | Suspicious PoCs Filtered | Nuclei Templates |
| :---: | :---: | :---: | :---: | :---: |
| **71** | **90** | **64** | **3** | **33** |

### Top Prioritized Signals

| Score | Heat | CVE | CVSS | EPSS | Context | GitHub PoCs | Detection |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| **94** | `71` | [**CVE-2026-142748**](cves/2026/CVE-2026-142748.md) | `9.8` | `99.8%` | `KEV` `MSF` `Brief` | 3 verified | Nuclei |
| **91** | `55` | [**CVE-2025-55182**](cves/2025/CVE-2025-55182.md) | `10.0` | `99.7%` | `KEV` `MSF` `EDB` `Brief` | 2 verified | Nuclei |
| **88** | `49` | [**CVE-2026-109618**](cves/2026/CVE-2026-109618.md) | `9.2` | `100.0%` | `KEV` `MSF` `EDB` `Brief` | 2 verified | Nuclei |
| **88** | `42` | [**CVE-2026-90436**](cves/2026/CVE-2026-90436.md) | `9.8` | `99.7%` | `KEV` `MSF` `Brief` | 0 verified | Nuclei |
| **88** | `42` | [**CVE-2025-24893**](cves/2025/CVE-2025-24893.md) | `9.8` | `99.9%` | `KEV` `MSF` `EDB` `Brief` | 1 verified | Nuclei |
| **88** | `42` | [**CVE-2025-49113**](cves/2025/CVE-2025-49113.md) | `9.9` | `99.6%` | `KEV` `MSF` `EDB` `Brief` | 1 verified | Nuclei |
| **86** | `42` | [**CVE-2026-109619**](cves/2026/CVE-2026-109619.md) | `9.2` | `100.0%` | `KEV` `MSF` `EDB` `Brief` | 1 verified | Nuclei |
| **86** | `32` | [**CVE-2026-20253**](cves/2026/CVE-2026-20253.md) | `9.8` | `96.9%` | `KEV` `Brief` | 1 verified | Nuclei |
| **86** | `32` | [**CVE-2025-20281**](cves/2025/CVE-2025-20281.md) | `10.0` | `97.8%` | `KEV` `Brief` | 1 verified | Nuclei |
| **85** | `35` | [**CVE-2026-41940**](cves/2026/CVE-2026-41940.md) | `9.3` | `98.9%` | `KEV` `MSF` `EDB` `Brief` | 0 verified | Nuclei |


Full interactive radar (24h/7d leaderboards, 6-dimension threat radar, heat trendlines, and bilingual advisories): **[https://yuzusa1t.github.io/VulnSignal/](https://yuzusa1t.github.io/VulnSignal/)**

---

## Key Capabilities

- **Actionable Priority & Heat Scoring (`0–100`)** — Ranks CVEs by combining CVSS severity, confirmed exploitation (KEV/EPSS), weaponization availability, ecosystem heat, and freshness decay rather than raw publication time.
- **Automated PoC Trust Assessment** — Evaluates public GitHub PoC repositories into `verified`, `unverified`, and `suspicious` tiers using static heuristics, prioritizing high-trust and high-star repositories while collapsing suspected phishing/malware lures.
- **Structured 7-Field Advisories** — High-priority CVEs are distilled into concise, standardized advisories (`Name`, `Type`, `Severity`, `Impact`, `Affected Scope`, `Remediation`, `References`) in both English and Chinese.
- **Multi-Source Weaponization Indexing** — Aggregates GitHub PoCs across languages alongside Nuclei templates (with ready-to-run scan commands), Exploit-DB entries, and Metasploit modules.
- **Momentum & Trend Tracking** — Tracks daily heat trajectories, on-board streak duration, rank changes, and recently cooled CVEs.

---

## Repository Structure & Feeds

| Resource | Description |
| :--- | :--- |
| [Live Dashboard](https://yuzusa1t.github.io/VulnSignal/) | Interactive web interface (`https://yuzusa1t.github.io/VulnSignal/`) |
| [`feeds/latest.json`](feeds/latest.json) | Active 30-day structured vulnerability dataset |
| [`feeds/kev_poc.json`](feeds/kev_poc.json) | Subset limited to CISA KEV, verified PoCs, or Nuclei-ready CVEs |
| [`feeds/hot_cves.csv`](feeds/hot_cves.csv) | Flat CSV export for spreadsheets and tabular pipelines |
| [`cves/`](cves/) | Per-CVE 7-field Markdown advisories archived by year |
| [`rss/critical.xml`](https://yuzusa1t.github.io/VulnSignal/rss/critical.xml) / [`rss/all.xml`](https://yuzusa1t.github.io/VulnSignal/rss/all.xml) | RSS 2.0 feeds (high-priority and full streams) |

### Quick CLI Consumption

```bash
# Fetch top 5 highest-priority CVEs directly from the JSON feed
curl -sL https://yuzusa1t.github.io/VulnSignal/data/latest.json | jq '.items[:5] | map({cve: .cve_id, score: .actionable_score, heat: .heat_score, kev: .is_kev})'
```

---

## Disclaimer

VulnSignal exclusively aggregates, indexes, and summarizes publicly available vulnerability metadata and open-source references from public feeds (CISA, FIRST, CVEProject, GitHub, Exploit-DB, etc.). **This repository does not host, author, or distribute exploit payloads or offensive tooling.**

All data is provided strictly for defensive security operations, patch prioritization, and authorized research. Automated PoC trust ratings are heuristic indicators only and do not guarantee safety; always evaluate external code within an isolated sandbox.