# kev-4b-pokerbench

**The strongest PokerBench model under 14B parameters that we know of. 91.7% pre-flop, 88.1% post-flop, from just 4B parameters.**

It makes about half the errors of the PokerBench paper's own fine-tuned model at half the size. It scores every legal option in a single forward pass,
about 41 ms on an RTX 5090, and can never choose an illegal move.

**Weights and model card: [vitaminwater333/kev-4b-pokerbench](https://huggingface.co/vitaminwater333/kev-4b-pokerbench)**

| PokerBench test set, exact match | Size | Pre-flop | Post-flop |
|---|---|---|---|
| **kev-4b-pokerbench** | **4B** | **91.7%** | **88.1%** |
| Llama-3-8B, fine-tuned (PokerBench paper) | 8B | 80.1% | 76.5% |
| GPT-4, untuned (PokerBench paper) | – | 55.0% | 52.2% |
| Kev-4B, before this training | 4B | 45.8% | 44.4% |

- **11.6 points clear of the paper's best model**, before and after the flop.
- **More than 35 points clear of GPT-4** as tested in the paper.
- **Punches far above its weight.** The best score we found anywhere is from a Qwen3-14B fine-tune: 3.5 times the size, for about 1.5 points more
  ([REPORT.md](REPORT.md), section 5).
- **Doubled its own score** in about 6 GPU-hours on rented consumer cards.
- **A first.** To our knowledge, it and its sibling are the first public poker models built on [Kev](https://github.com/jaredpalmer/kev).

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
