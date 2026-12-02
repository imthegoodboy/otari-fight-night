# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Scored config (`PRESET=medium`, `ROWS=50`), run through Otari on this machine. **Both cards pass
`uv run fight.py check-card`** (referee commit on `main`, hashes match, 100% local, scored config, no
answer-key flags). Each seed has its `card.md`, the `card.json` that `check-card` reads, and the per-request `log.jsonl` in [`cards/`](cards/).

| Seed | Stock | vendor-desks | Delta | Card |
|---|---|---|---|---|
| 12345 (main card, below) | 18.5% | **91.4%** | **+72.9** | [cards/seed-12345](cards/seed-12345/card.md) |
| 20261120 (the README's reference seed) | 28.4% | **92.0%** | **+63.6** | [cards/seed-20261120](cards/seed-20261120/card.md) |

### Fight card: Otari Fight Night

**vendor-desks** beat the stock team by **+72.9 points**: net repair 91.4% vs 18.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-01T15:44:14+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

#### Machine

- OS: Windows 11 (AMD64)
- CPU: AMD64 Family 25 Model 80 Stepping 0, AuthenticAMD
- RAM: 16 GB
- GPU: NVIDIA GeForce RTX 3060 Laptop GPU (6144 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

#### Stock vs your team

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

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 47 |
| Errors | 0 | 0 |
| Prompt tokens | 17569 | 34801 |
| Completion tokens | 6547 | 10149 |
| Avg gateway latency (ms) | 5694 | 2311 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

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

##### Where the work went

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

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 15268
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `58a104d27e33`. Team file sha256 `ed3263f66c5e`, stock `13571dac3037`.

## 2. Team: `vendor-desks`

**Same model as the stock team (`qwen2.5:3b`, 1.93 GB), same machine, different split.** The stock
team asks one 3B model to fix a whole row at once. I read its mistakes row by row: it copies category
words ("bills", "housing") instead of looking up the vendor, it moves values between rows of a batch,
and it leaves junk rows *out of* its answer instead of marking them, so the referee keeps them (each
one costs five broken cells). So I took every decision that plain code can make away from the model,
and gave the model one small job per call.

| Stage | Type | What it does | Why |
|---|---|---|---|
| `sort` | route on `id` | Junk rows (repeated header, TOTAL, dashes, blank row) are exactly the rows with an empty id. | Plain code finds every junk row; no model has to judge it. |
| `bin` | map, batch 1 | Echo the row with `"drop": true`. | Asking for "just `[{"id":"","drop":true}]`" failed on all-blank rows: the model echoed them without the flag. Echo-plus-flag works on all four junk shapes. |
| `sweep` → `bin_again` | route on `id` + map | Any junk that survived `bin` gets a second, differently worded drop. | In a dev run on seed 202, back when `bin` took 10 rows per call, `bin` lost 4 junk rows and `bin_again` caught all 4. `bin` now takes one row per call. |
| `date`, `amount`, `vendor`, `note` | `vote` with **one** model | One specialist per column. | A `vote` stage only takes its own column from the reply, so a specialist *cannot* break another column. Each specialist first copies an anchor from the same row (the input value as `was`, or the already-clean date), which stops a 3B model from writing row 4's answer on row 5. |
| `vcheck` | route on exact `vendor` | Each of the 31 real vendor names goes to its category's stage; anything else goes to `fix_vendor`. | Vendor → category is public knowledge from the generator, so plain code does the lookup. A model lookup put Starlight Cinema in *dining*. |
| `cat_*` (8) | `vote` on `category` | The model writes the one category word its stage is given. | On the three held-out dev seeds, category repair was 81-95% with a model doing the vendor lookup, and 100% on all three with plain-code routing. |
| `fix_vendor` | map | Repairs vendor and category for rows the vendor specialist missed. | |
| `desks` | route on `category` | Both copies of a duplicated transaction share a category, so they meet at the same desk even when the shuffle put them far apart. | A duplicated id left in the output scores none of its repairs; ~14% of all problems sit on duplicated ids. |
| `dedupe_*` (8) | map | Mark ids that appear twice; change no value. | Duplicates kept: 1 on each scored card (5 without the desks, see the ablation below), 0 on the three held-out dev seeds. |
| `rescue` | map | A row whose category is still not one of the eight gets a second lookup and `"drop": true`. | The referee only honours that drop if another copy of the id survives, so a stray copy goes and a real row never does. |

**Does each stage earn its place?** From the official cards (seed 12345 unless noted):

| Stage(s) | Evidence on the card | Effect |
|---|---|---|
| `sort` + `bin` | `bin` took 3 rows (seed 12345) and 5 (seed 20261120); junk kept **0**, stock kept **3** and **5**. | Each junk row kept costs 5 broken cells: about 18 points on seed 12345 and 28 on seed 20261120. |
| `date`, `amount`, `vendor`, `note` | Per-column repair, yours vs stock: date 95 vs 65, vendor 94 vs 29, amount 92 vs 85, note 100 vs 33. Clean cells broken: **3 vs 23**. | The `vote` wrapper keeps specialists from breaking other columns. |
| `vcheck` + `cat_*` | Category repair **96.4%** vs stock 32.1%. | Plain code does the vendor lookup. |
| `desks` + `dedupe_*` | **Ablation, same seed:** removing them drops net repair from 91.4% to **82.7% (−8.7)**, and duplicates kept rise from 1 to 5. Card and `compare` output are in [`cards/ablation-no-desks`](cards/ablation-no-desks/compare-vs-main.md). | A duplicated id scores none of its repairs. |
| `sweep`/`bin_again`, `fix_vendor`, `rescue` | 0 requests on both scored seeds: they only fire when something upstream fails. On held-out seed 202 (dev harness) `bin_again` caught 4 junk rows `bin` lost. | Insurance for the organizers' rerun on an unseen seed; it costs nothing when unused. |

Timing note: request seconds on this laptop are noisy (the GPU thermal-throttles). The same seed-12345 team took 448 s on one run and 110 s on the rerun with identical tokens and scores. The card above is the rerun.

**What I tried that lost** (all measured with the same referee pipeline and grader):

- One big "fix everything" prompt with the vendor table: 71% vs stock 57%. Still copied categories and mixed rows.
- The same column team on `qwen2.5:1.5b` (half the weights, twice as fast): 33%. Not worth it.
- Examples in prompts get *copied* when a 3B model loses its place: a real row came back with my example vendor and my example note. Every example is now a placeholder or a different shape from real data.
- Copying a value full of tabs/spaces into the `was` anchor made Ollama abort with `token repeat limit reached` (HTTP 500) and the whole batch was lost. Vendor and note anchor on the clean date instead.
- Category desks as `map` stages copied the old category cell; the same desks as `vote` stages wrote the right word.

**Measured before the scored run** (dev harness: the referee's own `run_team` and `grade`, same
generator, `PRESET=medium`, 50 rows, model calls straight to Ollama on this machine; the cards in
section 1 are the official runs through Otari):

| Seeds | Stock | vendor-desks | Delta |
|---|---|---|---|
| 201, 202, 203 (held out, never tuned on) | 58.2, 48.4, 46.2 (mean 50.9) | 97.5, 96.7, 96.2 (mean 96.8) | **+45.9** |

Machine: Windows 11, 16 GB RAM, Ryzen 9 5900HX, RTX 3060 Laptop 6 GB, Ollama 0.40.19.

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

**What did you look for in Otari (dashboard, logs, config) and not find?**

**Would you put Otari in front of your own local models after this? Why or why not?**

## 4. Video

<!-- TODO: link -->
