# Contributing

This repo is a methodology reference, not a live production pipeline —
contributions that improve the clarity or correctness of the approach
are welcome.

## Important: keep it clean-room

This repo intentionally contains **no proprietary data, prompts, or
client-specific evaluation criteria**. When contributing:

- Use illustrative/placeholder values for any thresholds, rubric
  numbers, or example prompts.
- Don't add real sourced images, scraped content, or actual model
  outputs from any client engagement.
- If you're adding an example, make it clearly generic (e.g. the
  `ui_to_code_v1` template in `pipeline/prompting/template_engine.py`
  is illustrative, not a reproduction of any real production template).

## Local checks

```bash
ruff check .
ruff format --check .
pytest --cov=pipeline --cov=schemas
```

## Adding a pipeline stage

Each stage (sourcing, tagging, prompting, evaluation) follows the same
shape:

1. A focused module under `pipeline/<stage>/` with a clear single
   responsibility.
2. A `Protocol`-typed interface for anything that would be swapped in
   production (e.g. a real perceptual hasher, a real LLM-as-judge call),
   with an in-memory/fake reference implementation so the logic is
   testable without external dependencies.
3. Tests that cover the actual decision logic (thresholds, edge cases,
   tier transitions) — not just "it runs without erroring."
4. A short doc in `docs/` explaining the *why*, not just the *what*.

## Pull requests

Keep PRs scoped to one stage or one doc. Explain the reasoning behind
any threshold or design choice in the PR description if it's not
already covered by an existing doc.
