# Hey, I'm Chenney 👋

Building **local-first AI** — open-weight decision models and the harnesses that
make them actually useful, running entirely on your own hardware. No cloud
dependency, no data leaving the machine, no per-call billing.

---

## 🔥 Featured — [laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent)

**A local, open-source alternative to TypeSafe Jev for browser-agent decisions.**
Powered by Laya, the open-source "System 1" decision model — it answers typed
questions with calibrated probabilities instead of generating text, so it cannot
hallucinate an instruction. Playwright/CDP drivers, MCP server, TypeSafe-compatible
API included.

[![tests](https://github.com/ChenneyZhuang/laya-browser-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/ChenneyZhuang/laya-browser-agent/actions/workflows/tests.yml)
[![release](https://img.shields.io/github/v/tag/ChenneyZhuang/laya-browser-agent)](https://github.com/ChenneyZhuang/laya-browser-agent/releases)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/ChenneyZhuang/laya-browser-agent/blob/main/LICENSE)
[![🤗 Model](https://img.shields.io/badge/%F0%9F%A4%97-ichenney%2Flaya--browser--v32b-yellow)](https://huggingface.co/ichenney/laya-browser-v32b)

### The fine-tuned checkpoint: [ichenney/laya-browser-v32b](https://huggingface.co/ichenney/laya-browser-v32b)

Frozen-encoder head fine-tune (v17→v32 recipe) that **beats the official
browser-tuned Laya checkpoint on 6 of 8 benchmarks** — measured on identical
fixtures, all eval JSONs published:

| Benchmark | 🏆 our v32b | official browser Laya | hosted Jev API |
|---|---:|---:|---:|
| recovery2-holdout (240) | **0.7125** | 0.425 | — |
| MiniWoB (116) | **0.9138** | 0.6638 | — |
| browser-suite v4 | **0.5143** | 0.500 | — |
| browser-suite v5 | 0.5636 | **0.5818** | — |
| JevBench hard (111) | **0.4144** | 0.243 | 0.7207 |
| JevBench easy | 0.8542 | 0.979 | 1.0000 |
| decision latency (p50) | **27 ms** (RTX 3080) | — | 854 ms (network) |

The honest read: in the **local track** (free, private, offline) it leads the
official checkpoint almost everywhere. The hosted Jev cloud API still wins on
absolute accuracy — but v32b is **$0, fully private, offline, 31× faster**, and
even flips `score` questions (0.667 vs 0.333) and `temporal_numeric` (0.33 vs
0.20) in its favor.

📖 Full methodology: [MULTIDIM_COMPARISON.md](https://github.com/ChenneyZhuang/laya-browser-agent/blob/main/reports/v20/MULTIDIM_COMPARISON.md) ·
fresh 231-item Jev head-to-head: [JEV_COMPARISON.md](https://github.com/ChenneyZhuang/laya-browser-agent/blob/main/reports/v20/JEV_COMPARISON.md)

---

## 🧰 Projects

### Active development

| Repo | What it is |
|---|---|
| **[laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent)** ⭐9 | The browser decision harness — element tables, guards, chunking, `serve` + MCP. PyPI: `laya-browser-agent` |
| **[laya-computer-use](https://github.com/ChenneyZhuang/laya-computer-use)** | Same decision-model approach for the **desktop**: reads any macOS window's Accessibility tree, a local Laya model picks the control, executes via cua-driver. No screenshots, no vision model, $0 |
| **[laya-training-log](https://github.com/ChenneyZhuang/laya-training-log)** | **Complete training log** behind v32b — every version, every failure, all scripts. The repo to read if you want to reproduce the result |
| **[web-search](https://github.com/ChenneyZhuang/web-search)** | Free DuckDuckGo search + content extraction as a pip package — no API key |
| **[au-live-globe](https://github.com/ChenneyZhuang/au-live-globe)** | 🌏 Live Australia on a 3D globe — real-time bushfires, earthquakes, flights, ships. Keyless / zero-cost (Vue + Cesium) |
| **[agent-skills-cn](https://github.com/ChenneyZhuang/agent-skills-cn)** | Bilingual (EN/CN) battle-tested agent skills as open SKILL.md files |
| [mcp-csv-analyst](https://github.com/ChenneyZhuang/mcp-csv-analyst) | CSV analysis over MCP |
| [FluidPill](https://github.com/ChenneyZhuang/FluidPill) | Android (Kotlin) |

### Agent skills (open SKILL.md library)

Practical, opinionated workflows extracted from real use — [full list](https://github.com/ChenneyZhuang?tab=repositories&q=skill):

[weekly-review](https://github.com/ChenneyZhuang/weekly-review) ·
[web-cliplibrary](https://github.com/ChenneyZhuang/web-cliplibrary) ·
[resume-localize-cn2en](https://github.com/ChenneyZhuang/resume-localize-cn2en) ·
[project-handoff](https://github.com/ChenneyZhuang/project-handoff) ·
[email-deliverability-audit](https://github.com/ChenneyZhuang/email-deliverability-audit) ·
[expense-capture](https://github.com/ChenneyZhuang/expense-capture) ·
[competitor-recon](https://github.com/ChenneyZhuang/competitor-recon) ·
[context-budget](https://github.com/ChenneyZhuang/context-budget) ·
[delivery-checklist](https://github.com/ChenneyZhuang/delivery-checklist) ·
[changelog-capture](https://github.com/ChenneyZhuang/changelog-capture) ·
[estimate-before-build](https://github.com/ChenneyZhuang/estimate-before-build) ·
[verify-claims](https://github.com/ChenneyZhuang/verify-claims) ·
[report-link-verification](https://github.com/ChenneyZhuang/report-link-verification) ·
[onboarding-pack](https://github.com/ChenneyZhuang/onboarding-pack) ·
[plain-business-english](https://github.com/ChenneyZhuang/plain-business-english) ·
[decision-records](https://github.com/ChenneyZhuang/decision-records) ·
[deliverable-versioning](https://github.com/ChenneyZhuang/deliverable-versioning) ·
[template-instantiator](https://github.com/ChenneyZhuang/template-instantiator) ·
[ask-batch](https://github.com/ChenneyZhuang/ask-batch) ·
[backlog-triage](https://github.com/ChenneyZhuang/backlog-triage)

---

## 🗺️ What's next

- **Fine-tuning the computer-use model** — taking `laya-computer-use` from
  zero-shot Accessibility-tree decisions to a purpose-trained checkpoint
  (the browser fine-tuning playbook, applied to desktop UX trees)
- Scaling decision-model fine-tuning beyond 322M params
- More bilingual (EN/CN) agent tooling

---

## 📫 Connect

Open to collaboration on local-first AI, decision models, and browser/desktop
automation. Find me in the issues of the repos above.
