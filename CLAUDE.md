# Working in this repository

Research code and results for kev-4b-pokerbench: Kev-4B trained on all of PokerBench. Weights live on Hugging Face (https://huggingface.co/vitaminwater333/kev-4b-pokerbench), not here. Start with README.md, then REPORT.md.

## Layout
- `src/eval_poker.py`: the evaluation harness. It is portable (relative defaults, `--data_dir`, `--out`, `--device`, `KEV_DIR`). Everything
  else in `src/` is the original training pipeline and assumes the project lives at `/workspace/poker`.
- `data/` is git-ignored: PokerBench files are built locally (EVALS.md).
- `results/`: results as produced. Add new files; do not rewrite old ones.
- `logs/EXPERIMENT_LOG.md`: append-only, one dated line per step, UTC timestamps.
- `examples/quickstart.py`: one decision before the flop and one after it.

## Commands
- Eval (inside the Kev repo or with KEV_DIR set): `uv run python src/eval_poker.py --run vitaminwater333/kev-4b-pokerbench --tag <name> --splits preflop,postflop`
- Quick check: add `--n 5`. Details and expected scores: EVALS.md.

## Rules
- Kev's `LocalPredictor` needs a `label` and a `src` on every question, even for plain prediction. They do not affect the output.
- Report exact match and action accuracy on the fixed test sets, next to the previous best, before claiming an improvement.
- New training data must come from training splits or freshly solved spots, de-duplicated against the test sets.
- Do not commit model weights, PokerBench data or anything converted from it, keys or tokens, or GPU host addresses.
