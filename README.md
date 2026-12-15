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
║                     DESKTOP  +  MOBILE                    ║
╚═══════════════════════════════════════════════════════════╝
```

# 🛰️ GitHub Secret Scanner

### *One detection engine. Every screen you work on.*

![Status](https://img.shields.io/badge/status-hackathon_build-4dd9e0?style=for-the-badge)
![Desktop](https://img.shields.io/badge/desktop-browser_extension-a371f7?style=for-the-badge)
![Mobile](https://img.shields.io/badge/mobile-app-34d399?style=for-the-badge)
![Engine](https://img.shields.io/badge/engine-FastAPI-fbbf24?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-f87171?style=for-the-badge)

**[Vision](#-the-vision) · [Problem](#-the-problem) · [Solution](#-the-solution) · [Features](#-planned-features) · [Architecture](#-planned-architecture) · [Roadmap](#-build-roadmap) · [Team](#-team)**

</div>

---

## 🌌 The Vision

Security should meet developers wherever they work, not the other way around.

We will build a secret scanner that lives on **both desktop and mobile**. On the desktop, it will sit inside the browser and watch every GitHub page you open. On the phone, it will sit in your share menu and scan any repository link in one tap. Both will be powered by the same engine, so the results are the same wherever you scan.

Share or open a repository, and within seconds the scanner will comb through its entire commit history and tell you exactly which secrets are exposed, how dangerous they are and how to fix them.

> **One engine. Two platforms. Every commit.**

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

**GitHub Secret Scanner** will bring professional-grade secret detection to the two places developers actually work: the browser on their computer and the phone in their pocket.

```
   🖥️ Open a repo  ─┐
                     ├──▶  🔍 Scan every commit  ──▶  🚦 Rate the risk  ──▶  🛠️ Fix it
   📱 Share a repo ─┘
```

| | 🖥️ Desktop | 📱 Mobile |
|---|---|---|
| **Form** | Browser extension | Mobile app |
| **How a scan starts** | One-click button on any GitHub repo page | One tap from the phone's share menu, a pasted link or a QR code |
| **Best for** | Reviewing repos while you browse and code | Checking a repo anywhere, anytime |
| **Alerts** | Desktop notifications and toolbar badge | Push notifications |
| **Storage** | Local browser storage | On-device secure storage |

---

## ✨ Planned Features

### 🎯 Shared Core (Desktop and Mobile)

| | Feature | What it will do |
|---|---|---|
| ⚡ | **Live scan stream** | Show findings in real time as each commit is processed |
| 🚦 | **Risk scoring** | Rate every finding `CRITICAL`, `HIGH` or `MEDIUM` |
| 🙈 | **Masked secrets** | Hide matched values on screen by default |
| 🛠️ | **Fix guidance** | Explain what to rotate and how, for every finding |
| 🗄️ | **Local scan history** | Keep past scans on the device, with no analytics or tracking |
| 📄 | **Report export** | Share results with teammates in one step |
| ⚙️ | **Custom settings** | Choose the GitHub token, scan depth and backend endpoint |

### 🖥️ Desktop Experience

| | Feature | What it will do |
|---|---|---|
| 🔘 | **One-click scan button** | Appear on every GitHub repo page, ready to scan the repo you are viewing |
| 🪟 | **Popup scanner** | Show live commit-by-commit progress and results from the toolbar |
| 📊 | **Full dashboard** | Offer a full-screen view of scan history with filtering and export |
| 🔢 | **Toolbar badge** | Show a live finding count while a scan runs |
| 🖥️ | **Desktop notifications** | Alert the moment a secret is found |
| 🛑 | **Stop anytime** | Let the user cancel a running scan |

### 📱 Mobile Experience

| | Feature | What it will do |
|---|---|---|
| 📤 | **Share-menu scan** | Start a scan in one tap from any repo link in a browser, chat or the GitHub app |
| 📷 | **QR code scan** | Point the camera at a QR code to open a repository instantly |
| 🔔 | **Push alerts** | Notify the user the moment a critical secret is found |
| 🔐 | **Biometric lock** | Protect the stored GitHub token with fingerprint or face unlock |

### 🔭 Stretch Goals

| | Feature | What it will do |
|---|---|---|
| 🤖 | **AI remediation guides** | Generate provider-specific steps to rotate each type of key |
| 📈 | **Secret health score** | Give every repo a score and a shareable summary card |
| 👁️ | **Watchlist** | Rescan chosen repos on a schedule and alert on new leaks |
| 🌿 | **All-branch scanning** | Extend coverage beyond the default branch |
| 🔁 | **History transfer** | Move scan history between desktop and phone |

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

Both clients will share one scan service, so detection rules, severity levels and results stay consistent across platforms.

```mermaid
flowchart TD
    D1["🖥️ Desktop<br/>Browser extension"] --> S
    M1["📱 Mobile<br/>Mobile app"] --> S
    S["⚙️ Shared Scan Service<br/>(FastAPI)"] --> G["🐙 GitHub API<br/>commits and diffs"]
    G --> S
    S --> P["🔍 Pattern Matcher<br/>40+ secret types"]
    P --> R["🚦 Risk Scorer<br/>CRITICAL · HIGH · MEDIUM"]
    R -->|"live stream (SSE)"| D1
    R -->|"live stream (SSE)"| M1
    D1 --> DN["🖥️ Desktop alert<br/>+ dashboard + local history"]
    M1 --> MN["🔔 Push alert<br/>+ report + on-device history"]
```

### Planned Tech Stack

| Layer | Technology |
|---|---|
| 🖥️ **Desktop client** | Browser extension (Manifest V3) with content script, popup and dashboard |
| 📱 **Mobile client** | Cross-platform mobile app with native share, camera, push and biometrics |
| ⚙️ **Scan service** | Python, FastAPI, httpx |
| 📡 **Live updates** | Server-Sent Events (SSE) |
| 🐙 **Data source** | GitHub REST API |
| ☁️ **Hosting** | Render |
| 🔒 **Secure storage** | Browser storage on desktop, device keychain or keystore on mobile |

### Planned Project Structure

```
.
├── backend/        # Shared scan service and detection engine
├── extension/      # Desktop browser extension
├── mobile/         # Mobile app
├── render.yaml     # Backend deployment config
└── README.md
```

---

## 🔌 Planned Scan Interface

Both clients will talk to the scan service through the same small, streaming API.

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

- 🔒 **Private by design.** Scan history and settings will live only on the user's own device.
- 🚫 **No tracking.** No analytics, no ad SDKs, no third-party logging.
- 🔑 **Protected tokens.** The GitHub token will be kept in secure storage, and behind biometric unlock on mobile.
- 🙈 **Masked by default.** Found secrets will never be shown in full unless the user chooses to reveal them.
- ✅ **Responsible use.** The scanner is meant for repositories you own or have permission to audit.

---

## 🗺️ Build Roadmap

| Phase | Goal | Planned deliverables |
|---|---|---|
| **🟦 Phase 1: Foundation** | Reliable shared engine | Harden the detection engine, close pattern gaps, deploy the scan service |
| **🟪 Phase 2: Desktop** | Browser extension ready | Scan button, popup with live progress, dashboard, badge and notifications |
| **🟩 Phase 3: Mobile** | Mobile app ready | App shell, repo input, live progress, results with severity, share-menu scan |
| **🟨 Phase 4: Phone superpowers** | Make mobile feel native | QR scan, push alerts, biometric lock |
| **🟧 Phase 5: Polish** | Demo-ready on both | Masked secrets, fix guidance, report export, UI polish |
| **🟥 Phase 6: Stretch** | Go beyond | AI remediation, secret health score, watchlist |

---

## 🎯 Success Metrics

| Metric | Target |
|---|---|
| ⏱️ Time from starting a scan to first result | Under 10 seconds |
| 👆 Clicks or taps to start a scan | One |
| 🎯 Secret types detected | 40+ |
| 🔁 Consistency of results across desktop and mobile | Identical for the same repo |
| 🔐 Data sent to third parties | None beyond the scan service and GitHub |

---

## ⚠️ Known Challenges

| Challenge | Planned approach |
|---|---|
| GitHub API rate limits | Support personal access tokens for 5,000 requests per hour |
| Server cold starts on free hosting | Wake the server on launch and show a clear loading state |
| False positives from regex matching | Placeholder filtering and clear severity levels |
| Keeping two clients in sync | One shared backend and one shared set of detection rules |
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

**🛰️ Catch the leak before the attacker does, on every screen you own.**

</div>
