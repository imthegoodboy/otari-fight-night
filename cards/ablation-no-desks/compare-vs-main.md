# Experiment comparison

After minus before, on the same messy dataset. Positive resource deltas mean more work.

| Metric | Before | After | Change |
|---|---|---|---|
| Net repair (points) | 91.4 | 82.7 | -8.7 |
| Dirty cells fixed | 77 | 69 | -8.0 |
| Broken-cell penalties (includes junk) | 3 | 2 | -1.0 |
| Request seconds | 109.8 | 129.3 | +19.5 |
| Requests | 47 | 39 | -8.0 |
| Failed requests | 0 | 0 | +0.0 |
| Prompt tokens | 34801 | 29561 | -5240 |
| Completion tokens | 10149 | 9208 | -941 |
| Gateway-reported cost (USD) | $0.00 | $0.00 | +0.0000 |

Models: qwen2.5:3b → qwen2.5:3b.
Team and prompt hash: `ed3263f66c5e` → `43baaac0322f`.

These are whole-team results, not proof of any individual stage's contribution. Change one thing, repeat the run, and check another seed before drawing a conclusion.

