# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

<!-- TODO: paste fight-card.md from the scored run (SEED=12345 ROWS=50 PRESET=medium) here, and the
second-seed card below it. -->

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
| `sweep` → `bin_again` | route on `id` + map | Any junk that survived `bin` gets a second, differently worded drop. | On seed 202 `bin` lost a batch of 4 junk rows and `bin_again` caught all 4. |
| `date`, `amount`, `vendor`, `note` | `vote` with **one** model | One specialist per column. | A `vote` stage only takes its own column from the reply, so a specialist *cannot* break another column. Each specialist first copies an anchor from the same row (the input value as `was`, or the already-clean date), which stops a 3B model from writing row 4's answer on row 5. |
| `vcheck` | route on exact `vendor` | Each of the 31 real vendor names goes to its category's stage; anything else goes to `fix_vendor`. | Vendor → category is public knowledge from the generator, so plain code does the lookup. A model lookup put Starlight Cinema in *dining*. |
| `cat_*` (8) | `vote` on `category` | The model writes the one category word its stage is given. | Category went from 30-90% (model lookup) to 100% on every holdout seed. |
| `fix_vendor` | map | Repairs vendor and category for rows the vendor specialist missed. | |
| `desks` | route on `category` | Both copies of a duplicated transaction share a category, so they meet at the same desk even when the shuffle put them far apart. | A duplicated id left in the output scores none of its repairs; ~14% of all problems sit on duplicated ids. |
| `dedupe_*` (8) | map | Mark ids that appear twice; change no value. | Duplicates kept: 0 on every holdout seed. |
| `rescue` | map | A row whose category is still not one of the eight gets a second lookup and `"drop": true`. | The referee only honours that drop if another copy of the id survives, so a stray copy goes and a real row never does. |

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
