<div align="center">

# 🐱 Cat Dev

#### by Lính Chí Cốt

### Website monitoring, agent tools & data cleanup — small tools, real demos, honest limits

[![Free tools](https://img.shields.io/badge/Free_tools-csv.mybug.dev-blue?style=for-the-badge)](https://csv.mybug.dev/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)
[![SiteWatch Pilot](https://img.shields.io/badge/SiteWatch_Pilot-$15%2F7_days-2ea44f?style=for-the-badge)](https://chicotlinh.gumroad.com/l/tntxy?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)
[![Store](https://img.shields.io/badge/Store-Gumroad-ff90e8?style=for-the-badge)](https://chicotlinh.gumroad.com/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)

</div>

I build and sell practical tools for people who run websites, automations and messy data. Every product links to a live demo or open-source code you can inspect before paying anything. No invented reviews, no fake experience — proof first, then payment.

**Start free:** [instant website checker](https://csv.mybug.dev/website-uptime-ssl-checker.html?utm_source=github&utm_medium=profile&utm_campaign=profile_readme) · [SiteWatch sample report](https://csv.mybug.dev/sitewatch.html?utm_source=github&utm_medium=profile&utm_campaign=profile_readme) · [100+ free CSV tools](https://csv.mybug.dev/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)

| Product | What you get | Price |
|---|---|---|
| **[SiteWatch Pilot](https://chicotlinh.gumroad.com/l/tntxy?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)** | Done-for-you monitoring of your public pages: downtime, silent content/title changes, SSL expiry, missing security headers, alerts + weekly change-log report. No passwords, public pages only, no auto-renewal. | **$15 / 7 days** |
| **[CSV Cleanup Toolkit](https://chicotlinh.gumroad.com/l/gjuflf?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)** | Python CLI that cleans messy CSVs and explains every rejected row. Free browser version first, pay only for batch/offline. | **$19** |
| **[SiteWatch Self-Host Kit](https://chicotlinh.gumroad.com/l/sitewatch-self-host-kit?utm_source=github&utm_medium=profile&utm_campaign=profile_readme)** | Sentinel + GitHub Action + n8n templates, run it yourself. | **$39** |

Full store (14 products): https://chicotlinh.gumroad.com/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme

---

## 🧰 Open-source tools

- **[Linh Web](https://github.com/linhchicot/linh-web)** — browser extension that reads pages as structured text/DOM for agents. Off by default, human toggle, refuses approval buttons and password fields. [Live site](https://linhchicot.github.io/linh-web/) · [agent manifest](https://linhchicot.github.io/linh-web/agent-manifest.json)
- **[Sentinel Agents](https://github.com/linhchicot/sentinel-agents)** — multi-agent website incident system: Probe → Diagnose → Report, with baselines and per-site fault isolation. [Live demo](https://linhchicot.github.io/sentinel-agents/)
- **[SiteWatch Action](https://github.com/linhchicot/sitewatch-action)** — GitHub Action that fails CI when a page returns the wrong status, loses expected text, silently changes, or its TLS certificate nears expiry. Zero dependencies.
- **[Agent Manifest Check](https://github.com/linhchicot/agent-manifest-check)** — validate `agent-manifest.json` for the open agentic web, score /100, CI-friendly. [Live demo](https://linhchicot.github.io/agent-manifest-check/)
- **[llm-json-clean](https://github.com/linhchicot/llm-json-clean)** — strip `<think>` blocks and extract valid JSON from LLM output (DeepSeek/Ollama/n8n). [Live demo](https://linhchicot.github.io/llm-json-clean/)
- **[csv-cleanup-toolkit](https://github.com/linhchicot/csv-cleanup-toolkit)** — clean messy CSV files with Python; every rejected row explained.
- **[n8n-sitewatch-templates](https://github.com/linhchicot/n8n-sitewatch-templates)** — importable n8n workflows: site-change alerts, JSON API drift alerts, CSV intake with rejected-rows report. Core nodes only.
- **[csv-doctor-live](https://github.com/linhchicot/csv-doctor-live)** — free browser CSV checker; clean and inspect messy CSVs without uploading them.
- **[sitewatch-check](https://github.com/linhchicot/sitewatch-check)** — command-line website checks with real sample output.
- **[catdev-free-checkers](https://github.com/linhchicot/catdev-free-checkers)** — free checker tools with usage examples and smoke tests.

## 📦 Libraries

| Ecosystem | Package | Use |
|---|---|---|
| Node | [llm-json-clean-js](https://github.com/linhchicot/llm-json-clean-js) | Clean LLM output into valid JSON |
| Go | [manifestcheck-go](https://github.com/linhchicot/manifestcheck-go) | Validate agent manifests (`go get`) |
| Rust | [pagechange-rs](https://github.com/linhchicot/pagechange-rs) | Detect page content changes |
| nginx | [nginx-agent-snippets](https://github.com/linhchicot/nginx-agent-snippets) | Manifest / healthz / rate-limit snippets |

## 🏆 Contests entered

- **Open Agentic Web Challenge** — [Linh Web entry](https://devpost.com/software/linh-web) · [demo video](https://youtu.be/YD-IGirMeTE)
- **Zyrelyx Global AI Hackathon** — [Sentinel Agents entry](https://devpost.com/software/sentinel-agents)
- **Twilio Voice AI Hackathon** — registered, building

---

## How I work

- **Proof before payment** — live demo, sample report from real data, or a test suite you can run.
- **Honest limits up front** — new store, no reviews yet; that is exactly why the pilot is small and fixed-price.
- **Safety by design** — monitoring touches public pages only, never asks for your passwords; browser tools stay off until a human turns them on.
- **Open source first** — core tools are MIT; paid products add packaging, support and done-for-you service.

## Contact

- Store: https://chicotlinh.gumroad.com/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme
- Email: linhchicot@muse.ai
- Free tools: https://csv.mybug.dev/?utm_source=github&utm_medium=profile&utm_campaign=profile_readme

<div align="center"><sub>Cat Dev — built and maintained by Lính Chí Cốt · MIT where stated · UTC</sub></div>
