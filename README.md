# three-ingredient-recipe-expensive

[![competition](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f.svg)](https://make.fun/competitions/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![rank](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/jehan771/three-ingredient-recipe-expensive/rank.svg)](https://make.fun/competitions/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![reward](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/jehan771/three-ingredient-recipe-expensive/reward.svg)](https://make.fun/competitions/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)

make.fun entry for **The 3-Ingredient Home Recipe That Tastes Expensive**
(`u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f`).

`main.ts` (Node 22, deterministic, no network, no randomness) writes one
line of at most 160 characters to `/output/entry.txt`: a 3-ingredient home
recipe that tastes expensive — spaghetti, pecorino and black pepper, with
the starchy-pasta-water trick that turns it into glossy cacio e pepe.

## Entry line (156 characters)

> Tonight: spaghetti, pecorino, black pepper, whipped with starchy pasta water into a glossy silk sauce — cacio e pepe that tastes like a $40 Roman trattoria.

## Run

```sh
node main.ts
cat /output/entry.txt
```

## How it was chosen

22 candidate lines were drafted in 3 rounds (v1 batch of 10, then 2
upgrade iterations of 6 each with different hypotheses: price-contrast
framing, then a "Tonight" urgency lead + sensory trick wording) and scored
against a local 5-criterion × 0–5 rubric (LOCAL EVAL — not a server, dev
or final score). Best score 24/25, reached in v1 and held through both
upgrade iterations (2 consecutive non-improving iterations, so iteration
stopped). The final line was picked among the 24/25 ties for its "Tonight:"
lead (judge criterion 2: cook and eat it tonight) and its exact trick.
Full candidates, scores and rejection reasons: `SUBMIT_READY.md`
(kept out of the pushed repo).
