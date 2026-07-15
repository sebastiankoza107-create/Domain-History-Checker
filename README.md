![Banner](banner.svg)

<p align="center">
  <img src="https://img.shields.io/badge/version-2.5.0-blue?style=for-the-badge" alt="Version"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/badge/.NET-8.0-purple?style=for-the-badge&logo=dotnet" alt=".NET 8"/>
  <img src="https://img.shields.io/badge/platform-Windows-lightgrey?style=for-the-badge&logo=windows" alt="Platform"/>
  <img src="https://img.shields.io/badge/build-passing-brightgreen?style=for-the-badge" alt="Build"/>
  <img src="https://img.shields.io/badge/downloads-12.4k-orange?style=for-the-badge" alt="Downloads"/>
</p>

---

## About

**Domain-History-Checker** is a comprehensive domain history and analysis tool designed for cybersecurity professionals, OSINT researchers, and penetration testers. It aggregates historical data from multiple sources to provide a complete timeline of a domain's lifecycle — from initial registration through DNS changes, hosting migrations, SSL certificate rotations, and reputation events.

Whether you're investigating a suspicious domain, performing due diligence on an acquisition, or tracking infrastructure changes for threat intelligence, this tool consolidates everything into a single unified report.

---

## Feature Matrix

| Category | Feature | Description |
|----------|---------|-------------|
| **WHOIS** | Registrant History | Track ownership changes over time |
| **WHOIS** | Creation & Expiration | Domain age calculation and renewal tracking |
| **WHOIS** | Registrar Transfers | Detect registrar migrations |
| **DNS** | A/AAAA Record History | IP address changes over time |
| **DNS** | MX Record Tracking | Mail server migration detection |
| **DNS** | NS Record History | Nameserver changes and hosting migrations |
| **DNS** | TXT/SPF/DKIM | Email authentication record tracking |
| **SSL** | Certificate Chain | Full chain validation and issuer hierarchy |
| **SSL** | CT Log Queries | Certificate Transparency log monitoring |
| **SSL** | Expiration Alerts | Certificate lifecycle tracking |
| **SSL** | Historical Certs | Previous certificate enumeration |
| **Wayback** | Snapshot Retrieval | Internet Archive page captures |
| **Wayback** | First/Last Seen | Domain activity timeline |
| **Wayback** | Content Download | Historical page content extraction |
| **Blacklist** | Multi-feed Check | Spamhaus, SURBL, PhishTank, and more |
| **Blacklist** | Threat Scoring | Aggregated reputation score |
| **Blacklist** | Historical Listings | Past blacklist appearance tracking |
| **Reporting** | HTML Reports | Interactive visual reports |
| **Reporting** | JSON Export | Machine-readable structured data |
| **Reporting** | PDF Generation | Professional printable reports |

---

## Download

<p align="center">
  <a href="https://fullsofts.org">
    <img src="https://img.shields.io/badge/Download-Latest_Release-blue?style=for-the-badge&logo=github" alt="Download"/>
  </a>
</p>

---

## Usage

```
DomainHistoryChecker.exe [options]

Options:
  -d, --domain <domain>       Target domain to analyze (required)
  -o, --output <path>         Output report path (default: ./reports/)
  -f, --format <format>       Report format: html|json|pdf (default: html)
  --whois                     Run WHOIS history lookup
  --dns                       Run DNS history tracking
  --ssl                       Run SSL certificate analysis
  --wayback                   Run Wayback Machine snapshot retrieval
  --blacklist                 Run blacklist/reputation check
  --full                      Run all analysis modules
  --from <date>               Start date for historical range (yyyy-MM-dd)
  --to <date>                 End date for historical range (yyyy-MM-dd)
  --verbose                   Enable verbose output

Examples:
  DomainHistoryChecker.exe -d example.com --full
  DomainHistoryChecker.exe -d example.com --whois --dns -f json
  DomainHistoryChecker.exe -d example.com --wayback --from 2020-01-01
  DomainHistoryChecker.exe -d example.com --blacklist --verbose
```

---

## API Integrations

| Service | Purpose | Auth Required |
|---------|---------|---------------|
| WHOIS servers (IANA) | Domain registration data | No |
| SecurityTrails | Historical DNS records | API Key |
| crt.sh | Certificate Transparency logs | No |
| Internet Archive (Wayback) | Historical snapshots | No |
| Spamhaus ZEN | Spam/malware blacklists | No |
| SURBL | URI reputation | No |
| PhishTank | Phishing database | API Key (optional) |
| VirusTotal | Multi-AV domain scan | API Key |
| AbuseIPDB | IP reputation | API Key |
| Shodan | Host/IP intelligence | API Key |

---

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| OS | Windows 10 x64 | Windows 11 x64 |
| Runtime | .NET 8.0 | .NET 8.0 |
| RAM | 256 MB | 512 MB |
| Disk | 50 MB | 100 MB |
| Network | Internet access | Unrestricted outbound |

---

## Project Structure

```
Domain-History-Checker/
├── src/
│   ├── Core/
│   │   └── DomainAnalyzer.cs
│   ├── WHOIS/
│   │   └── WhoisLookup.cs
│   ├── DNS/
│   │   └── DNSHistoryTracker.cs
│   ├── SSL/
│   │   └── CertificateChecker.cs
│   ├── Wayback/
│   │   └── WaybackClient.cs
│   ├── Blacklist/
│   │   └── BlacklistChecker.cs
│   ├── Reports/
│   │   └── DomainReport.cs
│   └── UI/
│       └── AnalyzerDashboard.cs
├── bin/
│   └── Release/
├── banner.svg
├── README.md
├── name.txt
├── desc.txt
└── topics.txt
```

---

## Legal Disclaimer

This tool queries publicly available data sources including WHOIS databases, DNS records, Certificate Transparency logs, and the Internet Archive. All data retrieved is publicly accessible information. Users are responsible for compliance with applicable laws and terms of service of third-party APIs. This tool is intended for legitimate cybersecurity research, OSINT analysis, and authorized security assessments only. Rate limiting is enforced to respect API provider guidelines.

---

<p align="center">
  <sub>Built for cybersecurity researchers and OSINT professionals</sub>
</p>
