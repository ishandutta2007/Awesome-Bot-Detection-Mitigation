# 🛡️ Awesome Bot Detection & Mitigation

![Awesome Bot Detection & Mitigation Banner](assets/banner.svg)

## Top Bot Detection, Anti-Scraping & WAF Mitigation Ecosystem

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=fla--square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Bot-Detection-Mitigation?style=social)](https://github.com/ishandutta2007/Awesome-Bot-Detection-Mitigation/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Bot-Detection-Mitigation?style=social)](https://github.com/ishandutta2007/Awesome-Bot-Detection-Mitigation/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Bot Detection & Mitigation



> 🌟 A curated directory of leading enterprise Bot Management & WAAP platforms, proof-of-work & cryptographic challenge services, open-source browser fingerprinting libraries, AI scraper tarpits, and L7 WAF/reverse-proxy bot defenses for **Credential Stuffing Prevention**, **AI Scraper Control**, and **Automated Fraud Mitigation**.



---



## 📌 Overview



As automated headless browsers (`Playwright`, `Puppeteer`, `Nodriver`), residential proxy botnets, and aggressive AI training crawlers drive over half of all internet traffic, **Bot Detection & Mitigation** protects web applications, mobile apps, and APIs against credential stuffing, account takeover (ATO), carding, scalping, and unauthorized content scraping.



This repository tracks the end-to-end bot detection and mitigation stack:

- ☁️ **SaaS / Hosted Platforms**: Enterprise edge bot management and WAAP suites (**Cloudflare Bot Management**, **Akamai Bot Manager**, **DataDome**, **HUMAN Security + PerimeterX**, **Imperva Bot Protection**, **Radware Bot Manager**, **Netacea**) and dynamic challenge/cryptographic defense specialists (**Kasada**, **Arkose Labs**).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted proof-of-work & edge reverse-proxy shields (**Anubis**, **SafeLine WAF**, **CrowdSec**, **BunkerWeb**, **Coraza WAF**, **ModSecurity**), browser & device fingerprinting libraries (**FingerprintJS**, **ClientJS**, **CreepJS**, **JA4 / JA3 TLS Fingerprinting**), open-source CAPTCHA alternatives (**ALTCHA**, **Cap.js**, **mCaptcha**), and crawler tarpits (**Nepenthes**).

- 📑 **Fingerprinting & Challenge Standards**: Network and browser telemetry primitives (`TLS JA3/JA4`, `HTTP/2 Akamai Fingerprints`, `WebGL / Canvas / AudioContext`, `Cryptographic Proof-of-Work`, `Privacy Pass / Web Bot Auth`) enabling passive classification without degrading human UX.



---



## 📑 Table of Contents



- [💡 What is Bot Detection & Mitigation?](#-what-is-bot-detection--mitigation)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is Bot Detection & Mitigation?



| Detection / Defense Layer | Telemetry & Mechanism | Primary Focus |

|:---|:---|:---|

| **Network & TLS Fingerprinting** | `JA3 / JA4`, `HTTP/2 SETTINGS`, ASN & Proxy Intel | 🌐 Identifying non-browser HTTP clients (`curl`, `Go`, `Python requests`, `Scrapy`) at the TLS handshake before application code executes. |

| **Browser & Behavioral Telemetry** | JS Environment Integrity, Canvas/WebGL, Biometrics | 🔍 Detecting headless Chromium/Playwright automation, spoofed `navigator` properties, CDP leaks, and non-human mouse/keystroke cadence. |

| **Cryptographic PoW & Edge Mitigation** | `Anubis`, `ALTCHA`, `Cap.js`, Edge Rate-Limiting | ⚡ Forcing automated scrapers to solve CPU-bound SHA-256 Proof-of-Work challenges, tarpitting bad crawlers, or blocking malicious ASNs at the reverse proxy. |



---



## 📊 Sector Overview & Market Dynamics



> The global Bot Detection and Mitigation software market exceeds **$2.5 billion** and is growing rapidly as generative AI web crawlers, automated credential-stuffing tools, and stealth headless browsers render legacy IP-blocking and static CAPTCHAs obsolete. The sector is **moderately fragmented** rather than winner-take-all: large CDN/WAAP incumbents (**Cloudflare**, **Akamai**, **Imperva**) compete alongside specialized pure-play vendors (**DataDome**, **HUMAN Security**, **Kasada**, **Arkose Labs**), while open-source maintainers and self-hosted infrastructure teams have rapidly adopted **Anubis**, **CrowdSec**, **SafeLine**, **ALTCHA**, and **FingerprintJS** to stop aggressive AI scrapers without relying on proprietary third-party CAPTCHAs.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial enterprise Bot Management, WAAP, and anti-automation platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Detection & Mitigation Methods | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Cloudflare Bot Management](https://cloudflare.com)** | **~$35B+ Market Cap** (NYSE: NET; $1.6B+ annual revenue) | 🟠 Edge bot intelligence analyzing hundreds of billions of daily requests using ML scoring, TLS/HTTP2 fingerprinting, **Turnstile** invisible challenges, and **AI Crawl Control**. | Global ML scoring, JA4/HTTP2 fingerprints, JS detections, Turnstile | **$200/month** (Pro/Business add-on **Super Bot Fight Mode**); Enterprise Bot Management from **~$3,000+/month** | **Free Basic Bot Fight Mode** & unlimited free **Cloudflare Turnstile** CAPTCHA replacement |

| **[Imperva Bot Protection (Thales)](https://imperva.com)** | **~$35B+ Parent Market Cap** (EPA: HO; €20B+ Thales Group revenue) | 🛡️ Enterprise **Advanced Bot Protection (ABP)** (formerly Distil Networks) defending websites, mobile apps, and APIs against account takeover, scraping, and scalping. | Device fingerprinting, behavioral biometrics, mobile SDKs, edge tarpitting | **Custom enterprise pricing** (Typically **~$2,500–$5,000+/month** based on requests & domains) | **No permanent free tier**; 30-day enterprise proof-of-concept trial upon consultation |

| **[Akamai Bot Manager](https://akamai.com)** | **~$14B+ Market Cap** (NASDAQ: AKAM; $3.9B+ annual revenue) | 🔵 Carrier-grade edge bot defense with **Account Protector** and **Content Protector**, providing granular bot categorization, crypto challenges, and custom responses. | Edge telemetry, behavioral analysis, mobile SDKs, crypto challenges | **Custom enterprise pricing** (Typically **~$4,000–$10,000+/month** scaled by web/API traffic volume) | **No permanent free tier**; tailored enterprise traffic assessment & demo |

| **[Radware Bot Manager](https://radware.com)** | **~$950M+ Market Cap** (NASDAQ: RDWR; $275M+ annual revenue) | ⚙️ AI-driven bot management (formerly ShieldSquare) using **Intent-Based Deep Behavioral Analysis** across web, mobile apps, and APIs with 100+ integrations. | Semi-supervised ML, device fingerprinting, API behavioral profiling | **Custom enterprise pricing** (Starts **~$1,500–$3,000+/month** based on monthly pageviews/API calls) | **14-day free trial** with live bot traffic visibility report |

| **[DataDome](https://datadome.co)** | **~$500M+ Valuation** ($82M+ raised, Series C) | 🚀 Real-time AI-powered bot and online fraud protection processing 5+ trillion signals daily with <2ms edge latency across CDNs, cloud load balancers, and mobile SDKs. | Real-time ML inference, behavioral biometrics, invisible challenges, mobile SDK | **Custom / Tiered pricing** (Starts **~$2,990/month** for Business tier; scales by requests) | **30-day free trial** with full real-time bot traffic dashboard and threat audit |

| **[HUMAN Security (Bot Defender)](https://humansecurity.com)** | **~$500M+ Valuation** ($200M+ raised; merged with **PerimeterX**) | 🧠 Enterprise cyber fraud and bot defense platform protecting 20+ trillion weekly interactions against account takeover, scraping, payment fraud, and ad fraud. | Behavioral telemetry, network/device graphs, ML anomaly models, mobile SDK | **Custom enterprise pricing** (Typically **~$3,000–$8,000+/month** based on traffic & modules) | **No permanent free tier**; custom enterprise risk audit & sandbox demo |

| **[PerimeterX (Now HUMAN Bot Defender)](https://humansecurity.com/platform/bot-defender/)** | **Merged with HUMAN Security** ($140M+ pre-merger VC raised) | 🔍 Pioneer in client-side behavioral bot detection and **Code Defender**, now unified into HUMAN Security's **Bot Defender** suite for e-commerce, travel, and finance. | Client-side sensor JS, mobile SDKs, behavioral biometrics, edge enforcement | **Starts ~$3,000–$8,000+/month** (Licensed under HUMAN Security enterprise agreements) | **No permanent free tier**; 14–30 day guided enterprise POC/evaluation via HUMAN Security |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Repository & GitHub_Stars | Category | Core Capabilities & Stack |
|:---|:---|:---|
| **[FingerprintJS](https://github.com/fingerprintjs/fingerprintjs)** <a href="https://github.com/fingerprintjs/fingerprintjs/stargazers"><img src="https://img.shields.io/github/stars/fingerprintjs/fingerprintjs?style=social&color=white" alt="FingerprintJS Stars"/></a> | 🔍 **Browser Fingerprinting** | High-accuracy client-side browser fingerprinting library (Canvas, WebGL, AudioContext, fonts) for fraud and bot detection. |
| **[SafeLine WAF](https://github.com/chaitin/SafeLine)** <a href="https://github.com/chaitin/SafeLine/stargazers"><img src="https://img.shields.io/github/stars/chaitin/SafeLine/stargazers?style=social&color=white" alt="SafeLine Stars"/></a> | 🛡️ **Self-Hosted WAF** | Semantic-analysis reverse-proxy WAF with built-in anti-bot challenges, rate limiting, and dynamic JS protection. |
| **[Anubis](https://github.com/TecharoHQ/anubis)** <a href="https://github.com/TecharoHQ/anubis/stargazers"><img src="https://img.shields.io/github/stars/TecharoHQ/anubis?style=social&color=white" alt="Anubis Stars"/></a> | ⚡ **Proof-of-Work Shield** | Lightweight HTTP reverse proxy that stops aggressive AI scrapers and headless bots using SHA-256 Proof-of-Work challenges. |
| **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** <a href="https://github.com/crowdsecurity/crowdsec/stargazers"><img src="https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white" alt="CrowdSec Stars"/></a> | 🌐 **Collaborative IPS / WAF** | Open-source behavior-based intrusion prevention & crowdsourced IP reputation engine with Nginx/Traefik/Cloudflare bouncers. |
| **[ModSecurity](https://github.com/owasp-modsecurity/ModSecurity)** <a href="https://github.com/owasp-modsecurity/ModSecurity/stargazers"><img src="https://img.shields.io/github/stars/owasp-modsecurity/ModSecurity?style=social&color=white" alt="ModSecurity Stars"/></a> | 🧱 **WAF Engine** | Industry-standard open-source cross-platform Web Application Firewall engine supporting OWASP Core Rule Set (CRS). |
| **[BunkerWeb](https://github.com/bunkerity/bunkerweb)** <a href="https://github.com/bunkerity/bunkerweb/stargazers"><img src="https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white" alt="BunkerWeb Stars"/></a> | 🔒 **Web Security Proxy** | Next-gen open-source WAF & reverse proxy featuring automated bot blocking, antibot CAPTCHA/PoW, and bad-ASN filtering. |
| **[CreepJS](https://github.com/abrahamjuliot/creepjs)** <a href="https://github.com/abrahamjuliot/creepjs/stargazers"><img src="https://img.shields.io/github/stars/abrahamjuliot/creepjs?style=social&color=white" alt="CreepJS Stars"/></a> | 🕵️ **Anti-Spoof Telemetry** | Deep browser fingerprint & lie-detection suite exposing headless browsers, spoofed `navigator` APIs, and CDP automation. |
| **[ALTCHA](https://github.com/altcha-org/altcha)** <a href="https://github.com/altcha-org/altcha/stargazers"><img src="https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white" alt="ALTCHA Stars"/></a> | 🧩 **PoW CAPTCHA Alternative** | Privacy-first, GDPR-compliant self-hosted Proof-of-Work CAPTCHA replacement with zero external tracking. |
| **[JA4](https://github.com/FoxIO-LLC/ja4)** <a href="https://github.com/FoxIO-LLC/ja4/stargazers"><img src="https://img.shields.io/github/stars/FoxIO-LLC/ja4?style=social&color=white" alt="JA4 Stars"/></a> | 📡 **Network Fingerprinting** | Next-generation TLS, HTTP/2, and QUIC network fingerprinting suite for identifying automated HTTP clients at the edge. |
| **[Coraza WAF](https://github.com/corazawaf/coraza)** <a href="https://github.com/corazawaf/coraza/stargazers"><img src="https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white" alt="Coraza WAF Stars"/></a> | ⚙️ **Go WAF Engine** | High-performance, ModSecurity-compatible Go WAF library with native Envoy, Caddy, and Traefik integrations. |
| **[ClientJS](https://github.com/jackspirou/clientjs)** <a href="https://github.com/jackspirou/clientjs/stargazers"><img src="https://img.shields.io/github/stars/jackspirou/clientjs?style=social&color=white" alt="ClientJS Stars"/></a> | 🖥️ **Device Fingerprinting** | Lightweight JavaScript library for generating device and browser fingerprints without external dependencies. |
| **[Cap.js](https://github.com/tiagorangel1/cap)** <a href="https://github.com/tiagorangel1/cap/stargazers"><img src="https://img.shields.io/github/stars/tiagorangel1/cap?style=social&color=white" alt="Cap.js Stars"/></a> | 🚀 **PoW CAPTCHA** | Fast, lightweight SHA-256 Proof-of-Work CAPTCHA alternative designed for modern web apps and APIs. |
| **[mCaptcha](https://github.com/mCaptcha/mCaptcha)** <a href="https://github.com/mCaptcha/mCaptcha/stargazers"><img src="https://img.shields.io/github/stars/mCaptcha/mCaptcha?style=social&color=white" alt="mCaptcha Stars"/></a> | 🛡️ **Rate-Limiting PoW** | Rust-based Proof-of-Work anti-bot system that scales challenge difficulty dynamically under high request load. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Bot-Detection-Mitigation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Bot-Detection-Mitigation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Bot Detection & Mitigation**! If you found this curated resource helpful, please consider:

- ⭐ **Starring** the repository to help others discover it
- 🍴 **Forking** it to customize or contribute improvements
- 📢 **Sharing** it with your security, DevOps, and engineering teams
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a Pull Request to add new SaaS platforms, open-source anti-bot repositories, or fingerprinting standards.

---

## ⚖️ Disclaimer

All trademarks, product names, and company valuations/pricing figures are the property of their respective owners and are provided for informational and educational comparison purposes only.
