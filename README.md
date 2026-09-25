# Chenney Zhuang

Building **local-first AI systems** — open-weight models and the harnesses that
make them useful, running entirely on your own hardware.

## 🔥 Featured: [laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent)

A local, open-source alternative to TypeSafe Jev for browser-agent decisions —
built on the open-source Laya "System 1" decision model (322M params, no cloud,
no API key, no screenshots).

[![tests](https://github.com/ChenneyZhuang/laya-browser-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/ChenneyZhuang/laya-browser-agent/actions/workflows/tests.yml)
[![HuggingFace](https://img.shields.io/badge/🤗-ichenney/laya-browser--v32b-yellow)](https://huggingface.co/ichenney/laya-browser-v32b)
[![release](https://img.shields.io/github/v/tag/ChenneyZhuang/laya-browser-agent)](https://github.com/ChenneyZhuang/laya-browser-agent/releases)

**The fine-tuned checkpoint beats the official browser-tuned model on 6 of 8
benchmarks** — measured, not claimed:

| Benchmark | our v32b | official browser Laya |
|---|---:|---:|
| recovery2-holdout | **0.7125** | 0.425 |
| MiniWoB | **0.9138** | 0.6638 |
| JevBench hard | **0.4144** | 0.243 |
| decision latency | **27 ms** (RTX 3080) | — |

Model weights on 🤗 [ichenney/laya-browser-v32b](https://huggingface.co/ichenney/laya-browser-v32b)
(Apache-2.0). Full methodology: [MULTIDIM_COMPARISON.md](https://github.com/ChenneyZhuang/laya-browser-agent/blob/main/reports/v20/MULTIDIM_COMPARISON.md).

## Projects

| Repo | What it is |
|---|---|
| [laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent) | Local Jev alternative — browser agent decisions, MCP server, TypeSafe-compatible API |
| [laya-computer-use](https://github.com/ChenneyZhuang/laya-computer-use) | Decision-model-driven desktop automation |
| [verify-claims](https://github.com/ChenneyZhuang/verify-claims) | Claim verification tooling |
| [resume-localize-cn2en](https://github.com/ChenneyZhuang/resume-localize-cn2en) | CN→EN resume localization |

## Focus areas

`local-first AI` · `decision models` · `browser automation` · `fine-tuning
(322M–7B)` · `Apple Silicon / CUDA inference` · `MCP`
