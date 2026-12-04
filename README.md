# Awesome-Bot-Detection-Mitigation

## Top Bot Detection & Mitigation Ecosystem



<div align="center">



<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>

[![Awesome](https://awesome.re)](https://github.com)

[![GitHub_Stars](https://shields.io)](https://github.com)

[![GitHub forks](https://shields.io)](https://github.com)

[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)

[![License: MIT](https://shields.io)](LICENSE)

<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>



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
