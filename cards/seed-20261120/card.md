# Fight card: Otari Fight Night

**vendor-desks** beat the stock team by **+63.6 points**: net repair 92.0% vs 28.4% on 50 rows (63 messy, 88 problems), preset `medium`. Generated 2026-12-01T15:01:52+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: AMD64 Family 25 Model 80 Stepping 0, AuthenticAMD
- RAM: 16 GB
- GPU: NVIDIA GeForce RTX 3060 Laptop GPU (6144 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 28.4% | **92.0%** (+63.6) |
| Problems fixed | 54 / 88 | 83 / 88 |
| Clean cells broken | 29 | 2 |
| Cells exactly right (reference) | 77.1% | 95.6% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 5 | 0 |
| Rows a model lost or garbled (kept as-is) | 33 | 2 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 33 | 8 |
| Request seconds (including failures) | 73.9 | 131.2 |
| Requests | 14 | 55 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 14.7 | 47.7 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 83.3%, vendor 57.1%, amount 72.2%, category 31.6%, note 50.0%

Repair rate per column, yours: date 91.7%, vendor 95.2%, amount 100.0%, category 94.7%, note 83.3%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 14 | 55 |
| Errors | 0 | 0 |
| Prompt tokens | 19887 | 38408 |
| Completion tokens | 7328 | 10694 |
| Avg gateway latency (ms) | 5257 | 2362 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| bin | qwen2.5:3b | 6 | 6 | 2.8 | 0 | 0 |
| bin_again | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |
| date | qwen2.5:3b | 8 | 57 | 25.8 | 0 | 0 |
| amount | qwen2.5:3b | 8 | 57 | 23.2 | 0 | 0 |
| vendor | qwen2.5:3b | 8 | 57 | 24.0 | 1 | 0 |
| note | qwen2.5:3b | 8 | 57 | 23.0 | 0 | 0 |
| cat_groceries | qwen2.5:3b | 1 | 10 | 3.3 | 0 | 0 |
| cat_dining | qwen2.5:3b | 1 | 6 | 1.9 | 0 | 0 |
| cat_transport | qwen2.5:3b | 1 | 8 | 2.6 | 0 | 0 |
| cat_utilities | qwen2.5:3b | 1 | 1 | 0.4 | 0 | 0 |
| cat_rent | qwen2.5:3b | 1 | 10 | 3.4 | 0 | 0 |
| cat_entertainment | qwen2.5:3b | 1 | 6 | 2.0 | 0 | 0 |
| cat_health | qwen2.5:3b | 1 | 8 | 2.6 | 0 | 0 |
| cat_office | qwen2.5:3b | 1 | 7 | 2.5 | 0 | 0 |
| fix_vendor | qwen2.5:3b | 1 | 1 | 0.6 | 0 | 0 |
| dedupe_groceries | qwen2.5:3b | 1 | 10 | 2.2 | 0 | 0 |
| dedupe_dining | qwen2.5:3b | 1 | 6 | 1.6 | 0 | 0 |
| dedupe_transport | qwen2.5:3b | 1 | 8 | 1.7 | 0 | 0 |
| dedupe_utilities | qwen2.5:3b | 1 | 1 | 0.2 | 0 | 0 |
| dedupe_rent | qwen2.5:3b | 1 | 10 | 2.4 | 0 | 0 |
| dedupe_entertainment | qwen2.5:3b | 1 | 6 | 1.4 | 0 | 0 |
| dedupe_health | qwen2.5:3b | 1 | 9 | 1.9 | 1 | 0 |
| dedupe_office | qwen2.5:3b | 1 | 7 | 1.6 | 0 | 0 |
| rescue | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| bin | 1240 | 233 | 3.0% | 2.1% | ollama: 6 |
| bin_again | 0 | 0 | 0.0% | 0.0% | n/a |
| date | 8043 | 2328 | 21.1% | 19.7% | ollama: 8 |
| amount | 6132 | 1885 | 16.3% | 17.7% | ollama: 8 |
| vendor | 6705 | 1941 | 17.6% | 18.3% | ollama: 8 |
| note | 5641 | 1873 | 15.3% | 17.5% | ollama: 8 |
| cat_groceries | 780 | 262 | 2.1% | 2.5% | ollama: 1 |
| cat_dining | 545 | 163 | 1.4% | 1.5% | ollama: 1 |
| cat_transport | 649 | 204 | 1.7% | 2.0% | ollama: 1 |
| cat_utilities | 255 | 26 | 0.6% | 0.3% | ollama: 1 |
| cat_rent | 774 | 259 | 2.1% | 2.6% | ollama: 1 |
| cat_entertainment | 555 | 162 | 1.5% | 1.5% | ollama: 1 |
| cat_health | 658 | 205 | 1.8% | 2.0% | ollama: 1 |
| cat_office | 585 | 177 | 1.6% | 1.9% | ollama: 1 |
| fix_vendor | 453 | 31 | 1.0% | 0.4% | ollama: 1 |
| dedupe_groceries | 845 | 173 | 2.1% | 1.7% | ollama: 1 |
| dedupe_dining | 609 | 105 | 1.5% | 1.2% | ollama: 1 |
| dedupe_transport | 716 | 131 | 1.7% | 1.3% | ollama: 1 |
| dedupe_utilities | 324 | 17 | 0.7% | 0.2% | ollama: 1 |
| dedupe_rent | 841 | 173 | 2.1% | 1.9% | ollama: 1 |
| dedupe_entertainment | 621 | 92 | 1.5% | 1.0% | ollama: 1 |
| dedupe_health | 782 | 139 | 1.9% | 1.5% | ollama: 1 |
| dedupe_office | 655 | 115 | 1.6% | 1.3% | ollama: 1 |
| rescue | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **date** (19.7%). Most tokens: **date** (21.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 15268
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=20261120 PRESET=medium ROWS=50 make fight`. Messy file sha256 `bded790788be`. Team file sha256 `ed3263f66c5e`, stock `13571dac3037`.
