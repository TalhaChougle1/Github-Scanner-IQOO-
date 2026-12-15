<div align="center">

```
╔═══════════════════════════════════════════════════════════╗
║                                                           ║
║    ░██████╗███████╗░█████╗░██████╗░███████╗████████╗      ║
║    ██╔════╝██╔════╝██╔══██╗██╔══██╗██╔════╝╚══██╔══╝      ║
║    ╚█████╗░█████╗░░██║░░╚═╝██████╔╝█████╗░░░░░██║░░░      ║
║    ░╚═══██╗██╔══╝░░██║░░██╗██╔══██╗██╔══╝░░░░░██║░░░      ║
║    ██████╔╝███████╗╚█████╔╝██║░░██║███████╗░░░██║░░░      ║
║    ╚═════╝░╚══════╝░╚════╝░╚═╝░░╚═╝╚══════╝░░░╚═╝░░░      ║
║                  S C A N N E R   M O B I L E              ║
╚═══════════════════════════════════════════════════════════╝
```

# 🛰️ GitHub Secret Scanner Mobile

### *Your pocket-sized security guard for every repository.*

![Status](https://img.shields.io/badge/status-hackathon_build-4dd9e0?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-mobile-a371f7?style=for-the-badge)
![Engine](https://img.shields.io/badge/engine-FastAPI-34d399?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-f87171?style=for-the-badge)

**[Vision](#-the-vision) · [Problem](#-the-problem) · [Solution](#-the-solution) · [Features](#-planned-features) · [Architecture](#-planned-architecture) · [Roadmap](#-build-roadmap) · [Team](#-team)**

</div>

---

## 🌌 The Vision

Security should not need a laptop, a dashboard or a security team.

We will build a mobile-first scanner that turns any phone into a **leak detector**. Share a repository link, and within seconds the app will comb through its entire commit history and tell you exactly which secrets are exposed, how dangerous they are and how to fix them.

> **One tap. Every commit. Zero guesswork.**

---

## 🚨 The Problem

Leaked credentials are one of the most common causes of security breaches.

- Developers accidentally commit **API keys, passwords, tokens and private keys** to GitHub.
- Deleting the file does not help. The secret **stays in commit history** forever.
- Bots scrape public repositories **within minutes** of a push.
- One leaked key can mean **stolen cloud credits, exposed customer data and lost trust**.

## 👥 Who Has It

| Who | Why they are exposed |
|---|---|
| 🎓 **Student developers** | Learning fast, committing faster, with no security training |
| 💼 **Freelancers** | Juggling client credentials across many repos |
| 🚀 **Startups and small teams** | No dedicated security staff, no budget for enterprise scanners |
| 🌐 **Open-source maintainers** | Hundreds of contributors, thousands of commits to watch |

Most of them only find out **after** an attacker or a surprise bill tells them.

---

## 💡 The Solution

**GitHub Secret Scanner Mobile** will bring professional-grade secret detection to the device people already carry everywhere.

```
   📱 Share a repo  ──▶  🔍 Scan every commit  ──▶  🚦 Rate the risk  ──▶  🛠️ Fix it
```

The app will build on the detection engine from our GitHub Secret Scanner browser extension, extending it into a fast, private, mobile-native experience.

---

## ✨ Planned Features

### 🎯 Core Experience

| | Feature | What it will do |
|---|---|---|
| 📤 | **Share-menu scan** | Start a scan in one tap from any repo link in a browser, chat or the GitHub app |
| 📷 | **QR code scan** | Point the camera at a QR code to open a repository instantly |
| ⚡ | **Live scan stream** | Show findings in real time as each commit is processed |
| 🚦 | **Risk scoring** | Rate every finding `CRITICAL`, `HIGH` or `MEDIUM` |
| 🙈 | **Masked secrets** | Hide matched values on screen by default |
| 🛠️ | **Fix guidance** | Explain what to rotate and how, for every finding |

### 📱 Built for the Phone

| | Feature | What it will do |
|---|---|---|
| 🔔 | **Push alerts** | Notify the user the moment a critical secret is found |
| 🔐 | **Biometric lock** | Protect the stored GitHub token with fingerprint or face unlock |
| 🗄️ | **On-device history** | Keep scan history and settings on the phone, with no analytics or tracking |
| 📄 | **Report export** | Share results with teammates in one tap |

### 🔭 Stretch Goals

| | Feature | What it will do |
|---|---|---|
| 🤖 | **AI remediation guides** | Generate provider-specific steps to rotate each type of key |
| 📈 | **Secret health score** | Give every repo a score and a shareable summary card |
| 👁️ | **Watchlist** | Rescan chosen repos on a schedule and alert on new leaks |
| 🌿 | **All-branch scanning** | Extend coverage beyond the default branch |

---

## 🧬 What We Will Detect

The scanner will look for 40+ secret types across the services developers use most.

| Category | Examples |
|---|---|
| ☁️ **Cloud and infrastructure** | AWS keys, DigitalOcean, Cloudflare, Heroku, Vault, Databricks |
| 🐙 **Source control and packages** | GitHub tokens, NPM, PyPI, Artifactory |
| 💳 **Payments and messaging** | Stripe, Twilio, SendGrid, Mailgun |
| 💬 **Chat and social** | Slack, Discord, Telegram, Twitter, Facebook |
| 🧠 **AI providers** | OpenAI, Anthropic |
| 🔥 **Google and Firebase** | API keys, OAuth client IDs, Firebase URLs |
| 🗝️ **Keys and certificates** | RSA, EC, DSA, OpenSSH, PGP private keys, JWTs |
| 🗃️ **Connection strings** | MongoDB, MySQL, PostgreSQL, Redis, AMQP |
| 🔎 **Generic patterns** | Hardcoded `api_key`, `secret`, `password` and `token` values |

To keep results trustworthy, the scanner will filter out obvious placeholders such as `example`, `your_key` and `changeme`, and skip binary and generated files.

---

## 🏗️ Planned Architecture

```mermaid
flowchart TD
    A["📱 User shares a repo<br/>(share menu · paste · QR)"] --> B["📲 Mobile App"]
    B --> C["⚙️ Scan Service<br/>(FastAPI)"]
    C --> D["🐙 GitHub API<br/>commits and diffs"]
    D --> C
    C --> E["🔍 Pattern Matcher<br/>40+ secret types"]
    E --> F["🚦 Risk Scorer<br/>CRITICAL · HIGH · MEDIUM"]
    F -->|"live stream (SSE)"| B
    B --> G["🚨 Push alert"]
    B --> H["💾 On-device history"]
    B --> I["📄 Exported report"]
```

### Planned Tech Stack

| Layer | Technology |
|---|---|
| 📲 **Mobile client** | Cross-platform mobile app with native share, camera, push and biometrics |
| ⚙️ **Scan service** | Python, FastAPI, httpx |
| 📡 **Live updates** | Server-Sent Events (SSE) |
| 🐙 **Data source** | GitHub REST API |
| ☁️ **Hosting** | Render |
| 🔒 **Secure storage** | Device keychain / keystore with biometric unlock |

---

## 🔌 Planned Scan Interface

The mobile app will talk to the scan service through a small, streaming API.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check and server wake-up |
| `GET` | `/api/scan` | Scan a repository and stream results as events |

**Planned event stream**

```jsonc
{ "type": "progress", "percent": 42, "message": "[21/50] a1b2c3d — Add config" }
{ "type": "finding",  "finding": { "type": "AWS Access Key", "severity": "CRITICAL", "filename": "...", "line_number": 12, "remediation": "..." } }
{ "type": "done",     "commits_scanned": 50, "total_findings": 3 }
```

---

## 🛡️ Security and Privacy Principles

We are building a security tool, so it will be held to a high standard.

- 🔒 **Private by design.** Scan history and settings will live only on the device.
- 🚫 **No tracking.** No analytics, no ad SDKs, no third-party logging.
- 🔑 **Protected tokens.** The GitHub token will sit in secure device storage behind biometric unlock.
- 🙈 **Masked by default.** Found secrets will never be shown in full unless the user chooses to reveal them.
- ✅ **Responsible use.** The app is meant for repositories you own or have permission to audit.

---

## 🗺️ Build Roadmap

| Phase | Goal | Planned deliverables |
|---|---|---|
| **🟦 Phase 1: Foundation** | Reliable scan engine | Reuse and harden the detection engine, fix pattern gaps, deploy the scan service |
| **🟪 Phase 2: Mobile core** | Working end-to-end scan | Mobile app shell, repo input, live progress, results screen with severity |
| **🟩 Phase 3: Phone superpowers** | Make it feel native | Share-menu scan, QR scan, push alerts, biometric lock |
| **🟧 Phase 4: Polish** | Demo-ready | Masked secrets, fix guidance, report export, UI polish |
| **🟥 Phase 5: Stretch** | Go beyond | AI remediation, secret health score, watchlist |

---

## 🎯 Success Metrics

| Metric | Target |
|---|---|
| ⏱️ Time from sharing a repo to first result | Under 10 seconds |
| 👆 Taps to start a scan | One |
| 🎯 Secret types detected | 40+ |
| 🔐 Data sent to third parties | None beyond the scan service and GitHub |

---

## ⚠️ Known Challenges

| Challenge | Planned approach |
|---|---|
| GitHub API rate limits | Support personal access tokens for 5,000 requests per hour |
| Server cold starts on free hosting | Wake the server on app open and show a clear loading state |
| False positives from regex matching | Placeholder filtering and clear severity levels |
| Secrets in non-default branches | Planned as a stretch goal |

---

## 👨‍💻 Team

| 👤 Team Member |
|---|
| **Talha Chougle** |
| **Abdurrahman Shaikh** |
| **Fawzaan Shaikh** |

---

## 📄 License

Released under the **MIT License**. Free to use, modify and distribute.

<div align="center">

**🛰️ Catch the leak before the attacker does.**

</div>
