# Fight card: Otari Fight Night

**vendor-desks** beat the stock team by **+72.9 points**: net repair 91.4% vs 18.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-01T15:44:14+00:00.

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
| Net repair | 18.5% | **91.4%** (+72.9) |
| Problems fixed | 38 / 81 | 77 / 81 |
| Clean cells broken | 23 | 3 |
| Cells exactly right (reference) | 75.1% | 96.4% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 2 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 14 |
| Request seconds (including failures) | 68.7 | 109.8 |
| Requests | 12 | 47 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 9.6 | 47.4 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.0%, vendor 17.6%, amount 84.6%, category 32.1%, note 33.3%

Repair rate per column, yours: date 95.0%, vendor 94.1%, amount 92.3%, category 96.4%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 47 |
| Errors | 0 | 0 |
| Prompt tokens | 17569 | 34801 |
| Completion tokens | 6547 | 10149 |
| Avg gateway latency (ms) | 5694 | 2311 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| bin | qwen2.5:3b | 3 | 3 | 1.4 | 0 | 0 |
| bin_again | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |
| date | qwen2.5:3b | 7 | 55 | 23.1 | 0 | 0 |
| amount | qwen2.5:3b | 7 | 55 | 19.1 | 0 | 0 |
| vendor | qwen2.5:3b | 7 | 55 | 19.6 | 1 | 0 |
| note | qwen2.5:3b | 7 | 55 | 18.9 | 1 | 0 |
| cat_groceries | qwen2.5:3b | 1 | 11 | 3.2 | 0 | 0 |
| cat_dining | qwen2.5:3b | 1 | 7 | 2.0 | 0 | 0 |
| cat_transport | qwen2.5:3b | 1 | 8 | 2.3 | 0 | 0 |
| cat_utilities | qwen2.5:3b | 1 | 5 | 1.5 | 0 | 0 |
| cat_rent | qwen2.5:3b | 1 | 8 | 2.4 | 0 | 0 |
| cat_entertainment | qwen2.5:3b | 1 | 5 | 1.5 | 0 | 0 |
| cat_health | qwen2.5:3b | 1 | 7 | 2.0 | 0 | 0 |
| cat_office | qwen2.5:3b | 1 | 4 | 1.5 | 0 | 0 |
| fix_vendor | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |
| dedupe_groceries | qwen2.5:3b | 1 | 11 | 2.2 | 0 | 0 |
| dedupe_dining | qwen2.5:3b | 1 | 7 | 1.4 | 0 | 0 |
| dedupe_transport | qwen2.5:3b | 1 | 8 | 1.6 | 0 | 0 |
| dedupe_utilities | qwen2.5:3b | 1 | 5 | 1.1 | 0 | 0 |
| dedupe_rent | qwen2.5:3b | 1 | 8 | 1.6 | 0 | 0 |
| dedupe_entertainment | qwen2.5:3b | 1 | 5 | 1.1 | 0 | 0 |
| dedupe_health | qwen2.5:3b | 1 | 7 | 1.4 | 0 | 0 |
| dedupe_office | qwen2.5:3b | 1 | 4 | 0.8 | 0 | 0 |
| rescue | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| bin | 617 | 114 | 1.6% | 1.3% | ollama: 3 |
| bin_again | 0 | 0 | 0.0% | 0.0% | n/a |
| date | 7298 | 2257 | 21.3% | 21.0% | ollama: 7 |
| amount | 5616 | 1784 | 16.5% | 17.4% | ollama: 7 |
| vendor | 6133 | 1865 | 17.8% | 17.8% | ollama: 7 |
| note | 5192 | 1765 | 15.5% | 17.2% | ollama: 7 |
| cat_groceries | 815 | 289 | 2.5% | 2.9% | ollama: 1 |
| cat_dining | 595 | 188 | 1.7% | 1.9% | ollama: 1 |
| cat_transport | 642 | 201 | 1.9% | 2.1% | ollama: 1 |
| cat_utilities | 482 | 127 | 1.4% | 1.4% | ollama: 1 |
| cat_rent | 672 | 214 | 2.0% | 2.2% | ollama: 1 |
| cat_entertainment | 479 | 132 | 1.4% | 1.4% | ollama: 1 |
| cat_health | 597 | 171 | 1.7% | 1.8% | ollama: 1 |
| cat_office | 423 | 101 | 1.2% | 1.4% | ollama: 1 |
| fix_vendor | 0 | 0 | 0.0% | 0.0% | n/a |
| dedupe_groceries | 881 | 190 | 2.4% | 2.0% | ollama: 1 |
| dedupe_dining | 658 | 115 | 1.7% | 1.3% | ollama: 1 |
| dedupe_transport | 710 | 139 | 1.9% | 1.5% | ollama: 1 |
| dedupe_utilities | 548 | 88 | 1.4% | 1.0% | ollama: 1 |
| dedupe_rent | 741 | 139 | 2.0% | 1.5% | ollama: 1 |
| dedupe_entertainment | 547 | 88 | 1.4% | 1.0% | ollama: 1 |
| dedupe_health | 662 | 115 | 1.7% | 1.3% | ollama: 1 |
| dedupe_office | 493 | 67 | 1.2% | 0.8% | ollama: 1 |
| rescue | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **date** (21.0%). Most tokens: **date** (21.3%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 15268
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `58a104d27e33`. Team file sha256 `ed3263f66c5e`, stock `13571dac3037`.
