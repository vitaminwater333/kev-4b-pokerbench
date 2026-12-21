# kev-4b-pokerbench

Kev-4B trained on all 550,040 PokerBench spots. Give it a poker spot and the legal options and it returns a probability for each option in one
forward pass, so it can never choose an illegal move.

**Weights and model card: [vitaminwater333/kev-4b-pokerbench](https://huggingface.co/vitaminwater333/kev-4b-pokerbench)**

| PokerBench test set, exact match | Pre-flop | Post-flop |
|---|---|---|
| Kev-4B, untrained on poker | 45.8% | 44.4% |
| Llama-3-8B fine-tuned (PokerBench paper) | 80.1% | 76.5% |
| **kev-4b-pokerbench (4B)** | **91.7%** | **88.1%** |

- 11.6 points above the paper's own model at half the size.
- The best PokerBench score under 14B parameters we know of. A Qwen3-14B fine-tune scores about 1.5 points higher overall
  ([REPORT.md](REPORT.md), section 5).
- About 41 ms per decision on an RTX 5090.
- To our knowledge, it and its sibling are the first public poker models built on [Kev](https://github.com/jaredpalmer/kev).

It is trained for 100 bb cash games. For short stacks and Spin & Go, use [kev-4b-poker](https://github.com/vitaminwater333/kev-4b-poker), which continues from this model.

## Quick start

```bash
git clone https://github.com/jaredpalmer/kev && cd kev && git checkout 7405b72 && uv sync
uv run python /path/to/kev-4b-pokerbench/examples/quickstart.py --model vitaminwater333/kev-4b-pokerbench
```

It needs a CUDA GPU with about 10 GB free. The base model (Qwen3.5-4B-Base, about 8 GB) downloads on first use.

## What's here

```
REPORT.md   method, results, comparisons, limitations
EVALS.md    how to build the test sets and reproduce the scores
examples/   quickstart.py
src/        data conversion (make_poker.py), training scripts, evaluation (eval_poker.py)
results/    scores before, halfway and after; validation curve; data hashes
logs/       the step-by-step record
```

## Training it yourself

The scripts ran on rented GPUs with the project at `/workspace/poker`; adjust those paths. Clone Kev, apply `src/patch_kev_train.py`, convert
PokerBench with `src/make_poker.py`, then run `src/run_poker.sh` and `src/run_second_half.sh`: about 6 GPU-hours.

## Limits

6-max No-Limit Hold'em cash at 100 bb only, with a fixed strategy. It is for study and research: many poker sites ban real-time help.

## Licence

Apache-2.0. Credits are in `NOTICE`. PokerBench's data is not included.
