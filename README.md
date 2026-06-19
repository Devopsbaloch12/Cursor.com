<div align="center">

# Image-Grounded Evaluation & Fine-Tuning Pipeline

**A methodology and reference implementation for sourcing images, generating frequency-tiered evaluation prompts, producing functional model outputs, and scoring them for LLM fine-tuning datasets.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

</div>

---

## What this is

This repo documents a pipeline I designed and used while working as an LLM
trainer/evaluator on code-generation model fine-tuning (Cursor model
evaluation). The original work was done under a client engagement, so the
**actual dataset, prompts, and scoring data are not included here** — this
is a generalized, from-scratch reference implementation of the same
methodology, built to demonstrate the approach rather than reproduce any
proprietary material.

If you're hiring for an LLM training / RLHF / dataset engineering role,
this is the clearest way I can show how I think about building an
evaluation pipeline end to end, rather than just listing "fine-tuned an
LLM" as a bullet point.

## The problem this pipeline solves

Fine-tuning a code-generation model on **image-grounded tasks** (e.g.
"generate working code from a UI screenshot or diagram") runs into three
issues if you just scrape images and prompt an LLM blind:

1. **Unbalanced training data.** If you don't track how common or rare a
   visual pattern is, the model overfits to whatever's easiest to find on
   the internet (common UI patterns) and underperforms on rarer,
   higher-value cases (edge-case layouts, uncommon component states).
2. **Inconsistent prompts.** Ad-hoc prompting produces wildly inconsistent
   output quality and makes it hard to compare model generations
   apples-to-apples during evaluation.
3. **No quality signal for the fine-tuning set.** Without a scoring
   rubric, you can't tell which generated examples are good enough to
   include in a training set versus which need a human correction pass.

This pipeline addresses all three: **frequency-tiered sourcing**,
**structured prompt templates**, and a **rubric-based evaluation scorer**.

## Pipeline overview

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│  1. Image        │     │  2. Frequency      │     │  3. Prompt          │
│     Sourcing      │────▶│     Tagging        │────▶│     Generation       │
│                   │     │                    │     │                     │
│  Search + dedup   │     │  Classify each      │     │  Structured,         │
│  + license check  │     │  image as           │     │  template-driven     │
│                   │     │  high/medium/low     │     │  prompts per         │
│                   │     │  frequency pattern   │     │  frequency tier      │
└─────────────────┘     └──────────────────┘     └───────────────────┘
                                                              │
┌─────────────────┐     ┌──────────────────┐                │
│  5. Dataset       │     │  4. Functional     │◀───────────────┘
│     Export         │◀────│     Generation      │
│                   │     │                    │
│  Filter by score,  │     │  Model produces      │
│  format for         │     │  output (code/desc)  │
│  fine-tuning         │     │  from image+prompt    │
└─────────────────┘     └──────────────────┘
                                       │
                              ┌──────────────────┐
                              │  Evaluation/        │
                              │  Scoring Rubric       │
                              │  (correctness,        │
                              │  completeness,         │
                              │  fidelity to image)     │
                              └──────────────────┘
```

## Stage-by-stage

### 1. Image Sourcing

Images are sourced and deduplicated (perceptual hashing) before anything
downstream touches them. **Licensing is checked at this stage, not
after** — only images with a usable license for training purposes (or
synthetically generated / properly licensed dataset images) move forward.
See [`docs/SOURCING_AND_LICENSING.md`](./docs/SOURCING_AND_LICENSING.md).

### 2. Frequency Tagging

Every sourced image is classified into a frequency tier — how common or
rare the visual pattern it represents is, relative to the training
distribution you already have:

| Tier | Meaning | Why it matters |
|---|---|---|
| **High** | Common pattern, well-represented already | Useful for volume/baseline coverage, but diminishing returns past a point — cap how much of the dataset is high-frequency to avoid overfitting on the easy cases |
| **Medium** | Moderately represented | Good general-purpose training signal |
| **Low** | Rare or edge-case pattern | Disproportionately valuable — under-sampling these is the most common reason fine-tuned models fail on real-world edge cases |

Tagging can be manual (rubric-driven human judgment), heuristic (e.g.
visual feature clustering + frequency count), or model-assisted (a
cheaper model proposes a tier, a human confirms). See
[`pipeline/tagging/`](./pipeline/tagging) and
[`docs/FREQUENCY_RUBRIC.md`](./docs/FREQUENCY_RUBRIC.md).

### 3. Prompt Generation

Prompts are **templated, not freehand**, so that:
- output is comparable across examples and across frequency tiers
- the prompt explicitly states what "correct" looks like, which both
  improves generation quality and makes scoring more objective
- prompts can be systematically varied (instruction phrasing, context
  length, constraint specificity) as an experiment variable

See [`pipeline/prompting/`](./pipeline/prompting) and
[`docs/PROMPTING_GUIDELINES.md`](./docs/PROMPTING_GUIDELINES.md).

### 4. Functional Generation

The target model (e.g. Cursor) generates its output — working code, a
structured description, or both — from the image + templated prompt.
"Functional" here means the output is checked for whether it actually
*works* (compiles/renders/executes as intended), not just whether it
reads plausibly.

### 5. Evaluation & Scoring

Each generation is scored against a rubric covering:

- **Correctness** — does the output do what the image/prompt asked?
- **Completeness** — are all visible elements/requirements addressed?
- **Fidelity** — does the output match the image's specifics, or did the
  model hallucinate plausible-but-wrong details?
- **Frequency-weighted value** — a correct low-frequency example is worth
  more to the training set than another correct high-frequency one.

Scores determine whether an example is included in the fine-tuning set
as-is, included after a correction pass, or discarded.

### 6. Dataset Export

Final filtered, scored examples are exported in a fine-tuning-ready
format (see [`schemas/dataset_schema.py`](./schemas/dataset_schema.py)),
with frequency tier preserved as metadata so the training run itself can
be weighted or stratified by tier if needed.

## Why frequency-tiering matters (the core insight)

The single biggest lesson from this work: **a fine-tuning dataset that
mirrors the internet's natural frequency distribution will make your
model good at common cases and bad at the cases that actually
differentiate a strong model from a mediocre one.** Deliberately
over-sampling and prioritizing high-quality low-frequency examples is
what closes that gap — it's a curation decision, not just a data
collection one.

## Repo structure

```
image-eval-pipeline/
├── docs/
│   ├── SOURCING_AND_LICENSING.md   # how images are sourced and license-checked
│   ├── FREQUENCY_RUBRIC.md          # how the high/medium/low tiers are defined
│   └── PROMPTING_GUIDELINES.md      # prompt template design principles
├── pipeline/
│   ├── sourcing/        # dedup + license-check utilities
│   ├── tagging/          # frequency classification
│   ├── prompting/         # prompt template engine
│   └── evaluation/         # rubric-based scorer
├── schemas/
│   └── dataset_schema.py   # the exported fine-tuning record format
├── tests/
├── requirements.txt
└── .env.example
```

## What's NOT in this repo

- No actual sourced images or scraped content
- No real prompts, scores, or model outputs from the original client work
- No proprietary rubric thresholds or client-specific evaluation criteria

This is a clean-room reference implementation of the methodology only.

## Getting started

```bash
git clone https://github.com/<your-username>/image-eval-pipeline.git
cd image-eval-pipeline
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest
```

## License

MIT — see [LICENSE](./LICENSE). This applies to the pipeline code and
documentation in this repo only; it does not grant rights to any
underlying client work this methodology was originally developed for.

## About

Arbaz Baloch — backend engineer with LLM training/evaluation experience
(Cursor code-generation model fine-tuning, dataset engineering, model
evaluation). baloucharbaz134@gmail.com
